# Collaborative / CRDT Editing Engines — Reference

Deep dive on the family **syncd did NOT pick**: real-time multiplayer editing of
shared documents with automatic conflict-free merge. We surveyed it to (a) make
the decision in `ARCHITECTURE.md §0` deliberately, and (b) borrow the ideas that
transfer (LWW-registers, binary encoding, the separate ephemeral "awareness"
channel) without taking on the whole machinery. Researched 2026-05.

> **Why this is here.** If syncd ever needs sub-record concurrency (two people
> typing in the same paragraph, dragging the same shape), this is the door. Until
> then, the value is the *contrast*: CRDT engines hide ordering/idempotency
> inside a data structure; we keep them explicit and server-authoritative.

---

## 1. CRDT fundamentals

A **CRDT** (Conflict-free Replicated Data Type) is a structure multiple replicas
update independently and concurrently, then merge automatically with a *math*
guarantee they converge — no central coordinator. The merge forms a
*join-semilattice*: **commutative** (order doesn't matter), **associative**
(grouping doesn't matter), **idempotent** (re-applying is a no-op). Those three
properties are what let updates arrive out of order, duplicated, or multiple
times without breaking convergence.

### State-based (CvRDT) vs operation-based (CmRDT)

| | **State-based (CvRDT)** | **Operation-based (CmRDT)** |
| --- | --- | --- |
| Transmitted | The entire (or merged) state | Individual update operations |
| Merge | A `merge`/`join` of two full states | Ops applied directly; no merge fn |
| Channel needs | Weak — tolerates drop/dup/reorder (merge is idempotent) | Stronger — needs reliable, causal, exactly-once delivery |
| Cost | Full state is large (mitigated by *delta-state* CRDTs) | Compact per-op messages |

Most production text CRDTs (Yjs, Automerge) are op-based with delta-state sync
optimizations — they transmit ops but exchange compact state summaries to figure
out what's missing.

### Common CRDT types (concrete)

- **G-Counter:** per-replica count vector, increment only your slot, value =
  sum, merge = element-wise max.
- **PN-Counter:** two G-Counters (P for increments, N for decrements).
- **LWW-Register:** value + timestamp; merge keeps the larger timestamp (ties →
  replica ID). Simple but *discards* the loser — no intention preservation.
  **← this is exactly syncd's per-field default; per-field LWW is a CRDT.**
- **MV-Register:** keeps *all* concurrent values (version vectors), surfaces the
  conflict to the app.
- **OR-Set (observed-remove):** each `add` tags the element with a unique tag; a
  `remove` only removes observed tags → concurrent add-vs-remove resolves as
  **add wins**, at the cost of tombstone/tag metadata.
- **Sequence CRDTs for text (RGA, Logoot/LSEQ, Fugue, YATA):** each element gets
  a globally unique immutable ID and a stable relative position, so concurrent
  inserts at the "same" spot get a deterministic total order. Deletes become
  **tombstones** (ID must linger so later ops resolve). Tombstone accumulation is
  the main metadata cost and the target of GC/compaction.

Sources: [crdt.tech](https://crdt.tech/) ·
[Wikipedia: CRDT](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type) ·
[Bartosz Sypytkowski — state-based CRDTs](https://www.bartoszsypytkowski.com/the-state-of-a-state-based-crdts/)

---

## 2. OT vs CRDT — the historical debate

**Operational Transformation (OT)** predates CRDTs (Xerox PARC 1989; Google
Wave → Docs). When two users edit concurrently, you *transform* one op against
the other so both converge (Alice inserts at index 3, Bob at index 1 → Alice's
op shifts to index 4). Correctness rests on two transform properties: **TP1**
(convergence, achievable) and **TP2** (composition across 3+ concurrent ops,
*notoriously* hard). The standard escape: a **central server imposes a single
global order**, so you never need TP2 — exactly what Google Docs does.

**Why newer systems use CRDTs:** they push convergence *into the data structure*,
so correctness doesn't depend on a server-imposed order → enables P2P,
offline-first, local-first. The historical knock was **metadata overhead** (Seph
Gentle's 100KB trace → 83MB on disk / 1.1GB RAM in early Automerge). Kleppmann's
**columnar encoding** cut it to ~1.5–2× raw size; **Yjs got the same trace to
~160KB**. Gentle's optimized Rust CRDT later hit ~6M edits/sec. His conclusion
(an ex-OT advocate): *"I was wrong. CRDTs are the future."*

| Dimension | OT | CRDT |
| --------- | -- | ---- |
| Central server | Required in practice | Optional (P2P/offline) |
| Algorithm complexity | Transform fns subtle; TP2 a minefield | Complex structure, composes cleanly |
| Metadata overhead | Low | Higher (unique IDs, tombstones) |
| Intention preservation | Good | Good for sequences; LWW discards losers |

Note: as of 2026, **neither Google Docs nor Figma has migrated to CRDTs** — OT
and LWW run in production at huge scale.

Sources: [Seph Gentle — "CRDTs are the future"](https://josephg.com/blog/crdts-are-the-future/) ·
[Seph Gentle — "CRDTs go brrr"](https://josephg.com/blog/crdts-go-brrr/) ·
[Marijn Haverbeke — Collaborative Editing in ProseMirror](https://marijnhaverbeke.nl/blog/collaborative-editing.html)

---

## 3. Yjs

**What it is.** The de-facto open-source CRDT framework for real-time collab
editing (MIT, ~22k★; AFFiNE, Evernote, GitBook, Linear, JupyterLab, ...).

**Algorithm — YATA.** A sequence CRDT. Each inserted item is identified by a
`{client, clock}` pair (Lamport-style ID); concurrent inserts at the same spot
resolve deterministically by linking each item to its left/right origin and
ordering siblings by ID.

**Data model.** `Y.Map` (LWW per key), `Y.Array` (YATA-ordered), `Y.Text` (rich
text with a delta format), `Y.Xml*` (trees). Nest arbitrarily; serialize to JSON.
Bindings for ProseMirror, Quill, CodeMirror, Monaco, Slate, Lexical, TipTap.

**Sync protocol.** Op-based with **delta sync via state vectors**: a peer sends
its *state vector* (compact `{client → clock}` summary); the other returns only
the missing updates. **Awareness protocol** is a *separate ephemeral channel* for
cursors/selections/presence — broadcast, never persisted into the doc.
**Providers** are pluggable transports (`y-websocket`, `y-webrtc`, Hocuspocus)
and compose independently with **persistence providers** (`y-indexeddb`, ...).

**Encoding & GC.** Compact binary `Uint8Array` (V1 + a columnar V2). Three
compaction mechanisms: struct merging (sequential inserts coalesce), deletion
(content → metadata-only tombstone), GC (deleted-parent children collapse). The
100KB-trace benchmark lands ~160KB on disk; documents grow *sublinearly*.

**Borrow for syncd:** (1) the **separate ephemeral awareness channel** is a
clean idea even for a DB-sync engine — keep presence out of the synced state;
(2) the **state-vector delta handshake** is the general "what are you missing?"
pattern.

Sources: [github.com/yjs/yjs](https://github.com/yjs/yjs)

---

## 4. Automerge

**What it is.** A CRDT library for **local-first** apps — a JSON-like document
you branch, edit offline, and merge automatically ("git for data structures").
**Core in Rust** (`automerge-rs`) via FFI to JS+WASM. 2.0 rewrite = big perf jump.

**Data model.** JSON-like (nested maps, lists, text, counters). Unlike Yjs, keeps
the **full change history** by default → time-travel.

**Sync protocol (the notable part).** Incremental sync over any reliable,
in-order transport:
- **Heads:** a set of change hashes uniquely identifying a point in history (the
  DAG frontier). Comparing heads tells you whether two docs are in sync.
- **Bloom filter handshake:** each sync message includes a **Bloom filter** of
  all changes the sender has since last sync + the sender's heads. The receiver
  checks its changes against the filter to find ones the sender is *probably*
  missing, and sends those. False positives (never false negatives) mean it may
  take a round or two, but it avoids sending the full change set. Sync state is
  per-peer.

**Storage.** A **columnar format** that compresses CRDT bookkeeping while
retaining full history (group same-typed fields into columns, then RLE/delta
compress — ideal for repetitive edit logs).

**Borrow for syncd:** the **heads + Bloom-filter** negotiation is a more
bandwidth-clever cursor than our monotonic offset — overkill for v1 (a server
sequence is simpler), but the reference if we ever go P2P. The **columnar
encoding** lesson generalizes to any append-only log we persist.

Sources: [github.com/automerge/automerge](https://github.com/automerge/automerge) ·
[Automerge 2.0 (HN)](https://news.ycombinator.com/item?id=34586433)

---

## 5. Figma's multiplayer

**What it is.** Deliberately **NOT a full CRDT and NOT OT** — a server-
authoritative, per-property **last-write-wins** system inspired by CRDT *concepts*
but simplified because there *is* a central server. (This is the closest CRDT-
adjacent design to syncd's choice.)

**Data model.** A tree of objects, each with properties. The server tracks **the
latest value any client sent for a given (object, property)** — sync granularity
is the individual property.

**Merge.** Per-property LWW: different properties of the same object never
conflict; same property → the server's last-received value wins. **No timestamps
needed — the server defines event order** ("last" = last to reach the server).
**Text caveat:** whole text value is one property → concurrent edits don't merge
char-by-char ("AB or BC, never ABC"). **Anti-flicker:** clients discard incoming
server changes that conflict with their own unacknowledged local changes.

**Tree / reparenting.** Parent is a **property on the child** (preserves identity
during concurrent moves); child ordering uses **fractional indexing** (insert
between siblings by averaging indices). Concurrent reparenting can form a
**cycle** → the **server rejects** cycle-forming updates.

**Borrow for syncd:** Figma validates the entire premise — **server-authoritative
per-property LWW is enough for a serious product**, and you can shed nearly all
CRDT metadata when you have a central authority. The fractional-index trick is
how we'd order a list without a sequence CRDT. The anti-flicker rule is exactly
our optimistic-then-reconcile concern.

Sources: [How Figma's multiplayer technology works](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/)

---

## 6. Liveblocks

**What it is.** Commercial real-time collab *infrastructure* (rooms, presence,
storage, comments). You build on their hosted sync engine.

**Storage** — three conflict-aware structures inspired by CRDTs: **`LiveObject`**
(≈ Object, per-property server-authoritative LWW), **`LiveList`** (≈ Array,
convergent add/remove/move resolution — *not* naive LWW; preserves concurrent
inserts), **`LiveMap`** (≈ Map). Persists in the room. **Presence** is the
*ephemeral* channel (cursors, selection) — same durable-vs-ephemeral split as Yjs
awareness. Hosted WebSocket sync; also offers a **Yjs integration**.

**Borrow for syncd:** another confirmation of the durable-Storage vs
ephemeral-Presence separation, and that `LiveObject` per-property LWW is the
pragmatic default mirroring Figma and our own choice.

Sources: [Liveblocks Storage docs](https://liveblocks.io/docs/ready-made-features/multiplayer/sync-engine/liveblocks-storage)

---

## 7. Brief: Collabs, Loro, Diamond Types, ProseMirror/TipTap

- **Collabs.** A TS CRDT *framework* emphasizing composability; build your own
  CRDTs or compose building blocks (Peritext rich-text, Fugue sequence, list-
  with-move). Research-grade (Matthew Weidner, CMU).
  [Collabs docs](https://collabs.readthedocs.io/en/latest/)
- **Loro.** Newer **Rust** CRDT lib (JS via WASM) with built-in time-travel;
  builds on Diamond Types' "OT-like CRDT" and the **eg-walker** algorithm.
  [github.com/loro-dev/loro](https://github.com/loro-dev/loro)
- **Diamond Types.** "World's fastest CRDT" (Seph Gentle, Rust); the ~6M
  edits/sec result; **eg-walker** replays an event graph to produce OT-equivalent
  merges with CRDT decentralization.
  [github.com/josephg/diamond-types](https://github.com/josephg/diamond-types)
- **ProseMirror collab / TipTap.** `prosemirror-collab` is **OT-style** ("OT
  without the T") — a central authority assigns linear order; clients send
  **steps**, rebase on rejection, resubmit. **TipTap** typically swaps in **Yjs**
  for collaboration to get offline/P2P.
  [ProseMirror collab](https://marijnhaverbeke.nl/blog/collaborative-editing.html)

---

## Cross-Engine Synthesis

### Where CRDT systems converged
1. **Compact binary + columnar encoding** (Yjs V2, Automerge) — the reason CRDTs
   went from "1.1GB RAM" to viable.
2. **A separate ephemeral awareness/presence channel** (Yjs, Liveblocks, Figma)
   — durable merge-able state strictly apart from transient cursor/selection
   noise. **syncd adopts this idea even though it's a DB-sync engine.**
3. **Append-only op/change log + compaction** (content-addressed changes,
   tombstone GC).
4. **Delta sync via state summaries** — Yjs state vectors, Automerge heads +
   Bloom filter. Nobody ships the whole document.
5. **Unique IDs + tombstones for sequences**, fought with GC.

### The key tradeoff: automatic merge vs server-authoritative
- **Full CRDT (Yjs, Automerge, Loro, Diamond Types):** the *data structure*
  decides → true P2P/offline/local-first/E2E (server can be a dumb relay). Cost:
  per-element metadata, tombstones, hard to enforce server-side invariants.
- **Server-authoritative LWW (Figma, Liveblocks):** the *server* decides →
  trivial access control/validation/server logic, easy to reason about. Cost:
  needs connectivity, no true P2P, concurrent same-property writes lose the loser.
- **OT (Google Docs, ProseMirror):** server-authoritative but transforms ops →
  preserves fine-grained text intention; cost is transform complexity + server
  dependency.

### When to choose CRDT editing over DB sync (syncd's decision criteria)
Choose **CRDT editing** when the unit of concurrency is *sub-record* (characters
in a paragraph, shapes on a canvas), you need offline/P2P automatic merge, or you
want local-first ownership / E2E (server as relay). Choose **DB sync (syncd)**
when the data is fundamentally **relational records**, you have/want a server
with business logic, and conflicts are rare or acceptably resolved at row/field
granularity. Choose **server-authoritative LWW (Figma-style)** for the middle
ground — which is exactly where syncd sits, having borrowed Figma/Liveblocks'
per-property LWW rather than adopting a full CRDT.

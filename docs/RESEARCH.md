# syncd — Research

The canonical research document for **syncd**, a minimal local-first sync engine
built from scratch. This file consolidates what we learned surveying all three
families of "sync engine" and the theory underneath them.

It is a **reference** document, not an implementation plan. Read it once
end-to-end to build a mental model; then come back to specific sections — and
into the three deep-dive docs it points to — when you implement a feature.

The deep-dives this doc sits on top of:

- [`local-first-db-reference.md`](./local-first-db-reference.md) — the family we
  picked (Linear, Replicache/Zero, ElectricSQL, PowerSync, RxDB, WatermelonDB,
  CouchDB).
- [`crdt-reference.md`](./crdt-reference.md) — the collaborative CRDT family
  (Yjs, Automerge, Figma, Liveblocks) — surveyed, not chosen.
- [`foundations-reference.md`](./foundations-reference.md) — logical clocks,
  HLCs, LWW, Merkle reconciliation, CDC/WAL, transfer models, consistency.
- [`industry-references.md`](./industry-references.md) — the source list.

---

## 0. Goals and constraints

- **Minimal local-first sync engine.** A local store that works offline, applies
  mutations optimistically, and reconciles with a server-authoritative backend.
  Nothing more in v1.
- **Deep research first, then build.** This document (plus the three deep-dives)
  is that research.
- **Learning project.** The point is to *understand* sync engines by building
  one. Claude coaches; the author writes the code (see `CLAUDE.md`).
- **Correctness over features.** Idempotency, ordering, monotonic cursors, and
  deterministic conflict resolution come before anything else.
- **Minimal dependencies.** Node builtins over external packages, always. Every
  dep is one we must audit and understand.
- **Document architecture, not implementation.** *What* and *why* live here;
  *how* lives in the code and commit messages.

---

## 1. The big picture — three families, one decision

"Sync engine" means three genuinely different things. The first job of the
research was to tell them apart and pick one.

```
                        ┌─────────────────────────────┐
                        │   "Build a sync engine"      │
                        └──────────────┬──────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        ▼                              ▼                              ▼
┌───────────────┐            ┌───────────────────┐          ┌──────────────────┐
│ Local-first   │            │ Collaborative     │          │ File / blob sync │
│ DB sync       │ ◀── PICK   │ CRDT editing      │          │                  │
│               │            │                   │          │                  │
│ unit: rows    │            │ unit: chars /     │          │ unit: files /    │
│ /documents    │            │ list elements     │          │ content blocks   │
│               │            │                   │          │                  │
│ conflict:     │            │ conflict:         │          │ conflict:        │
│ server order  │            │ automatic (CRDT)  │          │ winner + .copy   │
│ + LWW/app     │            │                   │          │                  │
│               │            │                   │          │                  │
│ Linear,       │            │ Yjs, Automerge,   │          │ rsync, Syncthing,│
│ Replicache/   │            │ Liveblocks, Figma │          │ Dropbox, Git     │
│ Zero, Electric│            │ (LWW variant)     │          │                  │
│ PowerSync,RxDB│            │                   │          │                  │
└───────────────┘            └───────────────────┘          └──────────────────┘
```

### Why local-first DB sync

1. **Most common meaning + richest design space.** Cursors, op-logs, optimistic
   mutations, rebase/replay, partial replication — the interesting problems live
   here in their clearest form. CRDT editing hides them inside a data structure;
   file sync mostly sidesteps them.
2. **Maps cleanly onto TS client + small server** — the shape we want for a
   learning project.
3. **The hard problems are explicit.** Ordering, idempotency, optimistic apply,
   reconciliation — we *want* to confront these directly rather than delegate
   them to a CRDT library.

We keep a **merge interface** so a CRDT collection can slot in later (per-field
LWW is itself the simplest CRDT — an LWW-register), but full collaborative
editing is **out of scope for v1**. Full reasoning: `ARCHITECTURE.md §0` and
`crdt-reference.md` synthesis.

### What the three families share

Despite different units and conflict models, all three answer the same four
questions (`foundations-reference.md` mental model):

1. **What changed?** (checksums / version cursors / WAL / op logs)
2. **What does the other side already have?** (cursors / Merkle trees / state
   vectors / version vectors)
3. **How to transfer the difference?** (full-state / delta / op-log)
4. **What if both changed the same thing?** (LWW / deterministic winner /
   conflict copy / CRDT merge / three-way merge)

syncd's answers: server op-log · per-client monotonic cursor · op-log + full-
state bootstrap · per-field LWW with HLC.

---

## 2. What the DB-sync family converged on

The single most important finding (full detail in
`local-first-db-reference.md` synthesis):

1. **A monotonic version/cursor per client.** Every engine has a "where am I up
   to" token — Linear `lastSyncId`, Replicache `cookie`, Electric `offset`,
   PowerSync `checkpoint`, RxDB `checkpoint`, WatermelonDB `lastPulledAt`,
   CouchDB `_changes` seq. The server answers "give me everything since X."
2. **Sync = op/transaction log + checkpoint.** An append-only change log plus a
   cursor into it. Bootstrap = read from the start (or a snapshot), then tail.
3. **Optimistic local apply + later reconciliation.** Universal.
4. **Bootstrap → catch-up → live tail**, with an explicit caught-up signal.
5. **Server hints (cheap) + pull (reliable).** Replicache poke, Electric
   long-poll. Separate "something changed" from the data transfer.
6. **Partial / query-scoped replication is table stakes** — but it's the *last*
   thing each engine added, not the first.

The sharpest divergence is **server-authoritative total order** (Linear,
Replicache/Zero, PowerSync, Electric, WatermelonDB) **vs CRDT convergence**
(cr-sqlite, Evolu, Triplit-LWW). syncd takes the server-authoritative branch.

---

## 3. The agent of correctness: ordering, idempotency, cursors

This is the heart of the project, and where the theory (`foundations-reference.md`
Part B) earns its place.

- **Server total order is "free" causal ordering.** With a central server, the
  authoritative order is simply the order ops commit to the op-log — a monotonic
  sequence number. This is why DB-sync engines **don't need vector clocks**
  (those are for P2P, where there's no common coordinator). `foundations B1`.
- **The cursor must only move forward.** A cursor that can go backwards is a
  resync bug. It's opaque to the client — the client only stores "last cursor
  pulled" and sends it back. `foundations A5` (CouchDB `_changes`).
- **Everything idempotent.** Re-pushing an applied `mutationID` is a no-op;
  re-applying a known patch is a no-op. Re-delivery is the normal case.
  `foundations B6`.
- **HLCs for "newest wins."** Wherever a field conflict resolves by timestamp,
  the timestamp is a **Hybrid Logical Clock** (`{ physical, counter, nodeId }`),
  never a raw wall clock — otherwise clock skew silently drops writes.
  `foundations B2, B3`.

**Non-goals (documented so we don't drift into them):** vector/version vectors
(P2P only), Merkle anti-entropy (repair/P2P only), rsync-style byte deltas (blob
only), general CRDT library (collaboration only).

---

## 4. Local store & optimistic mutations

(Implements `ARCHITECTURE.md §2, §3`.)

The client keeps **confirmed state** (server-acknowledged) and a **pending op
queue** (local, unconfirmed) as separate structures. Reads return
`apply(confirmed, pending)` so the UI always sees its own writes
(read-your-writes — `foundations B7`).

A **mutation is a named, deterministic function** (`createTodo`,
`toggleComplete`), not a raw row write. It runs locally immediately and
authoritatively on the server later. The reconciliation is **rebase/replay**
(Replicache, SQLSync — `local-first-db-reference.md §2, §9`):

```
on pull(server patch, serverLastMutationID):
  state    = confirmed                      # rewind
  state    = apply(state, patch)            # apply authoritative delta
  confirmed = state
  pending  = pending.filter(op => op.id > serverLastMutationID)  # drop confirmed
  view     = apply(confirmed, pending)      # replay still-pending on top
```

The mutator contract — **deterministic given (args, base state)** — is what lets
client and server agree. PowerSync's alternative (don't advance the checkpoint
while the upload queue is dirty — `§4`) is a simpler invariant worth weighing
against full rebase/replay.

Linear is the reference for the surrounding machinery: object graph + IndexedDB
+ `__transactions` table + three bootstrap modes (`§1`).

---

## 5. The sync protocol

(Implements `ARCHITECTURE.md §4, §5`.)

Replicache's three verbs are the model:

- **push** — client sends its batch of pending mutations (`{ id, name, args, hlc
  }`); server applies in `mutationID` order, records the new high-water mark.
- **pull** — client sends its cursor; server returns `{ cursor, patch,
  lastMutationID }`. `pull(cursor=null)` is the full-state bootstrap; later pulls
  are deltas.
- **poke** — contentless "pull now" hint over a cheap channel (SSE / payload-less
  WebSocket).

v1 transport is **HTTP** (`POST /push`, `POST /pull`) + poke. WebSocket
*streaming of data* is a later optimization. Electric's lesson: making pull a
cacheable HTTP request keyed on an opaque offset, with `up-to-date` /
`must-refetch` control messages, is a clean and scalable shape
(`local-first-db-reference.md §3`).

**Change representation.** An `Op` is `{ mutator, args, hlc, baseVersion? }`. The
server assigns each committed op a global monotonic sequence; that sequence is
the pull cursor. Per-client `mutationID` (the optimistic high-water mark) is
distinct from the global sequence. Transfer model = **op-log + full-state
bootstrap** (`foundations B6`).

---

## 6. The server

(Implements `ARCHITECTURE.md §6`.)

Two server styles in the references:

- **App-owns-the-DB** (Replicache, WatermelonDB, RxDB) — the engine is a client
  library; you implement push/pull against your own store, tracking a cursor +
  `lastMutationID`. Maximum flexibility, more glue. **← syncd v1.**
- **Engine-owns-a-replica** (Zero's zero-cache, Electric, PowerSync) — a service
  tails the backend's logical-replication/WAL stream and serves shapes/queries
  with incremental view maintenance. More powerful, much more machinery.
  `foundations B5`.

syncd v1 is a tiny app-owns-the-DB reference server: an in-memory (then SQLite)
op-log + materialized state behind `/push` and `/pull`. It is **authoritative** —
re-runs each mutator, decides conflicts, assigns the global sequence. The client
never decides cross-client order.

---

## 7. Conflict resolution

(Implements `ARCHITECTURE.md §7`.)

Layered, simplest-first:

1. **Server-authoritative ordering removes most conflicts.** There is no
   "concurrent" once the server linearizes ops. Different fields never conflict.
2. **Per-field LWW with HLC** for same-field scalar conflicts (an LWW-register
   CRDT — `crdt-reference.md §1`). Linear, Dexie, Figma all do per-field/
   per-property LWW.
3. **Deterministic winner for whole-record fallbacks** — CouchDB's rule (a
   replica-independent choice), never raw timestamp, so every replica agrees
   (`local-first-db-reference.md §8`).
4. **App-defined resolution via mutators** — because mutators re-run on the
   server, prefer `increment(n)` over `set(value)` to *avoid* conflicts entirely.

LWW's dangers (`foundations B3`) are real; every LWW site in code carries a
comment pointing there.

---

## 8. Repo layout & dependencies

pnpm workspaces, mirroring `../cog` (`ARCHITECTURE.md §8`):

```
packages/
├── syncd/      # public entry / glue + (later) CLI
├── core/       # Op, HLC, mutators, merge — shared by client & server
├── client/     # local store, pending queue, rebase/replay, sync client
├── server/     # reference server: op-log, materialized state, /push /pull
└── protocol/   # wire types (PushRequest, PullResponse, cursor, patch)
```

Clean seams: `protocol` has no deps; `core` is shared; `client` and `server` both
depend on `core` + `protocol` but never on each other. The client/server symmetry
(same mutators run on both sides) is the point of factoring `core` out.

**Minimum dep footprint:** likely just `typescript` + `@biomejs/biome` +
`vitest` + `@types/node` to start. Candidates to add *only with justification*:
a schema lib (or hand-rolled validation), a SQLite driver when we add
persistence, a tiny HTTP framework (or Node's `http`). HLC, idempotency, cursors,
rebase/replay are all from-scratch — they're the *point*.

---

## 9. Build order (summary — full checklist in `TODO.md`)

The milestone spine, chosen so each step is runnable:

- **M0** scaffolding (pnpm workspaces, biome, tsc, 5 empty packages).
- **M1** core types + **HLC** (the first real, testable unit).
- **M2** in-memory local store with confirmed/pending split + reactive reads.
- **M3** mutators + optimistic apply (client only, no server yet).
- **M4** reference server: op-log + `/push` + `/pull` (in-memory).
- **M5** the sync client + **rebase/replay** — the whole loop closes here.
- **M6** poke channel (SSE) so clients don't poll.
- **M7** persistence (SQLite/IndexedDB) + bootstrap modes.
- **M8** per-field LWW with HLC + the merge interface.
- **M9** partial replication ("shapes" / sync rules).
- **M10** simulation testing (Dropbox-style determinism, `foundations A3`).
- **M11** polish + a real example app.

Tests come in from **M1** — unlike a UI-heavy project, a sync engine has
testable correctness invariants from the very first unit (the HLC). Property/
simulation testing (M10) is where the real confidence comes from.

---

## 10. Open questions

Conscious choices to make before they ossify:

1. **Rebase/replay vs PowerSync's "don't advance while dirty."** Full
   rebase/replay (Replicache) is more flexible; the checkpoint-gate (PowerSync)
   is a simpler invariant. Default = rebase/replay, but prototype both in M5.
2. **In-memory KV vs SQLite from the start.** SQLite gives us queries + a real
   persistence story but adds a dep + WASM complexity in the browser. Default =
   in-memory KV through M6, SQLite at M7.
3. **Schema/validation: hand-rolled or a library?** Mutator args cross the wire.
   Default = hand-rolled type guards in v1, revisit if it gets painful.
4. **Patch format.** JSON Merge Patch, JSON Patch (RFC 6902), or a bespoke
   key-level diff? Default = bespoke key-level diff (simplest to make idempotent),
   decide in M4.
5. **One client group / multi-tab.** Replicache shares a cache across tabs in a
   client group. Default = single client in v1; multi-tab is a later concern.
6. **How far to take partial replication.** Static per-client filters (Linear
   sync groups) vs dynamic query-driven shapes (Zero/Electric). Default = static
   filters in M9; query-driven is a research spike, not a v1 promise.

---

## 11. What this doc is not

- Not an implementation guide. The three reference docs cover *how* the reference
  engines do each piece; this doc is the *what* and *why* for syncd.
- Not a final design. The milestones will reveal things we're wrong about. Update
  this doc when that happens — don't let it drift.
- Not a spec. No acceptance criteria. Each milestone is "demo it works on the
  happy path (and the re-delivery / offline path), then move on."

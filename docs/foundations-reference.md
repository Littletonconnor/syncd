# Sync Foundations — Theory & File-Sync Reference

The building blocks every sync engine is made of, plus the file/blob-sync systems
that pioneered them. Researched 2026-05, primary-source-cited.

> **How to read this doc.** Part A is real file/blob sync systems (rsync,
> Syncthing, Dropbox, Git, CouchDB) — read for the *algorithms*, not because
> syncd is a file syncer (it isn't). Part B is the theory syncd actually depends
> on (logical clocks, HLC, LWW, Merkle, CDC, transfer models, consistency
> models). The synthesis at the end says exactly which blocks syncd needs and
> which it can skip.

## Mental model

Every sync engine answers four questions:
1. **What changed?** (checksums, version cursors, WAL, op logs)
2. **What does the other side already have?** (negotiation, Merkle trees,
   checkpoints, version vectors)
3. **How to transfer the difference?** (full-state, delta, or op-log)
4. **What if both sides changed the same thing?** (LWW, deterministic winner,
   conflict files, CRDT merge, three-way merge)

---

# PART A — File / Blob Sync Systems

## A1. rsync — delta transfer via rolling checksum + block matching

One-directional file sync (Tridgell & Mackerras) that updates a destination to
match a source sending only the differences. The **receiver** splits its old
"basis" file into fixed blocks and computes **two checksums per block**: a
**weak 32-bit rolling checksum** (updatable in O(1) as a window slides) and a
**strong checksum** (MD5). The **sender** computes the rolling checksum at
*every byte offset*, cheaply checking against the received set, verifying hits
with the strong checksum. Match → emit a block reference; no match → append a
literal byte and roll forward one byte. The rolling checksum makes "find any old
block anywhere in the new file" an O(n) scan, tolerating inserts/deletes.

**Conflict handling.** None — one-directional. **Transfer model.** Delta.
**Relevance to syncd:** a *blob* optimization. A record/document engine ships
changed fields/ops, not byte-level diffs. Not used by syncd.

Sources: [How Rsync Works](https://rsync.samba.org/how-rsync-works.html) ·
[tech report](https://rsync.samba.org/tech_report/node3.html)

## A2. Syncthing — Block Exchange Protocol (BEP)

Serverless P2P continuous file sync. Each device keeps a **local model** per
folder: per-file metadata + a per-file **version** counter + **block hashes**
(SHA-256, 128 KiB–16 MiB blocks). Devices exchange models; the union, **picking
the highest version per file, is the "global model."** Each device requests only
the **missing blocks** (block-level dedup). Discovery is local (LAN
broadcast) + global (discovery server). **Conflict handling:** concurrent edits →
the loser kept on disk as `<name>.sync-conflict-...` (zero data loss, manual
resolution) — it picks a winner and sidelines the loser, never merges.

**Relevance to syncd:** the "highest version wins + keep a conflict copy"
pattern is the file-world's blunt version of LWW; instructive contrast to
field-level merge.

Sources: [BEP v1 spec](https://docs.syncthing.net/specs/bep-v1.html)

## A3. Dropbox — Nucleus sync engine

Desktop sync engine rewritten in **Rust** (shipped 2020), replacing the old
Python engine. **Content-addressed blocks** (hash-identified, block-level dedup).
A **three-tree model**: **remote** (server view), **local** (disk view), and
**synced** (last fully-synced = common ancestor); the **Planner** diffs the three
and emits convergence ops — effectively a **three-way merge over filesystem
trees**. Strong-consistency protocol with a server-side commit log ("file
journal"). Almost all logic on **one deterministic Control thread** → enables
**simulation testing** (millions of randomized scenarios, asserting invariants).

**Relevance to syncd:** the three-tree (remote / local / common-ancestor) model
is exactly our (confirmed / optimistic-view / confirmed-as-base) split, and the
*determinism enables exhaustive testing* lesson is one to copy directly.

Sources: [Rewriting the heart of our sync engine](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine) ·
[Testing sync at Dropbox](https://dropbox.tech/infrastructure/-testing-our-new-sync-engine)

## A4. Git — content-addressed Merkle DAG + fetch/push negotiation

Object model: four content-hashed types — **blob**, **tree**, **commit**,
**tag** — forming a **Merkle DAG** (identical content = same hash = stored once;
any change ripples up). **Refs** are mutable pointers into the immutable DAG.
**Fetch/push negotiation (haves/wants):** server advertises refs; client sends
`want <sha>` for what it wants and `have <sha>` for what it has; server finds a
common ancestor and streams a **packfile** of exactly the missing objects.
**Conflict handling — three-way merge:** find the **merge base** (common
ancestor), compare base→A and base→B; non-overlapping changes auto-merge,
same-region changes produce conflict markers.

**Relevance to syncd:** the haves/wants negotiation is the general form of
"client sends cursor, server sends the diff." The merge-base concept is why a
confirmed-state base is essential to correct rebase/replay.

Sources: [Git internals: transfer protocols](https://git-scm.com/book/en/v2/Git-Internals-Transfer-Protocols)

## A5. CouchDB / PouchDB — MVCC replication

Covered fully in [`local-first-db-reference.md §8`](./local-first-db-reference.md)
because it's really a *database* sync protocol. Key foundational ideas it
contributes: the **`_changes` monotonic sequence cursor** (resumable
incremental sync) and the **deterministic, replica-independent conflict winner**
(converge without consensus).

---

# PART B — Foundational Theory

## B1. Logical clocks: Lamport, vector clocks, version vectors, DVV

| Clock | Captures | Detects concurrency? | Size | Use |
| ----- | -------- | -------------------- | ---- | --- |
| **Lamport** | A total order consistent with happens-before | **No** | 1 int | Tiebreaking, ordered logs |
| **Vector clock** | Full causal order | **Yes** | O(#nodes) | Detect concurrent updates |
| **Version vector** | Causal history of a replicated object | **Yes** | O(#replicas) | Replicated storage |
| **Dotted version vector** | Causality + which value came from which write | **Yes**, per-value | O(#replicas)+dot | Riak, sibling control |

- **Lamport:** counter per process; bump on local event, `max(local, recv)+1` on
  receive. `A→B ⇒ L(A)<L(B)`, but **not the converse** (smaller timestamp ≠
  caused). Add node ID for a total order.
- **Vector clock:** vector of per-node counters; compare element-wise. Neither
  dominates → **concurrent** (real conflict). Cost grows with node count.
- **Version vector:** a vector clock applied to one object's update history.
- **DVV:** version vector + a **dot** `(node, counter)` tagging the exact write;
  bounds sibling explosion under many concurrent clients (Riak ≥2.0).

**One line:** Lamport gives *an* order; vector/version vectors tell you *whether
an order even exists* (vs concurrent).

**Relevance to syncd:** **with a central server we get total order for free** —
the server's commit sequence *is* a causal order. We use a Lamport-style server
sequence as the cursor and **skip vector/version vectors entirely** (they earn
their keep only in P2P). See the synthesis.

Sources: [Lamport timestamp](https://en.wikipedia.org/wiki/Lamport_timestamp) ·
[Riak causal context](https://docs.riak.com/riak/kv/latest/learn/concepts/causal-context/) ·
[DVV paper](https://gsd.di.uminho.pt/members/vff/dotted-version-vectors-2012.pdf)

## B2. Hybrid Logical Clocks (HLC)

Kulkarni et al. (2014). **Combines wall-clock time with a logical counter** so a
timestamp is both roughly real-time-meaningful *and* causally safe. Physical
clocks drift (NTP imperfect) → can't safely order causal events; pure logical
clocks drift from real time and are human-meaningless. HLC keeps a logical clock
that stays close to physical time while capturing happens-before.

**Algorithm (timestamp `(l, c)`):** `l` = largest physical time seen; `c` =
tiebreak counter when `l`s equal. Local/send: `l' = max(l, pt)`; if `l'==l` then
`c'=c+1` else `c'=0`. Receive `(lm, cm)`: `l' = max(l, lm, pt)`, bump `c` from
whichever contributor shares the new `l`. Compare `(l, c)` lexicographically.

**Who uses it.** CockroachDB, MongoDB, YugabyteDB, many sync engines (Evolu).

**Relevance to syncd:** **the pragmatic default timestamp wherever we do LWW.**
~40 lines. Removes the clock-skew lost-update class. It produces a total order
(doesn't *detect* concurrency like a vector clock), which is exactly what LWW
wants. `ARCHITECTURE.md §5` builds on this.

Sources: [HLC paper](https://cse.buffalo.edu/tech-reports/2014-04.pdf) ·
[Sookocheff explainer](https://sookocheff.com/post/time/hybrid-logical-clocks/)

## B3. Last-Write-Wins (LWW) and its dangers

On conflict, keep the highest-timestamp write (+ deterministic tiebreak); discard
the rest. Simple, O(1). **Dangers:**
- **Clock skew → silent lost updates.** A slow-clock node stamps a *newer* write
  with a *past* timestamp; an older write elsewhere wins; new data silently
  discarded.
- **No merge.** Concurrent edits to different fields → one whole version kept,
  the other thrown away (mitigate with **per-field** LWW).
- **Tombstone / delete-wins surprises** on short timescales.
- Aphyr: timestamp-LWW can violate strong/eventual/causal/read-your-writes
  consistency unless clocks are monotonic.

**Mitigations:** monotonic per-replica clock; **HLC over raw wall-clock**;
**per-field LWW** (LWW-register); or merge-instead-of-discard CRDTs.

**Relevance to syncd:** we use **per-field LWW with HLC** as the default. Every
place LWW appears in code must carry a comment pointing here so nobody mistakes
it for a free lunch.

Sources: [Aphyr: trouble with timestamps](https://aphyr.com/posts/299-the-trouble-with-timestamps)

## B4. Merkle trees / Merkle search trees — set reconciliation

A tree of hashes (leaves hash data chunks, internal nodes hash children, root
summarizes all). Two replicas find *exactly which subset differs* by comparing
hashes top-down: equal roots → identical; unequal → recurse only into differing
subtrees → O(log n) round-trips + O(differences) data. The standard
**anti-entropy** mechanism in Dynamo, Cassandra, Riak, Syncthing, Git, IPFS.
**Merkle search trees (MST)** are balanced + history-independent (structure
depends only on the key set, not insertion order).

**Relevance to syncd:** **not needed in v1** — with a reliable server cursor you
don't need anti-entropy. Keep it in the back pocket for a "client and server
disagree, do a deep re-sync/repair" path, and for any future P2P.

Sources: [Dynamo anti-entropy & Merkle trees](https://medium.com/@adityashete009/anti-entropy-and-merkel-trees-amazon-dynamodb-part-4-efbf1f7285c0)

## B5. CDC / WAL / logical replication as a sync source

Instead of polling/diffing, **tap the database's own change log** for an ordered,
reliable stream of every row change. **Postgres:** the **WAL** (every change, each
with a monotonic **LSN**) → **logical decoding** (`wal_level=logical` +
`pgoutput`/`wal2json`) → row-level events; a **replication slot** is a resumable
server-side bookmark (which LSN), and a **publication** is the table set.
**Debezium-style CDC** sits on top. The LSN is a ready-made **monotonic cursor**
— analogous to CouchDB's `_changes`.

**Relevance to syncd:** this is how the *engine-owns-a-replica* servers (Zero,
Electric, PowerSync) get their change feed. syncd's v1 *app-owns-the-DB* server
synthesizes its own op-log instead, but if we later tail a real Postgres, this is
the door.

Sources: [Debezium Postgres connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html) ·
[Mastering Postgres replication slots](https://www.morling.dev/blog/mastering-postgres-replication-slots/)

## B6. Three transfer models: full-state vs op-log vs delta-state

| Model | Sent | Channel needs | Pros | Cons |
| ----- | ---- | ------------- | ---- | ---- |
| **Full-state** | Entire current state | None — idempotent; may drop/reorder/dup | Dead simple; self-healing | Bandwidth ∝ total size |
| **Operation log** | Each mutation (op) | **Causal, exactly-once delivery** | Tiny messages; full intent/history | Needs reliable ordered transport |
| **Delta-state** | Small diff between states | May drop/reorder/dup (merged via join) | Small **and** robust over lossy links | More complex to compute |

**Rule of thumb:** start **op-log** if you control an ordered/reliable transport
(WebSocket/HTTP + server sequence) and want minimal bandwidth + an audit log; use
**delta-state** for lossy/intermittent P2P; keep a **full-state** path for
bootstrap/repair.

**Relevance to syncd:** we are **op-log + a full-state bootstrap path**. Pushed
mutations are ops; the initial `pull(cursor=null)` is full-state; steady-state
pulls are deltas (patches). No delta-state CRDTs in v1.

Sources: [Delta State Replicated Data Types](https://arxiv.org/pdf/1603.01529)

## B7. Consistency models relevant to sync

Weakest → strongest-useful:
- **Eventual consistency (EC).** If updates stop, replicas eventually converge.
  Says nothing about *what* they converge to.
- **Read-your-writes.** After a client writes, its later reads reflect it.
  Critical for offline UX — the user must never lose their own just-made edit.
  Free if the client reads its local store first.
- **Causal consistency.** If A causally precedes B, every replica sees A before
  B. The strongest model achievable while staying available under partition, and
  usually "good enough."
- **Strong Eventual Consistency (SEC) — the CRDT guarantee.** Replicas with the
  **same set of updates** are in the **same state** regardless of order;
  deterministic, self-stabilizing. SEC = EC + order-independent merge.
- **Linearizability.** One global order, every read sees the latest write. Needs
  consensus → sacrifices availability under partition → incompatible with
  offline-first.

**Relevance to syncd:** we target **causal + read-your-writes** for the local
session. Because the server linearizes ops, the *confirmed* state is effectively
strongly ordered, while the *optimistic* layer gives instant read-your-writes.
We do **not** chase SEC/CRDT guarantees in v1 (server authority replaces them).

Sources: [Shapiro et al. CRDTs](https://www.lip6.fr/Marc.Shapiro/papers/2011/CRDTs_SSS-2011.pdf) ·
[EC vs SEC vs strong](https://www.baeldung.com/cs/eventual-consistency-vs-strong-eventual-consistency-vs-strong-consistency)

## B8. "Local-first software" (Ink & Switch)

The 2019 essay (Kleppmann et al.) defining software combining local-app
responsiveness/ownership with cloud collaboration — *"you own your data, in
spite of the cloud."* The **seven ideals**: (1) no spinners, (2) work isn't
trapped on one device, (3) network optional (offline read *and write*), (4)
seamless collaboration, (5) the long now (longevity), (6) security & privacy by
default, (7) you retain ownership & control. It frames **CRDTs as the enabling
technology** but is candid they were immature for rich apps, and sketches the
recurring architecture: a **local DB as primary copy** + **background sync** —
exactly syncd's shape.

**Relevance to syncd:** ideals 1–3 are our hard requirements; 4 (real-time
multi-user) is the CRDT family's territory we deferred; 5–7 are aspirational
later milestones. syncd reaches the local-first ideals via server-authoritative
sync rather than CRDTs — a legitimate point on the spectrum.

Sources: [Local-first software](https://www.inkandswitch.com/essay/local-first/)

---

## Synthesis — which blocks syncd actually needs

Target shape: a Node/edge server + many JS/TS clients that work **offline** and
**converge**.

**syncd needs:**
- **A per-client monotonic cursor** (B5/A5) — the single most important
  primitive. Resume from "last cursor pulled" → resumable, idempotent
  incremental sync; read-your-writes falls out.
- **Causal ordering** (B1/B7) — nearly free via the server's op sequence; mostly
  matters client-side when merging local + remote.
- **HLCs as the default timestamp** (B2/B3) wherever we do "newest wins."
- **A conflict policy per data shape** (B3) — per-field LWW for scalars;
  CRDT/explicit merge reserved for collections; a *deterministic* winner (not
  raw timestamp) for any whole-record fallback (A5).
- **Idempotent apply + a full-state bootstrap path** (B6).

**syncd can SKIP (unless we go P2P or rich collaboration):**
- **Full vector/version vectors** (B1) — O(#replicas) cost; only needed when
  peers have no common coordinator. The central server gives ordering for free;
  detect write conflicts via a base-version check (optimistic concurrency).
- **A general CRDT library for everything** (B7/B8) — per-field LWW + server
  authority is simpler and adequate; adopt Yjs/Automerge only where multi-writer
  merge of rich structures is genuinely required (see `crdt-reference.md`).
- **Merkle-tree anti-entropy** (B4) — keep for a deep-resync repair path / future
  P2P.
- **rsync-style rolling-checksum delta** (A1) — a blob optimization, irrelevant
  to record sync.

**Pragmatic default stack:**
> Local store as source of truth (read-your-writes) → every mutation is a local
> op with an **HLC timestamp** + base version → **monotonic server op-log** as
> authoritative causal order → clients pull incrementally via a **resumable
> cursor** → **per-field LWW for scalars, explicit/CRDT merge for collections**,
> deterministic winner for whole-record fallbacks → **full-state bootstrap +
> idempotent apply** for new/diverged clients.

Upgrade paths: add **vector clocks/DVVs** for P2P; add a **CRDT library** for
collaborative rich structures; add **Merkle anti-entropy** when datasets outgrow
cursor-based repair; tail a real **WAL** (B5) when moving to the
engine-owns-a-replica server model.

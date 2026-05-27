# Industry References for Building a Sync Engine

A curated reading list and synthesis of public writing on sync engines, assembled
to inform the design of **syncd**. Sources span ~2011–2026. The per-engine and
per-topic detail lives in the three deep-dive docs; this file is the *index* and
the "what to read first" guide.

> **How to read this doc.** Follow the links for primary reading; the **Patterns
> Synthesis** at the bottom is the distilled "what every DB-sync engine has
> converged on." For full breakdowns, jump to the deep-dives:
> [`local-first-db-reference.md`](./local-first-db-reference.md),
> [`crdt-reference.md`](./crdt-reference.md),
> [`foundations-reference.md`](./foundations-reference.md).

## Table of contents

**Local-first DB sync (our family)**
1. Linear — How Linear's sync engine works
2. Replicache & Zero (Rocicorp)
3. ElectricSQL — Shapes over HTTP
4. PowerSync — checkpoint sync
5. RxDB — generic replication protocol
6. WatermelonDB — pull/push sync
7. CouchDB / PouchDB — MVCC replication
8. Dexie Cloud, cr-sqlite, Evolu, TinyBase, SQLSync

**Collaborative CRDT editing (surveyed)**
9. Yjs / Automerge
10. Figma multiplayer / Liveblocks
11. Seph Gentle / Kleppmann on CRDT performance & OT-vs-CRDT

**Foundations**
12. Logical clocks & HLC
13. LWW dangers (Aphyr)
14. Merkle reconciliation (Dynamo)
15. CDC / WAL / logical replication
16. CRDTs & consistency models (Shapiro et al.)
17. Local-first software (Ink & Switch)
18. File sync — rsync, Syncthing, Dropbox, Git

19. **Patterns Synthesis**

---

## Local-first DB sync (our family)

### 1. Linear — How Linear's sync engine works
- **Sources:** [wzhudev reverse-engineering SUMMARY](https://github.com/wzhudev/reverse-linear-sync-engine/blob/main/SUMMARY.md) · [marknotfound writeup](https://marknotfound.com/posts/reverse-engineering-linears-sync-magic/) · [Linear's own talks (search "Tuomas Artman Linear sync")]
- **Read for:** the object-graph + monotonic `syncId` cursor + three bootstrap
  modes + optimistic transactions with rollback. The closest analogue to syncd.
- **Informs syncd:** our cursor / `lastMutationID` split mirrors Linear's
  `lastSyncId`; bootstrap modes inform M7. Detail: `local-first-db-reference.md §1`.

### 2. Replicache & Zero (Rocicorp)
- **Sources:** [How Replicache Works](https://doc.replicache.dev/concepts/how-it-works) · [Server push](https://doc.replicache.dev/reference/server-push) · [zero.rocicorp.dev](https://zero.rocicorp.dev/)
- **Read for:** the **mutator rebase/replay** model and the push/pull/poke verbs.
  Zero for the later query-driven + incremental-view-maintenance evolution.
- **Informs syncd:** rebase/replay *is* syncd's reconciliation (`ARCHITECTURE.md
  §3`); push/pull/poke *is* syncd's protocol (`§4`). Detail: `§2`.

### 3. ElectricSQL — Shapes over HTTP
- **Sources:** [Electric intro](https://electric.ax/docs/intro) · [Shape HTTP API](https://electric.ax/docs/api/http)
- **Read for:** making pull a cacheable HTTP request keyed on an opaque `offset`,
  with `up-to-date` / `must-refetch` control messages.
- **⚠ Currency:** Electric pivoted to read-path-only; older CRDT/local-SQLite
  posts are stale. Detail: `§3`.

### 4. PowerSync — checkpoint sync
- **Sources:** [Sync types](https://docs.powersync.com/sync/types) · [June 2025 / Rust core](https://www.powersync.com/blog/powersync-update-june-2025)
- **Read for:** the "don't advance the checkpoint while the upload queue is dirty"
  invariant — a simpler alternative to full rebase/replay (open question in
  `RESEARCH.md §10`). Detail: `§4`.

### 5. RxDB — generic replication protocol
- **Sources:** [RxDB replication](https://rxdb.info/replication.html) · [Conflicts & revisions](https://rxdb.info/transactions-conflicts-revisions.html)
- **Read for:** the minimal `pullHandler(checkpoint) → { documents, checkpoint }`
  contract. Cautionary contrast: RxDB resolves conflicts on the *client*; we
  chose server-side. Detail: `§6`.

### 6. WatermelonDB — pull/push sync
- **Sources:** [Sync frontend](https://watermelondb.dev/docs/Sync/Frontend) · [Sync backend](https://watermelondb.dev/docs/Sync/Backend)
- **Read for:** the simplest possible protocol (one `lastPulledAt` timestamp +
  grouped `{created, updated, deleted}`), and abort-on-stale-push as cheap
  optimistic concurrency. A good "v0.5" mental model. Detail: `§7`.

### 7. CouchDB / PouchDB — MVCC replication
- **Sources:** [Replication Protocol](https://docs.couchdb.org/en/stable/replication/protocol.html) · [Conflict model](https://docs.couchdb.org/en/stable/replication/conflicts.html)
- **Read for:** the **`_changes` monotonic cursor** (the ancestor of the whole
  family) and the **deterministic, replica-independent conflict winner** (converge
  without consensus). Detail: `§8` + `foundations-reference.md A5`.

### 8. Dexie Cloud · cr-sqlite · Evolu · TinyBase · SQLSync
- **Sources:** [Dexie Cloud consistency](https://dexie.org/cloud/docs/consistency) · [cr-sqlite](https://github.com/vlcn-io/cr-sqlite) · [Evolu](https://www.evolu.dev/docs/how-evolu-works) · [TinyBase](https://tinybase.org/) · [SQLSync](https://sqlsync.dev/posts/stop-building-databases/)
- **Read for:** Dexie's "re-execute the operation server-side" idea; SQLSync's
  WASM-reducer git-style rebase (purest rebase/replay); cr-sqlite/Evolu as the
  CRDT counterpoint. Detail: `§9`.

---

## Collaborative CRDT editing (surveyed, not chosen)

### 9. Yjs / Automerge
- **Sources:** [github.com/yjs/yjs](https://github.com/yjs/yjs) · [github.com/automerge/automerge](https://github.com/automerge/automerge)
- **Read for:** YATA + state-vector delta sync (Yjs); heads + Bloom-filter
  negotiation + columnar storage (Automerge). Borrowed ideas: the separate
  ephemeral awareness channel; binary/columnar encoding for append-only logs.
  Detail: `crdt-reference.md §3, §4`.

### 10. Figma multiplayer / Liveblocks
- **Sources:** [How Figma's multiplayer works](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/) · [Liveblocks Storage](https://liveblocks.io/docs/ready-made-features/multiplayer/sync-engine/liveblocks-storage)
- **Read for:** **server-authoritative per-property LWW** at scale (the design
  closest to syncd's choice) + fractional indexing + anti-flicker. Detail:
  `crdt-reference.md §5, §6`.

### 11. CRDT performance & OT-vs-CRDT
- **Sources:** [Seph Gentle — CRDTs are the future](https://josephg.com/blog/crdts-are-the-future/) · [CRDTs go brrr](https://josephg.com/blog/crdts-go-brrr/) · [Marijn Haverbeke — ProseMirror collab](https://marijnhaverbeke.nl/blog/collaborative-editing.html)
- **Read for:** the metadata-overhead history and why a central server lets you
  shed almost all CRDT machinery (the justification for *not* using a CRDT).
  Detail: `crdt-reference.md §2`.

---

## Foundations

### 12. Logical clocks & HLC
- **Sources:** [Lamport timestamp](https://en.wikipedia.org/wiki/Lamport_timestamp) · [HLC paper](https://cse.buffalo.edu/tech-reports/2014-04.pdf) · [HLC explainer](https://sookocheff.com/post/time/hybrid-logical-clocks/) · [DVV paper](https://gsd.di.uminho.pt/members/vff/dotted-version-vectors-2012.pdf)
- **Read for:** why a central server means we *skip* vector clocks, and why HLC
  is the right timestamp for LWW. Detail: `foundations-reference.md B1, B2`.

### 13. LWW dangers
- **Source:** [Aphyr — The trouble with timestamps](https://aphyr.com/posts/299-the-trouble-with-timestamps)
- **Read for:** exactly how raw-wall-clock LWW silently loses data. The reason
  every LWW site in syncd uses an HLC. Detail: `foundations-reference.md B3`.

### 14. Merkle reconciliation
- **Source:** [Dynamo anti-entropy & Merkle trees](https://medium.com/@adityashete009/anti-entropy-and-merkel-trees-amazon-dynamodb-part-4-efbf1f7285c0)
- **Read for:** O(log n) set reconciliation — a repair/P2P tool, not a v1 need.
  Detail: `foundations-reference.md B4`.

### 15. CDC / WAL / logical replication
- **Sources:** [Debezium Postgres connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html) · [Postgres replication slots](https://www.morling.dev/blog/mastering-postgres-replication-slots/)
- **Read for:** how engine-owns-a-replica servers get their change feed; the door
  if syncd ever tails a real Postgres. Detail: `foundations-reference.md B5`.

### 16. CRDTs & consistency models
- **Sources:** [Shapiro et al. — CRDTs (PDF)](https://www.lip6.fr/Marc.Shapiro/papers/2011/CRDTs_SSS-2011.pdf) · [EC vs SEC vs strong](https://www.baeldung.com/cs/eventual-consistency-vs-strong-eventual-consistency-vs-strong-consistency)
- **Read for:** the consistency vocabulary (EC / read-your-writes / causal / SEC /
  linearizable) and where syncd targets (causal + read-your-writes). Detail:
  `foundations-reference.md B7`.

### 17. Local-first software (Ink & Switch)
- **Source:** [Local-first software](https://www.inkandswitch.com/essay/local-first/)
- **Read for:** the seven ideals and the "local DB as primary copy + background
  sync" architecture — syncd's north star (reached via server authority, not
  CRDTs). Detail: `foundations-reference.md B8`.

### 18. File sync — rsync, Syncthing, Dropbox, Git
- **Sources:** [How Rsync Works](https://rsync.samba.org/how-rsync-works.html) · [Syncthing BEP](https://docs.syncthing.net/specs/bep-v1.html) · [Dropbox Nucleus](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine) · [Git transfer protocols](https://git-scm.com/book/en/v2/Git-Internals-Transfer-Protocols)
- **Read for:** delta transfer (rsync), block exchange (Syncthing), the three-tree
  model + simulation testing (Dropbox — directly relevant to syncd's M10), and
  haves/wants negotiation + three-way merge (Git). Detail:
  `foundations-reference.md A1–A4`.

---

## Patterns Synthesis — what DB-sync engines converged on

The distilled list. If you read nothing else, read this and `RESEARCH.md §2`.

1. **A per-client monotonic cursor.** "Give me everything since X." The single
   most important primitive. Resumable, idempotent incremental sync; read-your-
   writes falls out for free.
2. **Sync = append-only change log + a cursor into it.** Bootstrap = read from
   the start (or a snapshot), then tail.
3. **Optimistic local apply + asynchronous reconciliation.** Writes are instant;
   the authoritative result reconciles later via **rebase/replay** (rewind to
   confirmed, apply server patch, replay still-pending).
4. **Mutations as named deterministic functions**, run on *both* client and
   server — not raw row writes. Prefer ops that *avoid* conflicts
   (`increment`) over ops that cause them (`set`).
5. **Server-authoritative total order** removes the need for vector clocks; a
   central server gives causal ordering for free.
6. **Per-field LWW with HLC** for scalar conflicts; deterministic winner for
   whole-record fallbacks; never raw wall-clock LWW.
7. **Separate "notify" (cheap poke) from "transfer" (reliable pull).**
8. **Idempotency everywhere** — re-delivery and retries are the normal case.
9. **Partial / query-scoped replication** — table stakes, but the *last* thing
   to add, not the first.
10. **Determinism enables exhaustive testing** (Dropbox) — a sync engine's
    correctness is testable from the first unit (the HLC) and provable by
    simulation.

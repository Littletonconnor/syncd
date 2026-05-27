# Local-First Database Sync Engines — Reference

Deep dive on the engine family **syncd belongs to**: sync a local store with a
server backend, offline-first, optimistic mutations, server-authoritative
conflict resolution. Researched 2026-05. Sources cited per engine.

> **How to read this doc.** §1–§2 (Linear, Replicache/Zero) are the engines we're
> copying most directly — read those closely. §3–§9 are breadth. The
> **cross-engine synthesis** at the bottom is the distilled "what this family
> converged on" — that's what `ARCHITECTURE.md` is built from.
>
> Two accuracy flags: **ElectricSQL** has pivoted to a read-path-only HTTP/Shapes
> engine — older "from the inventors of CRDTs" posts describe a dead
> architecture. And **license terms** (esp. Replicache, Triplit) drift — verify
> against each repo before relying on them.

---

## 1. Linear's Sync Engine (LSE)

**What it is.** A bespoke, server-authoritative object-sync engine powering
Linear. Not open source; documented via Linear's talks and a CTO-endorsed
reverse-engineering effort. The client holds a normalized in-memory object graph
(MobX-observable models) backed by IndexedDB; the server is the source of truth
and assigns a global total order to all changes.

**Storage.**
- *Client:* Dual layer. **IndexedDB** persists all models plus a
  `__transactions` table of pending local mutations. An in-memory **Object
  Pool** (a MobX-observable `Map` keyed by UUID) holds hydrated models.
  Properties carry decorator metadata (`@Property`, `LazyReference`,
  `LazyBackReference`, ephemeral properties) controlling persistence, indexing,
  and lazy loading. A `__schemaHash` triggers IndexedDB migration on schema
  change.
- *Server:* Authoritative DB issuing a monotonically incrementing **`syncId`**
  (a global version counter — total ordering, vs CRDTs' partial ordering).

**Sync protocol.**
- Client mutations are bundled into **Transactions** (create/update/delete/
  archive), queued, batched, and stored in `__transactions` until acknowledged.
- The server executes transactions, advances `syncId`, and broadcasts **delta
  packets** (sync actions carrying a `syncId`) to subscribed clients over a
  **persistent WebSocket**. Delta packets may differ from the original
  transaction because of server side-effects (e.g. history records).
- **`lastSyncId`** is the client's version cursor (highest applied `syncId`);
  **`firstSyncId`** is the snapshot point captured during bootstrap so the
  client can incrementally catch up.
- **Bootstrapping** has three modes: *full* (complete snapshot → IndexedDB →
  selective hydration; triggered when no local store / `lastSyncId` undefined /
  schema outdated), *partial* (`PartialStore` fetches models on demand), and
  *lazy hydration* (properties materialized only on access).
- **`subscribedSyncGroups`** gate which delta streams a client receives
  (user/team/role-based partial replication).

**Conflict resolution.** Last-writer-wins, arbitrated by the server's total
`syncId` ordering. No CRDTs.

**Optimistic mutations & rollback.** Local state updates immediately; the
transaction sits in `__transactions` with reversibility metadata. If the server
rejects it, the local change is rolled back.

**Why it matters to syncd.** This is the closest analogue to our target: object
graph + monotonic server cursor + bootstrap modes + optimistic transactions with
rollback. Our `lastMutationID`/cursor split mirrors their `lastSyncId`.

**License / language / maturity.** Proprietary; TypeScript; production-mature.

Sources: [wzhudev reverse-engineering SUMMARY](https://github.com/wzhudev/reverse-linear-sync-engine/blob/main/SUMMARY.md) ·
[marknotfound writeup](https://marknotfound.com/posts/reverse-engineering-linears-sync-magic/) ·
[fujimon notes](https://www.fujimon.com/blog/linear-sync-engine)

---

## 2. Replicache & Zero (Rocicorp)

### Replicache

**What it is.** A client-side sync framework that models its local store like
git, with arbitrary application-defined conflict resolution via **mutators**.
This is the rebase/replay model `ARCHITECTURE.md §3` adopts wholesale.

**Storage.**
- *Client:* A persistent ordered key-value **Client View** in IndexedDB. Each
  tab is a `Replicache` instance with a `clientID`; instances sharing a `name`
  form a **client group** sharing one cache.
- *Server:* Your datastore. Tracks a **cookie** (opaque version of canonical
  state) and **`lastMutationID`** per client.

**Sync protocol — push/pull/poke.**
- **Push:** client batches pending mutations (each: mutator name, args,
  sequential `mutationID`) to your **push endpoint**; server applies them in
  order and records the highest `lastMutationID`.
- **Pull:** client sends its cookie + `clientGroupID` to your **pull endpoint**;
  server returns a new cookie, a **patch** (diff), and `lastMutationIDChanges`.
- **Poke:** contentless server hint (over WebSocket/SSE/pubsub) telling clients
  to pull now rather than poll on a timer. Replicache is transport-agnostic; you
  implement both endpoints.

**Conflict resolution.** Application-defined inside mutators (arbitrary JS). On
pull, Replicache **rebases**: rewinds the Client View to last server state,
applies the patch, then **replays** pending mutations (those with `mutationID >
lastMutationID`) on top, atomically revealing the result and firing
**subscriptions**. Confirmed mutations are dropped.

**Optimistic mutations & rollback.** Core model — mutators run locally and
immediately mutate the Client View; the authoritative re-run happens on the
server, and rebase/replay reconciles. "Rollback" is implicit: a pending mutation
the server resolved differently simply recomputes on replay.

**License / language / maturity.** Source-available (revenue/funding-gated —
verify current terms); TypeScript; mature but superseded by Zero for new work.

Sources: [How Replicache Works](https://doc.replicache.dev/concepts/how-it-works) ·
[Server-push reference](https://doc.replicache.dev/reference/server-push) ·
[Local Mutations](https://doc.replicache.dev/byob/local-mutations)

### Zero

**What it is.** Rocicorp's successor: a query-driven sync engine. A query
language (**ZQL**) runs against both a client-side row cache and the server,
with a server component (**zero-cache**) maintaining a synced replica of your
Postgres.

**Storage.** *Client:* a store of recently-used rows (persisted locally).
*Server (zero-cache):* a **SQLite replica** of your Postgres kept current via
**logical replication** (consuming the WAL).

**Sync protocol.** A ZQL query runs against the **local cache first** (instant),
and in parallel is sent to the server, which streams **authoritative results**
back; those are cached client-side. **Synced queries:** zero-client subscribes
by sending the query name + args; zero-cache feeds Postgres replication changes
into open queries with **incremental view maintenance (IVM)** — sending granular
diffs, not full result sets. Transport is WebSocket.

**Mutations.** CRUD mutators and **custom mutators** (server-authoritative
functions). Optimistic apply, Replicache-style rebase reconciliation.

**Partial replication.** Fundamentally query-driven — only rows matching live
ZQL queries sync.

**Why it matters to syncd.** Zero is where we'd go *after* v1 if we want
query-driven partial replication + IVM. We're deliberately not starting here —
it's a lot of machinery (a replica + a WAL tailer + an IVM engine).

**License / language / maturity.** Open-source (verify); TS + zero-cache server;
GA 2025, evolving.

Sources: [zero.rocicorp.dev](https://zero.rocicorp.dev/) ·
[Synced Queries](https://zero.rocicorp.dev/docs/synced-queries) ·
[Queries](https://zero.rocicorp.dev/docs/queries)

---

## 3. ElectricSQL (Electric)

**What it is.** A **read-path** sync engine for Postgres. Syncs subsets
("Shapes") out to clients over plain HTTP. **Currency note:** Electric *pivoted
away* from its earlier CRDT + embedded-SQLite/local-write design. Today it is
read-path only — writes go back through your own API; there is no built-in CRDT
write-path anymore.

**Storage.** *Server:* the Electric sync service sits in front of Postgres,
consuming **logical replication** and serving Shape Logs over HTTP; stateless,
horizontally scalable, CDN-cacheable. *Client:* whatever you want (in-memory,
PGlite, TanStack DB).

**Sync protocol — Shape Log over HTTP.** A **Shape** is a live query (table +
where + columns), materialized as a **Shape Log** of logical operations.
**`offset`** is the client's position in the log; initial request uses
`offset=-1` for the full log. Server returns a **`handle`** identifying the
shape instance. An **`up-to-date`** control message signals caught-up. **Live
mode:** client re-requests with `live=true` + offset + handle; server
**long-polls** (holds the request open until new data or timeout) — streaming
implemented over *cacheable HTTP*, not WebSockets. **`must-refetch`** tells the
client to discard and resync.

**Why it matters to syncd.** Electric is the cleanest argument for "make pull a
cacheable HTTP request keyed on an opaque offset." Our v1 pull borrows this
shape. The "up-to-date" / "must-refetch" control messages are worth copying.

**License / language / maturity.** Open-source (Apache-2.0, verify); service in
Elixir, clients in TS; the HTTP/Shapes engine is GA.

Sources: [Electric intro](https://electric.ax/docs/intro) ·
[Shape HTTP API](https://electric.ax/docs/api/http)

---

## 4. PowerSync

**What it is.** A SQLite⇆backend sync layer. A service syncs partial data from
Postgres/MongoDB/MySQL into on-device **SQLite**, with client SDKs managing local
persistence, reactivity, and uploading writes.

**Sync protocol — checkpoint-based.** Server defines per-client data via **Sync
Rules** (SQL-like bucket definitions). The client downloads data up to a server
**checkpoint**. Local writes apply on top of the last checkpoint **and** persist
to an **upload queue**. **Crucially: while the upload queue is non-empty, the
client does not advance to a new checkpoint.** Only after the server acknowledges
all local changes does the client advance. This guarantees ordering and means
**the client never resolves conflicts locally.**

**Conflict resolution.** Server-authoritative. Your backend applies uploaded
writes (your own upload handler) and decides conflicts; the client replays its
queue against each new checkpoint.

**Notable design.** A **Rust core SQLite extension** (`powersync-sqlite-core`) is
moving sync state out of the per-language SDKs, leaving SDKs to handle only
networking.

**Why it matters to syncd.** The "don't advance the checkpoint while the upload
queue is dirty" invariant is a clean way to avoid a class of reconciliation bugs
— worth considering as an alternative to full rebase/replay.

**License / language / maturity.** Client SDKs + Rust core open-source; service
has OSS + managed offerings. SDKs in Dart, JS/TS, Kotlin, Swift, RN; mature.

Sources: [powersync.com](https://powersync.com/) ·
[Sync types](https://docs.powersync.com/sync/types) ·
[June 2025 update / Rust core](https://www.powersync.com/blog/powersync-update-june-2025)

---

## 5. Triplit

**What it is.** A full-stack syncing database: the *same* database runs in the
browser and on the server, connected over WebSockets, with first-class query
subscriptions.

**Sync protocol.** WebSocket-based **incremental view maintenance** on both
sides: the server computes **granular diffs** for each open query and pushes only
changed entities. **Query subscriptions** (`subscribe`) are the live form of
`fetch`.

**Conflict resolution.** The data model is itself a **CRDT** with **property-
level last-write-wins** (register CRDTs), so concurrent edits converge without
explicit handlers. (A hybrid: DB-sync ergonomics with CRDT internals.)

**Why it matters to syncd.** Triplit proves per-field LWW registers are enough
for a "feels like a database" sync engine — validating our default conflict
model. Their IVM is the same later-milestone territory as Zero.

**License / language / maturity.** Open-source (verify; often AGPL/commercial
dual); TypeScript; 1.0.

Sources: [triplit.dev](https://www.triplit.dev/) ·
[GitHub aspen-cloud/triplit](https://github.com/aspen-cloud/triplit)

---

## 6. RxDB

**What it is.** A reactive, offline-first JS database with a generic,
transport-agnostic **replication protocol**. You implement `pull`/`push`
handlers against any backend.

**Sync protocol — checkpoint iteration.**
- **`pullHandler(checkpoint, batchSize)`** receives the last **checkpoint** (a
  subset of fields of the last pulled doc, e.g. `updatedAt + id`) or `null`, and
  returns all docs written after it plus a new checkpoint.
- **`pushHandler(changeRows)`** sends client writes; each row carries the
  assumed previous master state; if the actual master differs, the master
  **rejects** and returns its real current state.

**Conflict resolution.** All conflicts resolved **on the client** by the
collection's **conflict handler** — receives conflicting change rows, returns
the resolved document. Default: newest revision wins.

**Why it matters to syncd.** RxDB's `pullHandler(checkpoint)` → `{ documents,
checkpoint }` shape is the minimal pull contract; our `/pull` mirrors it. Note
the *opposite* choice from PowerSync/Linear: RxDB resolves conflicts on the
*client*. We're choosing server-side (Linear/Replicache) — RxDB is the
cautionary contrast.

**License / language / maturity.** Open-source (Apache-2.0) + paid premium
plugins; TypeScript; very mature.

Sources: [RxDB replication](https://rxdb.info/replication.html) ·
[Transactions, Conflicts & Revisions](https://rxdb.info/transactions-conflicts-revisions.html)

---

## 7. WatermelonDB

**What it is.** A SQLite-backed reactive database for React/RN optimized for
large datasets via lazy loading, with a simple two-function sync protocol.

**Sync protocol — pull/push with a timestamp cursor.**
- **`pullChanges({ lastPulledAt, schemaVersion })`** returns all changes across
  collections since **`lastPulledAt`** plus the server's new timestamp; grouped
  per collection into `{ created, updated, deleted }`.
- **`pushChanges({ changes, lastPulledAt })`** sends local changes.
- Cycle: pull (apply remote) → push (send local). The app decides when to call
  `synchronize()` — no automatic streaming/polling.

**Conflict resolution.** Server-authoritative with a guard: if a pushed record
was modified on the server **after `lastPulledAt`**, the server **must abort the
push and return an error**; that record is resolved on the next pull.

**Why it matters to syncd.** The simplest possible protocol — a single timestamp
cursor + grouped changes. A good "v0.5" before we add per-client `mutationID`
tracking. The abort-on-stale-push guard is a cheap optimistic-concurrency check.

**License / language / maturity.** Open-source (MIT); JS/TS; mature, widely used
in RN.

Sources: [Sync frontend](https://watermelondb.dev/docs/Sync/Frontend) ·
[Sync backend](https://watermelondb.dev/docs/Sync/Backend)

---

## 8. CouchDB / PouchDB — the influential ancestor

**What it is.** A document DB whose **replication protocol** (also in PouchDB and
Couchbase Lite) syncs JSON docs between any two peers over HTTP. Hugely
influential on the whole family.

**Data model — MVCC + revision trees.** Every doc has a `_rev` of form
**`N-<hash>`** (generation int + content hash). Updates append a revision whose
parent is the prior `_rev`, building a per-doc **revision tree**. Concurrent
edits create multiple **leaf revisions** (= conflicts).

**Replication algorithm.**
1. Source/target exchange a **Replication Log** with the last **checkpoint** (a
   source `_changes` sequence). Resumable/crash-proof.
2. The replicator reads the source's **`_changes` feed** from the checkpoint — a
   monotonic, per-database **sequence cursor**. *This is the canonical per-replica
   monotonic cursor that the whole family descends from.*
3. Per changed doc, ask the target (`_revs_diff`) **which revisions it's
   missing**, transfer only those plus enough history to splice the tree.
4. Write the new checkpoint.

**Conflict resolution — deterministic winner.** Conflicts aren't errors; both
leaves are kept. Each replica independently picks the **same winner** via a
**deterministic local rule** (longest revision history wins; tie → higher `_rev`
in ASCII order). **No node coordinates with another** — the cluster converges
without consensus. Apps detect (`_conflicts`) and resolve semantically.

**Why it matters to syncd.** Two ideas we adopt: (1) the `_changes` monotonic
cursor *is* our pull cursor, and (2) if we ever pick a whole-record winner, use a
**deterministic, replica-independent** rule — never raw timestamp LWW (see
`foundations-reference.md B3`).

**License / language / maturity.** Apache-2.0; Erlang (CouchDB), JS (PouchDB).

Sources: [Replication Protocol](https://docs.couchdb.org/en/stable/replication/protocol.html) ·
[Replication & conflict model](https://docs.couchdb.org/en/stable/replication/conflicts.html)

---

## 9. Brief: Dexie Cloud, cr-sqlite, TinyBase, Evolu, SQLSync

- **Dexie Cloud.** Sync for Dexie.js (IndexedDB). Syncs **operations with their
  where-clauses**, and the server **re-executes** each operation against current
  data (preserving business rules across offline clients) — adds use globally
  unique IDs. Field-aware merge; same-field LWW with server priority; **deletes
  win over updates**. Commercial managed add-on.
  [Consistency in Dexie Cloud](https://dexie.org/cloud/docs/consistency)
- **cr-sqlite (Vlcn).** A SQLite extension turning tables into CRDTs
  (Convergent Replicated Relations). Transport-agnostic **changesets**; per-column
  CRDTs (LWW / counter / fractional-index). True multi-master, no server
  authority. The CRDT counterpoint to our server-authoritative choice; momentum
  has slowed. [GitHub vlcn-io/cr-sqlite](https://github.com/vlcn-io/cr-sqlite)
- **Evolu.** Local-first on SQLite-WASM. Stores **CRDT messages** (`table, row,
  column, value, timestamp`) with **HLC** timestamps; LWW resolution;
  end-to-end encrypted; uses **Range-Based Set Reconciliation (RBSR)** that
  scales logarithmically. [How Evolu Works](https://www.evolu.dev/docs/how-evolu-works)
- **TinyBase.** Small reactive store with optional CRDT sync via a
  `MergeableStore` + Synchronizer (WebSocket / BroadcastChannel / custom).
  [tinybase.org](https://tinybase.org/)
- **SQLSync.** Offline-first SQLite wrapper. Mutations are a **Reducer** compiled
  to **WASM** (Redux-style) that runs on client (optimistic) and server (globally
  consistent). Sync is a **git-style rebase** of still-pending mutations — the
  purest statement of the rebase/replay model. Largely archived; great design
  reference. [sqlsync.dev](https://sqlsync.dev/posts/stop-building-databases/)

---

## Cross-Engine Synthesis

### Where they've CONVERGED

1. **A monotonic version/cursor per client.** Linear `lastSyncId`, Replicache
   `cookie` + `lastMutationID`, Electric `offset`, PowerSync `checkpoint`, RxDB
   `checkpoint`, WatermelonDB `lastPulledAt`, CouchDB `_changes` seq. The server
   answers "give me everything since X." **→ syncd's pull cursor.**
2. **Sync = transaction/op-log + checkpoint.** Sync is an append-only log of
   changes plus a cursor into it. Bootstrapping = "read from the beginning (or a
   snapshot), then tail it." **→ syncd's server op-log.**
3. **Optimistic local apply + later reconciliation.** Universal. Writes hit the
   local store immediately; authoritative state reconciles asynchronously.
4. **Bootstrap → catch-up → live tail**, with an explicit **caught-up signal**
   (Electric's `up-to-date`).
5. **Server hints (cheap channel) + pull (reliable channel).** Replicache poke,
   Electric long-poll. Separate "something changed" from the data transfer.
   **→ syncd's poke.**
6. **Partial / query-scoped replication is table stakes** (Linear sync groups,
   Electric Shapes, PowerSync Sync Rules, Zero/Triplit synced queries). Nobody
   syncs the whole DB to every client. **→ syncd: designed-for, deferred to a
   later milestone.**

### Where they meaningfully DIVERGE

| Axis | Server-authoritative (our pick) | CRDT (convergent) |
| ---- | ------------------------------- | ----------------- |
| Ordering | Central server assigns global order (Linear, Replicache/Zero, PowerSync, Electric, WatermelonDB, Dexie) | Math guarantees convergence (cr-sqlite, Evolu, TinyBase, Triplit-LWW) |
| Conflicts | Server arbitrates: LWW, reject-and-resync, or arbitrary mutator code | Deterministic merge baked into the type |
| Rollback | Pending mutations rebase/replay on new server state | No rollback — merges always converge |
| Where conflict logic lives | **Server** (Linear, Replicache, PowerSync, Dexie) *or* **client** (RxDB) | In the data type |

Other divergences: read-path-only (Electric) vs read+write (everyone else);
transport (HTTP long-poll vs WebSocket vs manual pull vs agnostic changesets);
query-driven IVM (Zero, Triplit) vs table/shape diffing (RxDB, Electric); local
substrate (SQLite vs IndexedDB vs in-memory vs PGlite).

**syncd's coordinates on this map:** server-authoritative ordering · conflicts
on the *server* · rebase/replay rollback · HTTP push/pull + poke transport ·
in-memory→persisted store · whole-DB sync first, query-driven partial
replication later.

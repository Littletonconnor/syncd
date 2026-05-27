# syncd — Architecture Reference

This is the canonical reference for how **syncd** is structured. It is **not** an
implementation guide — it explains the moving parts, the tradeoffs, and where to
read deeper before touching any one piece.

The supporting reference docs (read these before implementing the matching
section):

- [`RESEARCH.md`](./RESEARCH.md) — the full survey of all three sync families
  and the underlying theory. Read this once end-to-end to build a mental model.
- [`local-first-db-reference.md`](./local-first-db-reference.md) — deep dive on
  the DB-sync engines we're copying (Linear, Replicache/Zero, ElectricSQL,
  PowerSync, RxDB, WatermelonDB, CouchDB).
- [`crdt-reference.md`](./crdt-reference.md) — deep dive on the CRDT editing
  family (Yjs, Automerge, Figma, Liveblocks) — the family we *didn't* pick, and
  why, plus the merge ideas we'll borrow.
- [`foundations-reference.md`](./foundations-reference.md) — logical clocks,
  HLCs, LWW dangers, Merkle reconciliation, CDC/WAL, consistency models.
- [`industry-references.md`](./industry-references.md) — the source list with
  per-source synthesis.

---

## 0. The fork: which sync engine are we building?

There are three families of "sync engine," and they have genuinely different
architectures (see `RESEARCH.md §1`):

| Family | Unit of sync | Conflict model | Canonical refs |
| ------ | ------------ | -------------- | -------------- |
| **Local-first DB sync** | rows / documents | server-authoritative ordering + LWW / app-defined | Linear, Replicache/Zero, ElectricSQL, PowerSync, RxDB |
| **Collaborative CRDT editing** | characters / list elements | automatic, in-data-structure (CRDT) | Yjs, Automerge, Liveblocks, Figma (LWW variant) |
| **File / blob sync** | files / content-addressed blocks | pick-a-winner + conflict copies | rsync, Syncthing, Dropbox, Git |

**We are building local-first DB sync.** Reasons:

1. It's the most common meaning of "sync engine" today and the one with the
   richest, most instructive design space (cursors, op-logs, optimistic
   mutations, rebase/replay, partial replication).
2. It maps cleanly onto a TypeScript client + a small server — exactly the
   shape we want for a learning project.
3. The hard, *interesting* problems (ordering, idempotency, optimistic apply,
   reconciliation) live here in their clearest form. CRDT editing hides them
   inside a data structure; file sync mostly sidesteps them.

We deliberately keep a **merge interface** so a CRDT collection type can be
slotted in later (per-field LWW is itself the simplest CRDT — an LWW-register),
but full collaborative editing is explicitly **out of scope** for v1.

---

## 1. The big pieces

A local-first DB sync engine decomposes into **six** pieces. Each section below
has: **what it does**, the **canonical pattern** (from the references), **what
syncd will do**, and **where to read more**.

```
┌───────────────────────────────────────────────────────────────────┐
│                          CLIENT (browser / node)                  │
│                                                                   │
│  ┌─────────────┐   reads    ┌──────────────────────────────────┐ │
│  │ Application │ ─────────▶ │      Local store (source of      │ │
│  │   (your UI) │ ◀───────── │      truth for reads)            │ │  §2
│  └──────┬──────┘  reactive  │   confirmed state + pending ops  │ │
│         │ mutate            └──────────────────────────────────┘ │
│         ▼                                  ▲                      │
│  ┌─────────────┐  optimistic apply         │ rebase / replay     │  §3
│  │  Mutators   │ ──────────────────────────┘                      │
│  └──────┬──────┘                                                  │
│         │ enqueue op (+ HLC, base version)                        │  §5
│         ▼                                                         │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  Sync client: push pending ops ▲ / pull deltas ▼ at cursor   │ │  §4
│  └───────────────────────┬─────────────────────────────────────┘ │
└──────────────────────────┼────────────────────────────────────────┘
                           │  HTTP push/pull  +  "poke" notify
                           ▼
┌───────────────────────────────────────────────────────────────────┐
│                              SERVER (authority)                   │
│  ┌─────────────────────────┐   ┌─────────────────────────────────┐│
│  │  Op-log (monotonic       │   │  Materialized state             ││  §6
│  │  total order, the cursor)│──▶│  (per-client lastMutationID,    ││
│  │  + per-shape filtering   │   │   pull patches / deltas)        ││
│  └─────────────────────────┘   └─────────────────────────────────┘│
└───────────────────────────────────────────────────────────────────┘
```

| Section | Piece |
| ------- | ----- |
| §2 | Local store (client) |
| §3 | Optimistic mutations & reconciliation |
| §4 | Sync protocol (push / pull / poke) |
| §5 | Change representation & ordering (ops, HLC, cursors) |
| §6 | Server (authority, op-log, partial replication) |
| §7 | Conflict resolution |

---

## 2. Local store (client)

**What it does.** Holds the data the application reads, and works offline. It
stores two things that must stay distinguishable: **confirmed state** (what the
server has acknowledged) and **pending optimistic mutations** (local ops not yet
confirmed). The view the app sees is `confirmed + pending` applied on top.

**Canonical pattern.** Replicache keeps an ordered key-value "Client View" in
IndexedDB plus a queue of pending mutations, and rebases (rewind to confirmed,
apply server patch, replay pending) on each pull. Linear keeps an in-memory
observable object graph backed by IndexedDB plus a `__transactions` table.
PowerSync keeps a SQLite mirror plus an upload queue and *refuses to advance to
a new checkpoint while the queue is dirty*. (See `local-first-db-reference.md
§1, §2, §4`.)

**What syncd will do.**
- A pluggable `Store` interface; v1 implementation is an in-memory key-value
  map with optional persistence (start in-memory, add IndexedDB / SQLite later).
- Keep `confirmed` state and a `pending: Op[]` queue as separate structures.
- Reads return `apply(confirmed, pending)` so the UI always sees its own
  optimistic writes (read-your-writes).
- A reactive subscription mechanism so the UI re-renders when either layer
  changes. Keep it minimal — a `subscribe(query, cb)` that fires on relevant
  key changes, not a full query engine in v1.

**Read more.** `RESEARCH.md §4`, `local-first-db-reference.md §1, §2, §4`.

---

## 3. Optimistic mutations & reconciliation

**What it does.** A mutation is a named, serializable function (`createTodo`,
`toggleComplete`) — *not* a raw row write. The client runs it locally
immediately (optimistic) and enqueues it; the server runs the *same* mutation
authoritatively later. Reconciliation is what happens when the authoritative
result comes back and may differ from the optimistic guess.

**Canonical pattern — rebase / replay (Replicache, SQLSync, Zero).**
1. Each mutation gets a sequential, per-client `mutationID`.
2. On pull, the client receives the server's patch + the highest `mutationID`
   the server has processed for it.
3. The client **rewinds** to confirmed state, **applies** the server patch,
   then **replays** pending mutations whose `mutationID` is greater than the
   server's high-water mark, and atomically swaps in the result.
4. Confirmed mutations are dropped from the pending queue.

This means "rollback" is implicit: a mutation the server resolved differently
simply recomputes against the new confirmed state on the next replay.

**What syncd will do.**
- Mutators are registered by name on both client and server (a shared module).
- The client assigns a monotonic `mutationID` per client and stores
  `{ id, name, args, hlc }` in the pending queue.
- Implement the rebase/replay loop exactly as above. This is the heart of the
  engine — get it right before anything else.
- A mutator must be **deterministic given (args, base state)** so client and
  server agree. Document this loudly; it's the contract that makes the whole
  thing work.

**Read more.** `RESEARCH.md §5`, `local-first-db-reference.md §2` (Replicache).

---

## 4. Sync protocol (push / pull / poke)

**What it does.** Moves pending ops up to the server and confirmed deltas down
to the client, resumably and idempotently.

**Canonical pattern.** Replicache's three verbs are the cleanest model:
- **push** — client sends its batch of pending mutations; server applies them
  in `mutationID` order and records the new high-water mark.
- **pull** — client sends its **cursor** (cookie / `lastSyncId` / offset /
  checkpoint); server returns a new cursor, a **patch** (the delta since that
  cursor), and the per-client `lastMutationID`.
- **poke** — a contentless server→client hint ("something changed, pull now")
  so clients don't poll on a timer.

ElectricSQL implements the pull as a cacheable HTTP long-poll keyed on an
`offset`; CouchDB's `_changes` feed is the same idea at the storage layer; every
engine has *some* monotonic cursor. (See `local-first-db-reference.md §3` and
`foundations-reference.md A5`.)

**What syncd will do.**
- v1 transport is **HTTP**: `POST /push`, `POST /pull`. The pull request carries
  the cursor; the response carries `{ cursor, patch, lastMutationID }`.
- **poke** over a cheap channel (SSE or a WebSocket carrying *no payload*, just
  "pull now"). Decoupling "notify" from "transfer" keeps the data path simple
  and cacheable.
- The cursor is **opaque to the client** and **monotonic** — the client only
  ever stores "last cursor I pulled" and sends it back. Bootstrapping is
  `pull(cursor = null)` → full snapshot → then incremental.
- Everything is **idempotent**: re-pushing an already-applied `mutationID` is a
  no-op; re-applying a patch the client already has is a no-op.

**Read more.** `RESEARCH.md §6`, `local-first-db-reference.md §2, §3`,
`foundations-reference.md B6` (transfer models).

---

## 5. Change representation & ordering

**What it does.** Defines what a "change" *is* on the wire and what gives it an
order. This is where causality and conflict-determinism are won or lost.

**Canonical pattern.**
- **Server total order.** With a central server, the authoritative order is
  simply the order the server commits ops to its op-log — a monotonic sequence
  number. This is "free" causal ordering and is why DB-sync engines don't need
  vector clocks (those are for P2P). See `foundations-reference.md B1`.
- **HLC timestamps for LWW.** Where we resolve a field conflict by "newest
  wins," "newest" must be a **Hybrid Logical Clock** (`{ physical, counter,
  nodeId }`), not a raw wall clock — otherwise clock skew silently drops writes.
  See `foundations-reference.md B2, B3`.
- **Per-client `mutationID`** for the optimistic-mutation high-water mark
  (§3), distinct from the server's global op sequence (the pull cursor).

**What syncd will do.**
- An `Op` is `{ mutator: string, args: JSON, hlc: HLC, baseVersion? }`.
- The server assigns each committed op a global monotonic sequence number; that
  sequence is the pull cursor.
- Implement an HLC module from scratch (it's ~40 lines) — `now()`, `recv(remote)`,
  compare. Use it to stamp every field write for LWW resolution.
- **No vector clocks in v1.** They earn their keep only in P2P. Documented as
  an explicit non-goal so we don't accidentally build for it.

**Read more.** `foundations-reference.md B1, B2, B3`, `RESEARCH.md §5`.

---

## 6. Server (authority)

**What it does.** Owns the truth. Applies pushed mutations in order, maintains
the op-log that defines the global order, computes pull patches per client, and
(eventually) filters what each client receives (partial replication).

**Canonical pattern.** Two server styles in the references:
- **App-owns-the-DB (Replicache, WatermelonDB, RxDB).** The engine is a client
  library; *you* implement push/pull endpoints against your own datastore,
  tracking a cookie + `lastMutationID`. Maximum flexibility, more glue.
- **Engine-owns-a-replica (Zero's zero-cache, ElectricSQL, PowerSync).** A
  service tails the backend DB's logical-replication/WAL stream and serves
  shapes/queries. More powerful (incremental view maintenance, query-driven
  sync) but much more machinery.

**What syncd will do.**
- v1 is the **app-owns-the-DB** style with a tiny reference server: an in-memory
  (then SQLite) op-log + materialized state, exposing `/push` and `/pull`.
- The server is **authoritative**: it re-runs each mutator, decides conflicts,
  and assigns the global sequence. The client never decides cross-client order.
- **Partial replication is a later milestone.** v1 syncs everything to every
  client; "shapes"/"sync rules" (per-client filtered subsets) come after the
  core loop works. Designed for, not built, in v1.

**Read more.** `RESEARCH.md §6`, `local-first-db-reference.md §2, §3, §4`,
`foundations-reference.md B5` (CDC/WAL as a change source).

---

## 7. Conflict resolution

**What it does.** Decides the merged result when two changes touch the same
data. This is the part everyone gets subtly wrong.

**Canonical pattern (layered, from the references).**
1. **Server-authoritative ordering** removes most conflicts: there *is* no
   "concurrent" once the server linearizes ops. Two clients editing different
   fields never conflict.
2. **Per-field LWW with HLC** for same-field scalar conflicts — last (by HLC)
   wins, ties broken by `nodeId`. This is an LWW-register CRDT and is
   deterministic. (Linear and Dexie do same-field LWW; Figma does per-property
   LWW.)
3. **Deterministic winner for whole-record fallbacks** — if we ever pick a
   whole record, use CouchDB's rule (a deterministic, replica-independent
   choice), never raw timestamp, so every replica agrees.
4. **App-defined resolution via mutators** — because mutators re-run on the
   server against authoritative state, the app can express richer rules
   (e.g. "increment" instead of "set") that avoid the conflict entirely.

**What syncd will do.**
- Default: per-field LWW with HLC, behind a `Merge` interface so a field can opt
  into a different strategy (counter, set) later without touching the core.
- Lean on mutators (§3) to *avoid* conflicts rather than resolve them — prefer
  `increment(n)` over `set(value)` wherever the domain allows.
- Document the LWW dangers (`foundations-reference.md B3`) in code comments
  wherever LWW is used, so nobody mistakes it for a free lunch.

**Read more.** `foundations-reference.md B3, B7`, `crdt-reference.md §1`
(CRDT types we might adopt), `local-first-db-reference.md §1, §8`.

---

## 8. Repo layout

pnpm workspaces with small packages, mirroring `../cog`.

```
syncd/
├── package.json                  # workspace root, scripts, tooling
├── pnpm-workspace.yaml
├── biome.json                    # lint + format
├── tsconfig.base.json
├── docs/                         # ← this folder
└── packages/
    ├── syncd/                    # the public entry point / glue + (later) a CLI
    ├── core/                     # Op, HLC, mutators, conflict/merge — shared by client & server
    ├── client/                   # local store, pending queue, rebase/replay, sync client
    ├── server/                   # reference server: op-log, materialized state, /push /pull
    └── protocol/                 # wire types (PushRequest, PullResponse, cursor, patch)
```

**Why packages and not a single `src/`?**
- Mirrors `../cog` and the reference projects.
- Enforces clean seams: `protocol` has no deps; `core` is shared; `client` and
  `server` both depend on `core` + `protocol` but never on each other.
- Makes the client/server symmetry (same mutators run on both sides) explicit
  and auditable.

**Tooling baseline (root):** TypeScript via `tsc`, Biome for lint+format,
Vitest for tests. Node builtins over external packages, always.

---

## 9. What this doc is not

- Not an implementation guide. The reference docs cover *how* the reference
  engines do each piece. This doc is the *what* and *why* for syncd.
- Not a final design. The milestones in `TODO.md` will reveal things we're wrong
  about. Update this doc when that happens — don't let it drift.
- Not a spec. There are no acceptance criteria here. Each milestone is "demo it
  works on the happy path, then move on."

# syncd — TODO

> **Current milestone: M0 — Scaffolding.**
> Work top to bottom. Check items as you complete them.
> Nothing is built yet — this is the first coding milestone.

---

## Locked decisions (don't relitigate)

- **Family:** Local-first DB sync (server-authoritative). *Not* CRDT collaborative
  editing or file sync. See `ARCHITECTURE.md §0`.
- **Runtime:** Node 22 LTS. ESM only (`"type": "module"` everywhere).
- **Workspaces:** pnpm. Bare package names: `syncd`, `core`, `client`, `server`,
  `protocol`. Root is `syncd-monorepo` so the `syncd` package can claim the bare
  name.
- **Build:** TypeScript via **tsc** (stock `typescript` package).
- **Lint/format:** **Biome** only (no eslint, no prettier).
- **Test:** **Vitest** — from M1 (a sync engine is testable from its first unit).
- **License:** MIT.
- **Conflict model:** server-authoritative total order via a monotonic op-log;
  optimistic client mutations rebased/replayed on pull; **per-field LWW with HLC
  timestamps** for scalars; CRDT collections deferred behind a `Merge` interface.
- **Transport:** pluggable. v1 = HTTP `/push` + `/pull` + a "poke" notify channel
  (SSE). WebSocket streaming is a later optimization, not a v1 requirement.
- **Dependencies:** Node builtins over external packages, **always**. Any external
  dep needs a 1-line justification in the commit message.

---

## M0 — Scaffolding

Goal: `pnpm install && pnpm typecheck && pnpm lint && pnpm build && pnpm test`
all succeed with empty packages.

### M0.1 — Root files (do these first, in order)

- [ ] `.gitignore` — `node_modules/`, `dist/`, `.syncd/`, `.DS_Store`, `*.log`
- [ ] `.nvmrc` — `22`
- [ ] `LICENSE` — MIT, your name, year 2026
- [ ] `pnpm-workspace.yaml` — `packages: ['packages/*']`
- [ ] Root `package.json` — `private: true`, `"type": "module"`, name
  `syncd-monorepo`, no runtime deps, script stubs (filled in M0.5)
- [ ] `biome.json` — formatter + linter (recommended ruleset, 2-space indent,
  single quotes, trailing commas)
- [ ] `tsconfig.base.json` — strict, `noUncheckedIndexedAccess`,
  `moduleResolution: "nodenext"`, `module: "nodenext"`, `target: "es2024"`,
  `declaration: true`, `sourceMap: true`
- [ ] `README.md` — already drafted; keep under 12 lines
- [ ] `CLAUDE.md` — already drafted; coach, don't code

### M0.2 — Package skeletons

Five directories, each with `package.json`, `tsconfig.json` (extends root),
`src/index.ts` (empty export), `README.md` (one paragraph).

- [ ] `packages/protocol/` — wire types only. **No internal deps.**
- [ ] `packages/core/` — `Op`, `HLC`, mutator registry, `Merge` interface.
  Depends on: `protocol`.
- [ ] `packages/client/` — local store, pending queue, rebase/replay, sync
  client. Depends on: `core`, `protocol`.
- [ ] `packages/server/` — reference server: op-log, materialized state,
  `/push` `/pull`. Depends on: `core`, `protocol`.
- [ ] `packages/syncd/` — public entry / glue + (later) CLI. Depends on:
  `client`, `server` (for the in-process demo), `core`, `protocol`.

Per-package `package.json` checklist:

- [ ] `name` matches directory (bare, no scope)
- [ ] `"type": "module"`
- [ ] `"main": "./dist/index.js"`, `"types": "./dist/index.d.ts"`
- [ ] `exports` field pointing to `./dist/index.js`
- [ ] `scripts`: `typecheck`, `build`, `test`, `clean`

### M0.3 — Toolchain wiring

- [ ] Install dev deps at root: `typescript`, `@biomejs/biome`, `vitest`,
  `@types/node`. Nothing else.
- [ ] Per-package `tsconfig.json` extends `../../tsconfig.base.json`, sets
  `outDir: "./dist"`, `rootDir: "./src"`, wires upstream packages via
  `references`.

### M0.4 — Root scripts

- [ ] `"typecheck": "pnpm -r typecheck"`
- [ ] `"build": "pnpm -r build"`
- [ ] `"test": "pnpm -r test"`
- [ ] `"lint": "biome check ."`
- [ ] `"format": "biome format --write ."`
- [ ] `"clean": "pnpm -r clean"`

Per-package: `"typecheck": "tsc --noEmit"`, `"build": "tsc"`,
`"test": "vitest run"`, `"clean": "rm -rf dist"`.

### M0.5 — Verification (don't move on until all pass)

- [ ] `pnpm install` — no errors
- [ ] `pnpm typecheck` — green
- [ ] `pnpm lint` — green
- [ ] `pnpm build` — green, `dist/` in every package
- [ ] `pnpm test` — green (no tests yet, command runs and returns 0)

### M0.6 — Commit

- [ ] Single commit: `chore: M0 scaffolding — pnpm workspaces, biome, tsc, 5 packages`

---

## Later milestones (placeholders — expand when the prior one is done)

Per `CLAUDE.md`, only the current milestone gets a granular checklist. These are
one-liners until earned. Rationale for each lives in `RESEARCH.md §9`.

- **M1 — Core types + HLC.** `Op`, ids, and a from-scratch Hybrid Logical Clock
  (`now`/`recv`/`compare`) with thorough unit tests. The first real, testable
  unit. See `foundations-reference.md B2`.
- **M2 — Local store.** In-memory KV with separate `confirmed` + `pending`
  layers, `apply(confirmed, pending)` reads, and reactive `subscribe`. See
  `ARCHITECTURE.md §2`.
- **M3 — Mutators + optimistic apply.** Named deterministic mutators; client-side
  optimistic apply into the pending queue. No server yet. See `§3`.
- **M4 — Reference server.** In-memory op-log + materialized state; `/push` and
  `/pull` over Node `http`; per-client `lastMutationID`; opaque monotonic cursor.
  See `§4, §6`.
- **M5 — Sync client + rebase/replay.** The loop closes: push pending, pull
  delta, rewind/apply/replay. The heart of the engine. Prototype PowerSync's
  checkpoint-gate alternative here too (open question, `RESEARCH.md §10.1`).
- **M6 — Poke channel.** SSE "pull now" hint so clients don't poll. See `§4`.
- **M7 — Persistence + bootstrap.** SQLite (or IndexedDB) store; full vs partial
  bootstrap modes (Linear-style). See `local-first-db-reference.md §1`.
- **M8 — Per-field LWW + Merge interface.** HLC-stamped field writes; pluggable
  per-field merge so a counter/set can opt out of LWW. See `§7`.
- **M9 — Partial replication.** Static per-client filters ("shapes"/sync rules);
  query-driven is a research spike, not a promise. See `RESEARCH.md §10.6`.
- **M10 — Simulation testing.** Deterministic, randomized client/server scenarios
  asserting convergence + idempotency invariants (Dropbox-style). See
  `foundations-reference.md A3`.
- **M11 — Polish + example app.** A small todo/issues app on top of syncd to
  exercise the whole loop end-to-end.

---

## Cross-cutting principles (apply at every milestone)

- **Idempotency, ordering, monotonic cursors, deterministic conflict resolution**
  come before features. See `CLAUDE.md` "Correctness bias."
- **Node builtins over external packages.** `crypto.randomUUID()` not `nanoid`;
  Node `http` not express (until proven painful); `node:test`? No — **vitest
  only**, never mix.
- **No dep without a 1-line justification** in the commit message.
- **Tests from M1 onward.** Every correctness invariant gets a test; M10 makes it
  a simulation.
- **Each milestone gets a single squashed commit** with a clear message.
- **Read `RESEARCH.md` and the three reference docs when unsure about the why.**

---

## Open ideas (parked — promote when ready)

- WebSocket streaming transport (vs HTTP long-poll) as a pull optimization.
- Query-driven partial replication + incremental view maintenance (Zero/Triplit).
- Engine-owns-a-replica server tailing a real Postgres WAL (`foundations B5`).
- A CRDT collection type behind the `Merge` interface (Yjs/Automerge for rich
  fields) — only if a real use case demands sub-record concurrency.
- Multi-tab client groups (shared cache across tabs, Replicache-style).
- Merkle anti-entropy for deep re-sync / repair.
- End-to-end encryption (local-first ideal #6).

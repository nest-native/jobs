# GUIDELINES_NEST_JOBS.md
## Core Philosophy — this library MUST feel native in NestJS + Drizzle projects

`@nest-native/jobs` implements **background jobs in the database you already
have**, nothing more. It is decorator-first, DI-first, and integrates with
`@nestjs-cls/transactional` so the enqueue shares the user's business
transaction. It is **not** a BullMQ replacement or a distributed workflow
engine. **DB-stored cron schedules are in scope since 0.2.0** — a deliberate
reversal of the 0.1 "not a cron scheduler" non-goal: schedules live in a table,
survive restarts, and are runtime-editable, which in-memory `@nestjs/schedule`
timers cannot give a multi-instance deployment.

### 1. Architecture assumptions (never break these)
- **Dialect-agnostic core, dialect-specific stores.** The engine (`JobsService`
  producer, `JobsClaimer` + worker loop, `@JobHandler` discovery, `JobsModule`)
  knows nothing about the SQL dialect. All transactional persistence lives
  behind the `JobStore` interface. Ship **better-sqlite3** (sync), **Postgres**
  (async), and **MySQL** (async) stores; users may provide their own.
- **The Store owns the transactional methods** (`enqueue`, `claimBatch`,
  `mark*`, `retry`). The engine only *calls* them and awaits results from
  outside their transactions — safe on sync and async drivers alike. `enqueue`
  returns the store's native shape (a synchronous `JobRow` on sqlite, a
  `Promise` on pg/mysql) so it composes inside the caller's `@Transactional`
  body on every driver.
- **The uniqueKey contract is identical on all three dialects**: a FULL unique
  index on `(name, unique_key)`; terminal transitions (`markCompleted`,
  `markFailed`) clear `unique_key` to `NULL`, releasing the key. So "unique
  among active jobs" holds everywhere without partial indexes, and a duplicate
  enqueue returns the existing active row (dedup no-op). Never let a dialect
  diverge from this semantic.
- **Schedules ride the same machinery.** The `job_schedules` table is drained
  inside the claimer's tick: a due schedule is claimed with an **atomic
  compare-and-swap on `next_run_at`**, and the occurrence job is inserted **in
  the same store transaction** — exactly-once occurrence handoff on every
  dialect, then normal at-least-once job delivery. Misfire policy (fixed, v1):
  **skip missed occurrences, at most one catch-up** — `next_run_at` always
  advances from *now*, never replayed from the past; enabling a long-disabled
  schedule recomputes from now instead of bursting. Cron parsing, timezones,
  and DST semantics live in **croner** (never hand-roll cron math; default
  timezone is UTC). A schedule row is the source of truth: job outcomes —
  including retry exhaustion of an occurrence — never touch it.
- **Polling claimer, not push.** Delivery is a poll loop with batch claiming,
  priority + due-time ordering, and stuck-job reclaim. LISTEN/NOTIFY-style push
  is out of scope for the 0.x line.
- **Claims are exclusive.** A store's `claimBatch` never hands one job to two
  concurrent callers: `FOR UPDATE SKIP LOCKED` on Postgres and MySQL, inside a
  READ COMMITTED transaction (under InnoDB's default REPEATABLE READ the
  locking read gap-locks every concurrent enqueue). Before 0.4 the claim
  selected unlocked and updated by id, and two workers ran the same jobs.
  - On a node-postgres `Pool` the Postgres stores run their transactions on a
    client they check out themselves (`dialects/postgres/transaction.ts`),
    never through drizzle's `transaction()`. That one leaves the checked-out
    client without an `error` listener and sends BEGIN outside its cleanup, so
    a dropped connection crashed the process or leaked a pool slot.
- **Outcomes are fenced on the claim (0.5+).** `markCompleted`, `retry` and
  `markFailed` take the `JobClaim` (`id`, `claimedBy`, `claimedAt`) and apply
  only while the job is still `processing` under exactly that claim, resolving
  `false` otherwise; the claimer counts those as `TickReport.lost`. Before 0.5
  they matched on the id alone, so a worker that stalled past `stuckTimeoutMs`
  could complete, retry or fail a job another worker was running.
  - On Postgres each transition runs in its own READ COMMITTED transaction
    (`fenced()` over `readCommitted()`): under a SERIALIZABLE default the fenced
    UPDATEs abort each other (40001) while both claims still hold their jobs,
    and under REPEATABLE READ a concurrent write to the row fails the
    transition. The real-Postgres specs pin both.
  - A batch held past `stuckTimeoutMs` skips its remaining jobs (the first
    always runs), and a failed completion write throws out of `tick()` rather
    than counting as a failed run.
  - `RunnerConfig` resolves through `resolveRunnerConfig()`: an `undefined`
    key keeps its default (an unset `WORKER_ID` must not claim under no owner,
    which no fenced transition could match), and invalid values throw, at
    `runWorkerLoop` start as well as per tick.
- **A concurrency fix lands with a real-database spec that fails on the
  unfixed code**: hold the contended rows from a second connection, warm the
  pool so two claims really overlap, or set the server default isolation per
  pool (`options: '-c default_transaction_isolation=serializable'`). PGlite is
  one connection and cannot show a race.
- **An isolation pin is proven against the server**, never by recording the
  config a store hands drizzle: the real-Postgres specs read
  `SHOW transaction_isolation` on the store's own connection inside its
  transaction (pool and single `Client`, server default SERIALIZABLE), and the
  real-MySQL spec shows an enqueue does not wait on a paused claim, which
  REPEATABLE READ's gap locks would make it do.
- **The SQLite job claim opens with `BEGIN IMMEDIATE`.** A deferred transaction
  reads first and asks for the write lock at its UPDATE, and SQLite fails that
  upgrade at once ("database is locked") when another process holds the lock,
  without consulting the busy timeout. The schedule claim writes first, so it
  already waits like any writer. Every claim stamps `claimedAt` once it holds
  its connection or lock.
- Support line: Node `>=22` (`>=22.12` on the NestJS 12 end — see the Node
  floor bullet below), NestJS `11.x`/`12.x`, Drizzle `0.44`/`0.45`,
  `@nestjs-cls/transactional` `3.x`/`4.x` (4.x with `nestjs-cls` 7),
  `better-sqlite3` `11.x`/`12.x`/`13.x`, MySQL `8.0.1+` (for `SKIP LOCKED`;
  with binary logging on, `binlog_format` ROW or MIXED).
  **Peer majors are widened, never swapped**: the devDependency stays on the
  newest major that still installs on the OLDEST supported Node, and a dedicated
  CI leg exercises the other end so both ends of the range are tested rather
  than assumed. A dependabot PR that bumps such a
  devDependency past that line is declined — merging it would silently drop a
  supported Node. `better-sqlite3` is the worked example: 13 requires Node
  `>=22`, which kept the devDependency on 12.x until after the Node 20 sunset
  (#29). It is on 13 now, and the `better-sqlite3-floor` CI leg tests 11. The
  `nestjs-cls-previous-major` leg does the same for `nestjs-cls` 6 with
  `@nestjs-cls/transactional` 3.
- **NestJS 12 (peer `^11.0.0 || ^12.0.0`) follows the same recipe.** The
  devDependencies and the lockfile are on 12.x — that is what `npm ci` and the
  default suite test — and the `nestjs-compat` CI matrix keeps NestJS 11 a
  tested claim: each entry installs one 11.x on top of the lockfile with `npm install --no-save --workspaces
  --include-workspace-root` and re-runs the suite AND the samples. The
  `11 floor` entry pins `11.0.0` exactly, with the reason next to the pin
  (this package imports `@nestjs/*` roots only and uses nothing 11.x-added);
  the `11 latest` entry floats on `^11.0.0`. A floor is an install-graph fact, not a
  source fact — sibling `@nestjs/*` packages carry their own peer lines
  (`@nestjs/platform-fastify` 11.0.0 and 11.0.1 shipped peering `^10`; every
  `@nestjs/swagger@11.x` peers `common ^11.0.1`), so a repo that declares one
  pins it separately and its framework floor is the oldest graph npm can
  actually produce. Such floors are not peer-range corrections (no consumer
  can reach the versions below them), and the published range changes only
  if the suite actually fails at a floor. Three details of the leg are
  load-bearing, each learned by watching a naive version pass for the wrong
  reason:
  - `--workspaces --include-workspace-root`, not `--workspace-root`. With the
    latter npm satisfies each workspace's own `^12` range by nesting a 12
    copy under `packages/jobs/node_modules` and
    `sample/00-showcase/node_modules`, so the suite and the sample run against
    12 while the root reports the leg's version.
  - `scripts/check-nestjs-resolution.mjs <spec>` runs before the leg tests
    anything and is the gate: it requires the *exact* pinned version from
    inside every workspace (a downgrade that silently no-ops leaves the
    lockfile's version in place), fails on
    nested copies, and checks every peer range in the NestJS ecosystem —
    every installed package at any depth that is `@nestjs/*` or peers on
    one, this package's own published ranges included — against the tree the
    suite will run on. The same script runs with no argument in
    `release:check`, against the lockfile. It is the gate because npm gives
    you nothing better: a peer conflict npm can override is `npm warn
    ERESOLVE overriding peer dependency` plus exit 0, which neither `npm ls`
    nor `--strict-peer-deps` reports afterwards — and grepping the install
    log for that warning is not a gate either, because npm also prints it for
    transitional states that end coherent (replacing `@nestjs/*` under the
    `nestjs-cls` line, whose peers admit both majors, prints a batch for a tree the check then proves clean). Nothing here may
    `require('@nestjs/<pkg>/package.json')` to read a version: the 12 exports
    map routes `./*` to `./*.js` and that call throws.
  - The `nestjs-cls` family carries its own `@nestjs/core` peer range and
    admits 12 only from `nestjs-cls` 6.3.0 / `@nestjs-cls/transactional`
    3.3.0 / `@nestjs-cls/transactional-adapter-drizzle-orm` 1.5.0 (all
    released 2026-09-04); earlier minors declare `>= 10 < 12` and npm
    ERESOLVEs. The devDependencies are on the `nestjs-cls` 7 set, whose
    peers admit NestJS 11 too, so the overlay does not name them and the check
    verifies their peers on both legs. A consumer on 12 needs them too
    (the README compatibility table says so). Never hide such a conflict with
    `--legacy-peer-deps` — a leg that needs it is reporting an unsupported
    combination, not a flaky install.
  - **NestJS 12 is ESM-only.** `@nestjs/common` and `@nestjs/core` publish
    `"type": "module"` with an exports map of `.`, `./internal`, `./*.js` and
    `./*` → `./*.js`. A deep import of a *file* (`@nestjs/core/injector/
    constants`) still resolves; a deep import of a *directory index*
    (`@nestjs/common/interfaces`) does not, because ESM never resolves a
    directory through `./*`. This package has no deep `@nestjs/*` imports and
    must keep it that way: import from the package roots only. If an internal
    is ever genuinely needed, land it together with the test the kafka and
    trpc repos carry — one that scans the source for every
    `@nestjs/<pkg>/<subpath>` import and asserts the subpath resolves to a
    real file inside `node_modules/@nestjs/<pkg>`, never a directory — in the
    same PR, not after.
- **The Node floor is per NestJS end.** NestJS 12 is ESM-only, and this
  CommonJS package (and the `ts-node` sample) loads it through Node's
  `require(esm)`, which is behind a flag before Node 22.12.0 (and 20.19.0,
  below this package's floor). So the 12 end of the range needs Node
  `>=22.12` while `engines` stays `>=22`: it describes the whole peer range,
  and the 11 end runs on any Node 22. Node 22.0–22.11 satisfies `engines` and
  still cannot load NestJS 12, which is why every place that states the floor
  — the support line above, the three compatibility tables (root README,
  package README, quick-start), the changelog — carries the `>=22.12`
  qualifier for 12 instead of leaving `>=22` to imply it. Raising `engines` to
  `>=22.12` would be a floor change for NestJS 11 users and is a separate
  decision, not part of widening the peer range. NestJS 12's own `engines`
  says `>= 20` and does not enforce any of this; the qualifier is ours.
- **The default install is on NestJS 12 since 2026-12-24.** The devDependencies
  and the lockfile moved from 11 to 12 together, with the grouped Dependabot
  update for the peer set. The published range did not change: NestJS 11 stays in
  it for as long as NestJS patches 11, and the `nestjs-compat` matrix tests
  `11 floor` and `11 latest` (`^11.0.0`) on every run. On that date 11 had 54% of
  `@nestjs/core`'s weekly downloads and 12 had 30%
  (`https://api.npmjs.org/versions/@nestjs%2Fcore/last-week`), so a red 11 leg
  blocks a release like any other job. The next major follows the same order:
  widen the published range, test the new end in a leg of its own, and move the
  default install later, as a separate decision.
- **Dual CommonJS/ESM publishing is a dated non-goal; revisit in 2027.**
  Every community NestJS library that supports 12 today (nestjs-cls,
  nestjs-pino, the OpenTelemetry and throttler packages) publishes CommonJS
  and loads 12 through `require(esm)` exactly as this package does, and no
  consumer has asked for ESM output. An ESM or dual build is a breaking
  change with a real cost and no demonstrated benefit, so do not start one
  "while at it". Revisit when a consumer cannot load the package, or when
  those community libraries move.
- **Lifecycle hook order changed in 12**: hooks now run by component
  hierarchy level rather than registration order. Nothing in this package may
  assume a cross-provider order between `onModuleInit` /
  `onApplicationBootstrap` / the shutdown hooks, and no test may pin one. The
  only hook today is `JobsHandlerExplorer.onApplicationBootstrap`, which reads
  the container through `DiscoveryService` and depends on no other provider's
  hook having run — keep it that way when adding hooks.

### 2. Public API
- `JobsModule.forRoot({ drizzleInstanceToken, store })` / `forRootAsync(...)`.
- `JobsService.enqueue(...)` — called inside the user's `@Transactional`.
  Returns the store's native shape (sync `JobRow` on sqlite, `Promise` on
  pg/mysql). `runAt` XOR `delayMs`; both set → throw.
- `@JobHandler(name)` class decorator + the `JobHandler` interface
  (`handle(payload, ctx)`); handlers are discovered from the Nest container at
  bootstrap, duplicate names throw at startup.
- `JobsClaimer.tick()` + the `runWorkerLoop` helper; `RetryableError` /
  `PermanentError` drive the retry vocabulary.
- `JobSchedulesService` — injectable CRUD (`upsert` / `get` / `list` /
  `setEnabled` / `remove`) for DB-stored cron schedules; **no REST controller,
  no admin UI** (feed it from your own endpoints). Occurrences enqueue with the
  schedule's `jobName`, `payload`, and optional `maxAttempts` / `priority` /
  `uniqueKey` — a `uniqueKey` makes an occurrence a dedup no-op while the
  previous one is still active (the overlap guard, reusing the existing
  uniqueKey contract verbatim).
- `JobsModule.forRoot({ scheduleStore })` opts schedules in; **without it the
  claimer never touches schedules and 0.1 behavior is byte-identical**.
- Exported per-dialect `jobs` + `jobSchedules` table definitions; consumers add
  them to their schema and generate migrations with drizzle-kit.
- Subpaths: `.` (core), `./sqlite`, `./postgres`, `./mysql`, `./testing`.

### 3. Implementation rules
- The published `packages/jobs/package.json` keeps **exactly one runtime
  dependency: `croner`** (cron parsing / next-occurrence math — hand-rolling
  cron is forbidden). Everything else stays a `peerDependency`
  (`better-sqlite3`, `pg`, `mysql2` optional). Never add a second runtime
  dependency without the same constitution-amendment ceremony that added this
  one.
- **Handler rule:** handlers run in the claimer's poll loop, OUTSIDE any
  business transaction. Delivery is at-least-once — a handler must be
  idempotent or key its side effects on `ctx.jobId`. Document this on every
  public surface.
- Keep the retry mapping a single code path: `PermanentError` → failed now,
  `RetryableError` → retried honouring `delayMs`, anything else → retried with
  jittered exponential backoff until `maxAttempts`, then failed.

### 4. Non-negotiable style
- NestJS naming + DI conventions; discovery via `DiscoveryService`, tokens via
  `Symbol.for`.
- 100% test coverage (branches/functions/lines/statements) on the core package;
  cognitive complexity ≤ 15 per function, enforced by **Biome**
  (`complexity/noExcessiveCognitiveComplexity`, config in `biome.json`).
  Biome replaced ESLint + `@typescript-eslint/parser` + `eslint-plugin-sonarjs`
  because the parser is pinned to the TypeScript release cycle (it refuses TS 7
  outright) and this repo only ever used it for that one rule. Biome is a
  native binary with no TypeScript dependency, so the lint gate no longer
  gates the compiler. Two consequences worth knowing: Biome's cognitive
  complexity metric is its own implementation of the SonarSource definition and
  scores slightly higher (max here moved 6 → 7 at identical code), and its rule
  cannot be configured below `maxAllowedComplexity: 1`, so
  `complexity:report` lists functions scoring 2 or more rather than every
  function. NestJS parameter decorators need
  `javascript.parser.unsafeParameterDecoratorsEnabled: true` — without it Biome
  fails to parse every injected constructor.
  **This did not unblock TypeScript 7** (#8, closed) — and the reason is
  upstream, not `ts-node`. **TS 7.0 deliberately ships no compiler API**; per
  the [7.0 announcement][ts7], 7.1 is expected to introduce a new one, and
  until then Microsoft's sanctioned arrangement is running TS 7 *side by side*
  with TS 6 for tools that need programmatic access. So every such tool waits:
  `@typescript-eslint/parser` (peer `<6.1.0`) and `ts-node` alike. Do not treat
  this as a loader to route around — that dead end has already been walked:
  `@swc-node/register` reads tsconfig through the same API and fails
  identically, and `@swc/register` avoids TypeScript entirely but emits
  `typeof X === "undefined" ? Object : X` guards in decorator metadata, which
  are unreachable branches that take this package from 100% to **98.69%**
  branch coverage — it cannot be adopted without weakening the gate above.
  `tsc` 7 itself is fine here (typecheck clean, emit identical to TS 6 apart
  from `.d.ts` quote style and sourcemap bytes). If tsgo's speed is ever wanted
  before 7.1, use the side-by-side aliasing — `typescript` →
  `npm:@typescript/typescript6`, TS 7 under its own alias — which is verified
  to keep `ts-node` working with `design:paramtypes` intact. Deliberate setup,
  never a dependabot bump.

  [ts7]: https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/#running-side-by-side-with-typescript-6.0
- Tests cover all three dialects hermetically (sqlite in-memory, pglite
  in-process, mysql mock-db) plus gated real-MySQL and real-Postgres
  integration specs (`JOBS_MYSQL_URL`, `JOBS_POSTGRES_URL`), which carry the
  concurrency and connection-loss specs.
- **A gated spec that skips in CI is a failure, not a pass.** The gated specs
  skip when their variable is unset, so `npm test`, forks and laptops without
  Docker stay green. CI must never run them through `npm run
  test:integration`, which reports a run where every suite skipped as green:
  the `integration` job runs `npm run test:integration:strict`
  (`scripts/run-integration-strict.mjs`), which reads a TAP copy of the run and
  fails on zero tests or on any skipped or todo test or suite, naming them, and
  `test:full` does the same locally. Every job that provides a database sets
  both `JOBS_MYSQL_URL` and `JOBS_POSTGRES_URL` on the step that runs the
  strict runner; a new gated spec, or a new variable that gates one, goes into
  that job and that step in the same PR.

### 5. Security Review Requirements (MANDATORY)
- Every PR includes an explicit supply-chain + application-security pass.
- **Audit scope.** The `security:audit` release gate audits the *published*
  surface — `audit-production-surface.mjs` packs the tarball and audits its
  production closure. The production closure is the package plus `croner`;
  that is exactly what consumers install. Advisories confined to dev/peer/build tooling
  or the docs `website/` are tracked by Dependabot but do not block releases.
- **The docs audit reports, it does not gate.** `security:audit` hard-fails only
  on the *published* surface; `security:audit:docs` still runs and prints, but
  cannot fail the build. This makes the gate match the rule above — website
  advisories cannot reach consumers, so they must not block every PR in the
  repo. Precedent: `@nest-native/cache` and `@nest-native/trpc` were already
  package-only. Trigger: `image-size` (GHSA-w3rx-r6r6-pgpr,
  GHSA-5p2g-fcmc-qvqq) has NO patched version — 2.0.2 is both the latest
  release and vulnerable — and arrives through `@docusaurus/mdx-loader`, so the
  gate was unfixable by any dependency change. Fix docs advisories when a fix
  exists, and find them in the `security:audit:docs` output — Dependabot
  will not surface them. Its alerts showed none of the 29 advisories an
  `npm audit` of `website/` found on 2026-09-29, and its version updates (the
  `/website` entry in `.github/dependabot.yml`) bump direct dependencies,
  never the transitive ones those advisories sat in. `audit fix` cleared the
  fixable ones; the rest came from `uuid` < 11.1.1 under `sockjs` (the dev
  server only), which `website/package.json` overrides to `^11.1.1` —
  `sockjs` calls only `uuid.v4()`, which 11.x keeps in CommonJS. Drop the
  override once Docusaurus's own chain moves past it.

- **When the only fix is a major the parent does not admit, the build proves
  the override first.** In 2026-10 two website advisories had no fix on the
  line their parent asks for: `tinypool` (GHSA-5gmw-xhrv-c9v3,
  GHSA-85c8-ppgw-ccpr; fixed in 2.1.2, while `@docusaurus/core` 3.10 asks for
  `^1`) and `postcss-selector-parser` (GHSA-rj75-hqrm-r3gf; fixed in 7.1.6,
  while cssnano 6's plugins ask for `^6`). `website/package.json` overrides
  both across the major, proven on a Docusaurus site build (nest-native/trpc,
  2026-10-11): with `postcss-selector-parser` 7 the built CSS and every asset
  except webpack's runtime chunk are byte-identical, and with
  `future.faster.ssgWorkerThreads` switched on (it is off here, so Docusaurus
  never loads `tinypool`) the site builds through a `tinypool` 2 worker pool.
  Drop the overrides once Docusaurus moves to
  those majors.
  In 2026-12 `domutils` (fixed in 4.1.0) and `parse5` (fixed in 8.1.1) joined
  them the same way: cheerio, css-select, htmlparser2 and renderkid ask for
  `domutils` 2 or 3, and `parse5` 7. With both overridden, and
  `postcss-selector-parser` at 7.2.1, the built site is byte-identical file by
  file (nest-native/kafka, 2026-12-24).

- **Strictness scope.** The non-negotiables (100% coverage, complexity ≤ 15,
  the single-runtime-dep rule (`croner` only, §3), isolated major-version
  review) govern the *core*
  package (`packages/jobs`). Non-core code — `sample/*`, the `website/`, dev
  tooling — uses lighter rules: dependency updates there (including majors) may
  merge on green CI without the core's major-isolation ceremony.
- No secret leakage in code, tests, samples, logs, or docs.

### 6. Release version synchronization (MANDATORY)
- When bumping `packages/jobs/package.json` version, update every
  `sample/*/package.json` `@nest-native/jobs` pin to the exact version, run
  `npm install`, and `npm run release:check`. Publish via a `vX.Y.Z` tag →
  `release.yml` (npm trusted publishing, with provenance).
- After publishing, `release.yml` waits until the registry serves the new
  version, then runs `npm run release:check:published`. The published check
  and the packed one (`release:check:consumer`) run the same consumer smoke,
  from `scripts/consumer-smoke.mjs`, so the check that runs only after a
  release cannot drift from the one CI runs on every pull request. Change the
  smoke there, never in either check script.

## Local Full-Mode Verification (optional infra + mutation testing)

Everything in this section is **opt-in and local-only**. Plain `npm test` and
`test:cov` run without Docker and skip the gated specs (CI covers them in a
dedicated job with its own MySQL and Postgres services); forks work out of the
box.
**CI never runs mutation testing** — it is an on-demand, local-only gate.

### Gated I/O specs (real MySQL and Postgres)

- `npm run infra:up` — disposable containers from `compose.yaml`
  (MySQL on `127.0.0.1:33063`, Postgres on `127.0.0.1:54323`). Needs Docker.
- `npm run test:full` — the hermetic suite plus the gated MySQL and Postgres
  round-trip specs against those containers (`JOBS_MYSQL_URL` and
  `JOBS_POSTGRES_URL` are set inline to the compose URLs), through the strict
  runner, so it fails if any gated spec skipped.
- `npm run infra:down` — removes the containers and their volumes.
- Using your own databases instead: export `JOBS_MYSQL_URL` and/or
  `JOBS_POSTGRES_URL` and run `npm run test:integration` — each spec gates
  purely on its env var, and skips without it. With both set,
  `npm run test:integration:strict` is what CI runs: it fails on any skip.

**AI agents working on this repo**: when Docker is available, run
`npm run infra:up && npm run test:full` before opening a PR that touches
package source, and report the result (including the gated spec) in the PR
body. When Docker is not available, run `npm test` and state that the gated
spec was skipped. Never wire any of this into CI.

### Mutation testing (Stryker — occasional targeted audit, local only, never in CI)

Mutation testing here is an **occasional, targeted audit — not a per-PR gate**.
Run it deliberately when you've written or reworked non-trivial logic in a file
and want to know whether its tests actually pin the behavior. It has found real
gaps (a worker loop that never asserted drain-vs-idle timing; an error mapper
with no boundary test; unreachable/redundant branches worth deleting) — so it is
worth doing, occasionally and precisely.

**Run it scoped, never full-package.** The command runner re-runs the whole
suite per mutant, so a full run is slow to impractical — on this package the
suite is ~35s/run, enough that even a single-file run times out. Scope to the
one file you changed and use hand-verification (below):

- `npm run test:mutation` — **incremental** run (cache:
  `reports/stryker-incremental.json`; only re-tests what changed). This is the
  pre-PR ritual for changes to package source.
- `npm run test:mutation:full` — every mutant from scratch (`--force`).
- `STRYKER_MUTATE='packages/jobs/dialects/**,packages/jobs/tokens.ts'` —
  comma-separated globs to scope a run to the files a change touched.
- `STRYKER_WITH_INFRA=1` — each mutant also runs the gated MySQL and Postgres specs
  (`npm run test:mutant:full` per mutant, concurrency forced to 1 because the
  spec shares one database; run `npm run infra:up` first). Slow by design; use
  it when a change touches store-adjacent code.
- Report: `reports/mutation/mutation.html`. Thresholds are advisory
  (`break: null`) — the signal is *which mutants survive*, not the score.

**Verify a kill without re-running Stryker — the fast path.** Hand-apply the
exact surviving mutation to the source, run the plain suite (or just the one
spec), confirm your new test fails, then `git checkout --` to revert. This
decouples the slow "find survivors" step from a fast "prove the kill" step.

**If a run times out, kill the leftovers first.** A killed Stryker command can
leave detached test processes that starve the next run — `pgrep -f stryker`,
`kill -9`, confirm RAM recovered, then retry.

Treat each survivor by the doctrine: add a test that kills it; simplify
redundant code whose mutant is behaviorally equivalent (with a CHANGELOG note);
mark a genuine equivalent with `// Stryker disable next-line <Mutator>:
<reason>`; or, for timing/randomness, assert bounds/progression rather than
exact values. Keep CI fast and mutation-free — that is a deliberate contract.

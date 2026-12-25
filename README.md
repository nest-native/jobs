# @nest-native/jobs

<p align="center">Background jobs for NestJS without Redis — a Drizzle-backed job queue (SQLite, Postgres &amp; MySQL) with transactional enqueue, retries, delayed and unique jobs.</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@nest-native/jobs"><img src="https://img.shields.io/npm/v/@nest-native/jobs.svg" alt="NPM Version" /></a>
  <a href="https://www.npmjs.com/package/@nest-native/jobs"><img src="https://img.shields.io/npm/dm/@nest-native/jobs.svg" alt="NPM Downloads" /></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="Package License" /></a>
  <img src="https://img.shields.io/badge/coverage-100%25-brightgreen.svg" alt="Test Coverage" />
  <a href="https://nest-native.dev/jobs/"><img src="https://img.shields.io/badge/docs-%40nest--native%2Fjobs-0f766e.svg" alt="Documentation" /></a>
</p>

> [!NOTE]
> **v0.x — early but stable.** The producer, claimer, handler discovery, and the three Drizzle stores are implemented and tested at 100% coverage. SQLite, Postgres, and MySQL are supported.

## The problem it solves

Most NestJS apps grow a first background job long before they need a queueing *system*: send a welcome email after signup, generate a report, retry a flaky webhook. The official NestJS answer is `@nestjs/bullmq` — which means **operating Redis** for what is often a handful of jobs a minute. And because Redis is a second system, the classic dual-write bug appears on day one: the signup commits but the process crashes before `queue.add()` — the email is never sent. Or `queue.add()` succeeds and the transaction rolls back — a welcome email for a user that does not exist.

`@nest-native/jobs` stores jobs in the **same Drizzle database your app already has**:

- **Transactional enqueue** — `enqueue()` inserts the job row *inside your business transaction* (via [`@nestjs-cls/transactional`](https://www.npmjs.com/package/@nestjs-cls/transactional)). The job exists if and only if your writes committed.
- **Nest-native execution** — declare a class with `@JobHandler('email.welcome')`, register it as a provider, and the claimer dispatches to it with full DI. Handlers are discovered at bootstrap; duplicate names throw at startup.
- **Retries, delays, priorities, unique jobs** — jittered exponential backoff (or `RetryableError`'s explicit `delayMs`), `PermanentError` to fail fast, `runAt`/`delayMs` scheduling, `priority` ordering, and `uniqueKey` dedup among active jobs.
- **DB-stored cron schedules** — recurring enqueue driven by a `job_schedules` row: survives restarts, safe across instances (atomic claim), runtime-editable via `JobSchedulesService`. Missed occurrences are skipped (at most one catch-up).
- **One runtime dependency** — [`croner`](https://www.npmjs.com/package/croner) does the cron math; everything else (Nest, Drizzle, your driver) is a peer you already installed.

## Install

```bash
npm install @nest-native/jobs
# plus your driver (peer dependencies):
npm install drizzle-orm @nestjs-cls/transactional better-sqlite3   # or pg / mysql2
```

### Compatibility

| Peer | Supported range | Notes |
| --- | --- | --- |
| Node.js | `>=22` (`>=22.12` with NestJS 12 — see the note below the table) | `engines` is `>=22`; the 12 end of the NestJS range raises the floor, the 11 end does not |
| `@nestjs/common`, `@nestjs/core` | `^11.0.0 \|\| ^12.0.0` | 12 is ESM-only; tested by a dedicated CI leg |
| `@nestjs-cls/transactional` | `^3.0.0 \|\| ^4.0.0` | 4.x needs `nestjs-cls` `^7` (and the Drizzle adapter `^2`); on NestJS 12 with 3.x you need `>=3.3.0` (with `nestjs-cls >=6.3.0`) — earlier minors declare `@nestjs/core >= 10 < 12` |
| `drizzle-orm` | `^0.44.0 \|\| ^0.45.0` | |
| `better-sqlite3` | `^11.0.0 \|\| ^12.0.0 \|\| ^13.0.0` | optional; 13 requires Node `>=22` |
| `pg` | `^8.0.0` | optional; give the `Pool` an `error` listener, as node-postgres requires (the Postgres stores warn once without one) |
| `mysql2` | `^3.0.0` | optional; needs MySQL 8.0.1+ (for `SKIP LOCKED`), with `binlog_format` ROW or MIXED when binary logging is on |

The Node.js floor depends on which end of the NestJS range you are on. NestJS
11 runs on any Node.js `>=22`. NestJS 12 is ESM-only; a CommonJS app — the
usual NestJS build, and this package itself — loads it through Node's
`require(esm)`, which is behind a flag before Node.js 22.12.0, so NestJS 12
needs Node.js `>=22.12`. `engines` stays `>=22` because the 11 end does not
need more; Node 22.0–22.11 satisfies it and still cannot load NestJS 12. CI runs
NestJS 12 on a current 22.x. Both ends of the NestJS range are tested claims: the
default install is on 12.x, the `11 floor` CI leg pins `11.0.0` exactly (nothing
this package uses was added by a later 11.x), and the `11 latest` leg floats on
`^11`.

## Entry points

| Import | Contents |
| --- | --- |
| `@nest-native/jobs` | core engine — `JobsService` (enqueue), `JobsClaimer` + `runWorkerLoop`, `@JobHandler` + `JobsHandlerExplorer`, `RetryableError`/`PermanentError`, the `JobStore` seam, `JobsModule` |
| `@nest-native/jobs/sqlite` | better-sqlite3 (synchronous) store + the `jobs` table definition |
| `@nest-native/jobs/postgres` | node-postgres (async) store + table definition |
| `@nest-native/jobs/mysql` | mysql2 (async) store + table definition |
| `@nest-native/jobs/testing` | `drainJobs` + `RecordingJobHandler` for hermetic tests |

## How it fits together

1. Add the dialect's `jobs` table definition to your Drizzle schema and generate a migration with drizzle-kit.
2. Configure `@nestjs-cls/transactional` with the Drizzle adapter, then register `JobsModule.forRoot({ drizzleInstanceToken, store })`.
3. Inject `JobsService` into your `@Transactional()` services and `enqueue()` alongside your business writes — the job commits atomically with them.
4. Declare `@JobHandler('job.name')` classes as providers; the explorer builds the name → handler registry at bootstrap.
5. Run `JobsClaimer` in a worker (`runWorkerLoop`) — it claims due jobs in batches (priority first, oldest due first, reclaiming stuck ones) and dispatches to your handlers. Delivery is at-least-once — make handlers idempotent or key side effects on `ctx.jobId`.

See the [00-showcase sample](sample/00-showcase) for a runnable end-to-end example on SQLite, and the [documentation](https://nest-native.dev/jobs/) for the full guide.

## Cron schedules (0.2+)

Recurring work driven by rows in your database — survives restarts, safe
across instances (atomic claim), runtime-editable. Opt in by adding the
`jobSchedules` table to your Drizzle schema and passing a schedule store:

```ts
JobsModule.forRoot({
  drizzleInstanceToken: DRIZZLE,
  store: new SqliteJobStore(),
  scheduleStore: new SqliteScheduleStore(), // opt-in: omit and nothing changes
});
```

```ts
schedules.upsert({
  name: 'nightly-report',      // unique identity (upsert key)
  jobName: 'report.build',     // the @JobHandler each occurrence runs
  cron: '0 3 * * *',           // croner syntax; timezone: IANA name, default UTC
  uniqueKey: 'nightly-report', // optional: no overlap pile-up while one runs
});
```

Firing is an atomic compare-and-swap plus the occurrence insert in one store
transaction — exactly one instance wins each occurrence. Missed occurrences
are skipped (at most one catch-up). An occurrence exhausting its retries
never touches the schedule. Full details: the Cron Schedules docs page.

## Honest comparison

| | BullMQ (`@nestjs/bullmq`) | pg-boss | `@nest-native/jobs` |
| --- | --- | --- | --- |
| Backing store | Redis (required) | Postgres only | the Drizzle DB you already run — SQLite, Postgres, or MySQL |
| NestJS integration | official wrapper module | none (framework-agnostic) | native — module, DI, `@JobHandler` decorators |
| Enqueue in your DB transaction | no (Redis is a second system) | yes (raw SQL in your tx) | yes — first-class, via `@nestjs-cls/transactional` |
| Delivery | Redis push (blocking ops) | polling + LISTEN/NOTIFY | polling claimer |
| Throughput | very high | high | right-sized — polling batches, fine for most apps' background work |
| Repeatable / cron jobs | yes | yes | yes — DB-stored schedules (`JobSchedulesService`) |
| Dashboards, rate limiting | yes | partial | no |
| Runtime dependencies | Redis server + client | `pg` | one — `croner` (the rest are peers you already have) |

If you need tens of thousands of jobs per second, sandboxed processors, or a dashboard, use BullMQ — it is excellent at that. If you run Postgres without Nest, pg-boss is battle-tested. This library is for the large middle: NestJS + Drizzle apps that want reliable background jobs **without operating another system**.

## Quality Gates

Every PR runs the full gate — build, typecheck, coverage with `c8` enforced at
100% for statements, branches, functions, and lines, cognitive complexity
enforcement (Biome, threshold `15`), tarball validation, sample version sync,
and a supply-chain audit — plus peer-major legs: one installs `better-sqlite3`
11 on top of the default install and re-runs the suite, one does the same for
`nestjs-cls` 6 with `@nestjs-cls/transactional` 3, and the `nestjs-compat` matrix
installs NestJS 11 (`11.0.0` pinned exactly, and the newest `^11`) in every
workspace, proves every workspace resolves exactly that and
every peer range in the NestJS ecosystem is satisfied, and re-runs the suite
and the samples — so both ends of every published peer range are tested
rather than assumed:

```bash
npm run ci
```

Two **optional, local-only** layers sit on top (neither is required to
contribute, and forks work without Docker):

- **Full mode** — `npm run infra:up && npm run test:full` runs the gated
  MySQL and Postgres round-trip specs against disposable Docker containers
  (`compose.yaml`), and fails if any of them skipped; `npm run infra:down`
  cleans up.
- **Mutation testing** — `npm run test:mutation` (incremental Stryker run;
  `test:mutation:full` re-tests everything). Scope with `STRYKER_MUTATE`,
  include the gated MySQL and Postgres specs with `STRYKER_WITH_INFRA=1`. Never runs in CI.

Details — including the pre-PR ritual and agent instructions — in
[GUIDELINES_NEST_JOBS.md](GUIDELINES_NEST_JOBS.md#local-full-mode-verification-optional-infra--mutation-testing).

## Non-goals (v0.2)

- **Dashboards / UI**, **rate limiting**, **concurrency groups**.
- **LISTEN/NOTIFY push** — the claimer polls; `pollIntervalMs` is your latency knob.
- **Redis-class throughput** — this is a polling claimer over your relational DB, by design.

Part of the [nest-native](https://github.com/nest-native) family. Not affiliated with the NestJS core team. MIT licensed.

---
name: feedback-patterns
description: Coding patterns validated or corrected during this project
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e186d972-5622-4a16-8be4-e97890cba234
---

## Use module-level pure functions for SQL clause builders
Don't put SQL helpers as class methods — move them to module-level pure functions returning `IPrisma.Sql`. ESLint `class-methods-use-this` rule forbids class methods that don't use `this`.

**Why:** Keeps use case/repository classes lean; pure functions are easier to test and compose.
**How to apply:** Any SQL fragment builder that doesn't need instance state goes at module level.

## Prefer Prisma ORM (`findUnique`, `findMany`) over raw queries when there's no complex SQL
Use `$queryRaw` only when the query needs Haversine, custom HAVING, or other SQL not expressible via the ORM. Simple lookups by id or filter belong in the ORM.

**Why:** ORM queries are type-safe, no manual column aliasing, relations come back nested automatically.
**How to apply:** Default to ORM; reach for raw SQL only when blocked.

## Prisma select typing: `satisfies` + `GetPayload` (for findUnique AND findMany-with-relations)
**CORRECTED** (an earlier note claimed `findMany` with relation selects breaks inference and needs a cast/raw SQL — that was a symptom of `as const`/module-level selects, NOT a real limitation). The robust pattern works for both single-record and `findMany` with nested relation selects: `export const SEL = {...} satisfies IPrisma.XSelect` + `type Row = IPrisma.XGetPayload<{ select: typeof SEL }>`, pass `select: SEL` to the query, DBO ctor takes `Row`. Verified by converting `OrderListing.findMany` (nested location/products/chain relation selects) — no cast, clean build. The old `as const` select produced a TS "error type" which forced the `order as OrderListingRow` cast; switching to `satisfies` removed both the manual row type and the cast. Full recipe + the `satisfies`-vs-`as const`-vs-annotation reasoning + the raw-SQL/domain-`Db` exceptions are in the "Derive DBO row types" section below.

## Business invariant vs presentation decision → which use-case layer
Test: *would violating this rule create bad data / wrong state even on the dashboard?*
- **Yes → core business invariant → global use case** (e.g. `markVoucherSeen` state transition).
- **No → presentation decision → app (or other interface) use case** (e.g. stripping voucher codes when `hasSeenVoucher` is false — a dashboard admin would legitimately still see them).

**Why:** Corrected mid-project — I first mislabeled voucher-stripping as a global invariant. It's interface-specific.

## DBO maps faithfully; rules live in the use case
DBOs only translate Prisma rows → domain shapes. Visibility/business rules (e.g. blanking fields based on a flag) belong in the use case, never the DBO.

## Dedicated repository methods over a generic `update`
Prefer named methods (`markVoucherSeen`, `BatchRepository.reassign`) over a generic `update(id, Partial<...>)`. Switch to a narrow/typed generic update only once 3–4 near-identical single-field updates accumulate.
**Why:** Keeps the "what is a valid update" contract in the repository, not scattered across callers.

## Co-locate lock-ordered transactional transitions; define the lock contract once
When several operations mutate the same contended rows inside transactions (e.g. voucher reserve/confirm/reverse), they must share one locking discipline: acquire the same lock (a `FOR UPDATE` on the parent/serialization row), in the same ordering (e.g. sort by id), at the same isolation level. Keep them as sibling functions sharing the lock helper so the contract is written once — a second transition that re-derives its own locking can deadlock against the first or skip the serialization point. Documented in-code at the top of VoucherRepository.ts; see [[project-product-order-layer]].

**Why:** Concurrency bugs (deadlock, double-spend) come from inconsistent lock acquisition across code paths, not from any single path.

## `canceled` uses a single L everywhere
Enums, domain types, and Prisma schema all use `canceled` (not `cancelled`) — `TPaymentStatus`, `TVoucherStatus`, `PaymentStatus`, `VoucherStatus`. If a double-L `cancelled` appears, fix it to single L.

## `Array.at(0)` is not available — use destructuring or early return
The tslib target doesn't include ES2022. Use `if (rows.length === 0) return null; return rows[0]` or `const [row] = rows`.

## Durable audit status: only where a row exists, and where failures are otherwise invisible
When adding a `status`/`error` column to track a multi-step saga, scope it to the phase where (a) the row already exists and its tx has committed, and (b) the caller can't otherwise see the failure. Validated on `VeloxOrder.status`:
- **Create phase (rejected):** pre-row failures (external chair reserve; a db-create tx that rolls back) have no row to write to; and create is **synchronous**, so the caller already gets the exception. Status there is un-persistable and/or redundant with `Order.paymentStatus` — use logs keyed on the earliest stable id (`customReserveId`) instead.
- **Paid phase (kept):** it's an **async webhook** (nobody watches the HTTP response) and the row always exists — durable state is the only way to know it failed and why. This is where the column earns its keep.

Corollary: keep audit columns write-only (on the repository `Update` interface, not the read entity) until a read model actually needs them. Bucket "external side-effect committed but we failed to finalize" under one status regardless of the specific cause (e.g. a barcode-match error and a tx error both → `failedOnDbOrderConfirm`), since the dangerous state is the same. Record via a **best-effort** helper that swallows its own error so it never masks the original failure.
**Why:** a parallel status machine that duplicates `paymentStatus` drifts; statuses you can't persist are noise.

## Type external-API errors with the client's guard, centralized
Don't `catch (error: any)` and reach into `error.response.data.X`. Define the error body as an external interface, then one private helper (`_extractErrorMessage(error: unknown)`) that narrows with the HTTP client's type guard (`isAxiosError<T>`) and returns the message, else undefined. Unguarded member access on an `any` error throws a TypeError on non-HTTP failures (network/timeout: no `.response`), masking the real error.
**Why:** removes `any`, fixes the masking-crash, and the helper output is exactly what you'd store in an `error` audit column — the two compose.

## Extract pure transforms to a sibling module when a class hits `max-lines` (300)
ESLint `max-lines` caps files at 300. When orchestration plumbing (try/catch, status writes) grows a use case past it, extract the pure mapping/`format*` methods to a sibling module of free functions (e.g. `veloxOrderConfirmationMapper.ts`), passing injected adapters like `dateUtil` as params so the mapper stays pure. Leaves the class as orchestration-only. Same free-function ethos as the tx-bound repo primitives and SQL builders.

## Layer by nature, not ownership: integration vs adapter vs case
Deciding where an external-facing helper lives: (1) **network/external-service call** → `infra/integration/` (HTTP client, contract in `domain/integration/`) — even if your own company owns and wrote the API; ownership is irrelevant. (2) **deterministic in-process library wrapper** (date-fns, uuid, jwt) → `infra/adapter/`, so use cases don't import the lib directly. (3) **composing a message/payload from domain data** (what a notification says, which screen its button opens) → **case layer**, it's business/presentation logic.
**Why:** Corrected mid-project — a "StationsNotificationUtil" that built notification copy was placed in `infra/adapter/`. The HTTP send already lived correctly in `StationsIntegration`; the copy-building was case-layer logic misfiled as an adapter. Moved to a global `OrderNotificationUseCase`.
**How to apply:** Adapter = deterministic util wrapper, no business meaning. Anything that decides business content or hits the network is not an adapter.

## Post-commit side effects: after the tx, best-effort, gated on "did I actually transition"
For a side effect that must happen after a state change commits (push notification on paid):
- **After commit, never inside the tx** — an external call inside a DB tx holds row locks across the network, and a side-effect failure must not roll back a legitimately-committed state change.
- **Best-effort** — swallow/log its error; don't rethrow. For a webhook handler, letting it throw fails the webhook and triggers pointless provider retries of an already-done resolution.
- **Fire-once guard** — webhooks redeliver. Have the terminal write report whether THIS call made the transition (`updateMany` → `count === 1`), and run the side effect only when true. The guarded `updateMany` (where `paymentStatus: 'waiting'`) already gives idempotency for the DB write; the boolean extends once-only semantics to the external side effect. Covers redelivery AND races (e.g. two deliveries both passing an earlier `isConfirmed` check). Return the boolean from `confirm`/`confirmPaid`; `release` can ignore it.
**Why:** forward-reconcile saga rule (see [[project-product-order-layer]]) applied to outbound notifications, not just internal state.

## Soft-delete convention: delete flips `active`, filter leaks only to the edge use case
Project-wide: a `delete` route does NOT hard-delete — it flips the entity's `active` boolean `true → false` (unless explicitly stated otherwise). Entities carry `active` (Voucher uses `status: canceled` instead). Validated adding `Order.active`:
- The `active?: boolean` filter goes on the global + repository `findMany` inputs, left `undefined` by default so the repository applies no filter (admins can see soft-deleted rows). Only the **app** edge use case hardcodes `active: true` — the user never sees soft-deleted rows. Keeps the "hide deleted" policy at the interface that needs it, not baked into the shared query.
- Don't add `active` to app-returned DTOs (`IOrderListing`/`IOrderDetails`) — it's a filter/admin concern, not app-facing.
- Prisma treats `where: { active: undefined }` as "no filter," which is exactly what makes one query serve both the filtered (app) and unfiltered (admin) caller.
**Why:** a soft-delete that filters at the repository for everyone would hide rows from admins too; pushing the `active: true` to the app use case keeps admin visibility while protecting the app.

## Guarded soft-delete `delete()`: 404 via findOne, 400 via the flip's count
Soft-delete in a global use case = two steps, not a read-then-check-then-write:
1. `throwErrorIfXNotFound(await this.findOne(id))` → 404 if absent.
2. `const wasActive = await repo.softDelete(id); if (!wasActive) throw BadRequest('já deletad[o/a]')` — `softDelete` is a guarded `updateMany({ where: { id, active: true }, data: { active: false } })` returning `count === 1`.

Why the guarded flip instead of an explicit `if (!entity.active)`: the app DTOs that `findOne` returns deliberately omit `active`, so there's nothing to check on the read; and the flip's affected-row count is atomic (no TOCTOU between checking active and flipping it). Same count-flip token as confirm/notify-once ([[project-product-order-layer]]). The prior `findOne` is still needed — it's the ONLY thing distinguishing 404 (absent) from 400 (present but already inactive), which the guarded update alone can't.
**Gotcha:** the repository `findOne` used for step 1 must NOT filter `active` (an `active: true` filter makes an already-deleted row look absent → wrong 404). Caught/fixed on `BatchRepository.findOne`.

**Status-column variant (Voucher):** an entity with no `active` (Voucher uses `status`) soft-deletes by guarding on the valid source state instead: `updateMany({ where: { id, status: 'available' }, data: { status: 'canceled' } })` → `count === 1`. Guarding on `available` (not just "flip to canceled") means the delete can't touch `reserved`/`purchased` rows mid/post purchase-saga — the guard enforces a legal state transition AND gives the already-done/illegal-state 400 in one atomic write. Same findOne-404 + guarded-flip-400 shape, different column; message names the precondition ("Somente vouchers disponíveis podem ser cancelados").

## Composite `findOne` (nullable + `throwErrorIfXNotFound`) over throw-inside-findOne
Standardize global `findOne` to return `T | null` and pair it with a public `throwErrorIfXNotFound(x: T | null): T` composite (the OrderUseCase style), rather than throwing inside `findOne`. Lets callers choose: most want the throw (wrap it), but flows like soft-delete want the nullable + a different error, and reusing one throwing `findOne` for both is impossible. When converting a throwing `findOne`, update every caller to wrap with the composite (the throw moved out).

## Discriminated-union DTO: createZodDto can't wrap it — use an inline ZodValidationPipe
`createZodDto(schema)` builds a class by extending the schema's inferred type; a `z.discriminatedUnion` infers a *union*, which isn't a valid class base (TS2509 "not an object type"). So for a conditional-shape body (e.g. Location create: velox arm requires `placeId`, null arm forbids it), DON'T make a DTO class. Export the bare schema and validate it per-route: `@Body(new ZodValidationPipe(schema)) body: TDomainUnion`. nestjs-zod's `ZodValidationPipe` ctor accepts `schema | ZodDto`; the global APP_PIPE no-ops on non-ZodDto params so there's no double-validation. Type the param as the domain discriminated union (literal discriminants, e.g. `integration: null` vs `'velox'`) so the use case's `if (input.integration === 'velox')` narrows cleanly to the arm with `placeId`.
**Why:** keeps the discriminated-union's validation + type narrowing when createZodDto structurally can't represent it.

## Integration-specific create: branch in the consumer, keep base integration-agnostic
When a create needs extra work for one integration (velox location must assert placeId + atomically insert a VeloxLocation row): the base global UC (`LocationUseCase.create`) stays integration-agnostic; the velox-specific validate + atomic create lives in a velox-namespaced UC (`VeloxLocationUseCase.create`, injects VeloxIntegration + the atomic repo); the admin UC owns the `if (integration === 'velox')` branch and delegates. Same one-way rule as the velox-order flow — base never imports velox. The external assert (placeExists) runs BEFORE any DB write; the DB side is one tx composing the base tx-bound `createLocation` + `createVeloxLocation`.

## Validate a foreign key through its owning aggregate's use case
On create, validate an FK's existence by calling the referenced aggregate's use case composite, not its repository: chainId via `ChainUseCase.throwErrorIfChainNotFound(await findOne(id))`, productId via `ProductUseCase.throwErrorIfProductNotFound(...)`. Keeps the aggregate boundary ([[project-architecture]]) and reuses the 404 message. The creating UC injects the other aggregate's UC (one-way; no cycle).

## Update DTO via `CreateSchema.partial()` safely drops create defaults
Deriving an update schema as `CreateSchema.partial()` is correct even when create fields carry `.default(x)`: `.partial()` wraps each field's optional OUTSIDE the default (`Optional<Default<T>>`), and ZodOptional short-circuits on `undefined` without descending into the default. So an omitted field stays `undefined` on update (NOT reset to its create default) — e.g. omitting `active` won't silently flip it to false.

## Controller-layer complexity cap (1) hits zod refines — biconditional or a dto/ override
`eslint.config.mjs` caps cyclomatic+cognitive `complexity` at **1** for `src/infra/controller/**` (deliberately, to keep conditionals out of handlers). zod `.refine` predicates live in `dto/` and count against this. Two ways out: (a) collapse multiple conditions into a single complexity-1 expression — e.g. couple two fields as a **biconditional** `(a === 'x') === (b !== undefined)` (no `&&`/`||`, so complexity 1) which validated the Location update's placeId↔velox coupling; (b) a scoped eslint override for `src/infra/controller/**/dto/**/*.ts` raising complexity to 4 (added — must sit AFTER the controller block so flat-config order lets it win). Both are in play; prefer (a) when it reads cleanly.

## Partial update re-runs create's validations, conditionally
A dashboard `update` is `create`'s checks applied only to the fields actually present: assert the entity exists (404) first, then `if (input.fk !== undefined) validateFk(...)`, `if (input.date !== undefined) parseAndValidate(...)`, etc., reusing the same validators/parsers as create (e.g. Batch update reuses `parseFutureExpireDate` + `ProductUseCase` existence check). Leave absent fields `undefined` so Prisma's update skips them (works because `exactOptionalPropertyTypes` is OFF).

## Nullable Prisma field WHERE filter
Generated `StringFilter` doesn't include `null` in `equals`. For nullable fields, use `field: value ?? undefined` (treats null as "no filter"). True IS NULL filtering would require a raw query.

## Multipart upload route + two type gotchas (pnpm @types, library Buffer generic)
File-upload routes bypass the zod body pipe: `@UseInterceptors(FileInterceptor('file'))` + `@UploadedFile(ParseFilePipe) file: Express.Multer.File` (field name `file`) + `@Query(...)` for scalars; `file.buffer` is the in-memory bytes (default memory storage, no MulterModule needed). Parse concerns go in an adapter (`ExcelUtil` wrapping `exceljs`), never the use case. Two type frictions seen building the Voucher excel upload:
- **@types/multer `declare global` not auto-included under pnpm** → `Express.Multer.File` = "Namespace 'global.Express' has no exported member 'Multer'". Root cause (via `tsc --listFiles`): TS auto-`@types` enumeration skips pnpm's symlinked `@types` dirs — only `@types/node` auto-loads; multer/jest don't (express only appears because source imports it). NOT a visibility issue (multer is a direct dep already symlinked at top-level), so **no pnpm hoist flag fixes it**. Fix: a one-liner `src/global.d.ts` with `/// <reference types="multer" />` — works via the `include` glob, NOT a typeRoot (verified: the `./src/@types` typeRoot entry was dead config, removed). Alternative `compilerOptions.types` works but disables auto-inclusion (must then list `jest` too since ts-jest shares the tsconfig) — sharper footgun. No eslint triple-slash rule configured. Full writeup in `~/til`.
- **A library typing `Buffer` stricter than @types/node** (exceljs `xlsx.load`) → "Buffer<ArrayBufferLike> not assignable to Buffer" (toStringTag Uint8Array vs ArrayBuffer). The value is a real Node Buffer at runtime; bridge with `x as unknown as Parameters<typeof fn>[0]` (casts to the method's own declared param type — anchored, no `any`).

## Where validation lives: Zod DTO vs use case
**One-line test:** the DTO decides "is this a **well-formed request**?" (structural/syntactic); the use case decides "is this a **legal operation right now**?" (semantic/relational). The deciding question for any property: **can you decide it from the incoming payload alone + compile-time constants, with NO I/O?** Yes → DTO; needs runtime state (DB, clock, another service, caller identity) → use case.
- **DTO examples:** positive-int `page`/`limit`; enum membership; transport-sentinel decode (`'null'`→`null`); regex/format ("well-formed UUID"); **cross-field SHAPE rules** via `.refine` (velox ⇒ placeId required — multi-field but still pure-payload). It's NOT "one field = DTO, many fields = UC" — it's "needs state or not."
- **Use case examples:** FK existence (chainId/batchId — via the owning aggregate's UC, [[project-architecture]]); current-row-state guards (voucher must be `available` to cancel); clock-dependent business rules (`expireAt` in the future).
- **Why FK checks never go in the DTO even though zod has async refine:** a pipe should stay sync+pure; an I/O check there reaches into persistence from the boundary AND bypasses the aggregate-boundary rule. Impossible-in-practice by policy, not by capability.
- **Gray zones:** clock-dependent (DTO can confirm a date *parses*; "is it future" needs `now` → UC; keep the whole date check together in the UC for cohesion); defaults (documented shape defaults like `active:false` → DTO `.default()`; behavioral defaults like the pagination window → either, be consistent per-kind); format-vs-identity ("well-formed" → DTO, "belongs to a real record" → UC).
- **Caveat — non-HTTP callers:** the DTO is the HTTP gate, but a global UC is also called by other UCs / crons / tests that never run the DTO. So the UC can't assume the DTO's shape guarantees held; a cheap structural guard sometimes re-appears deeper (e.g. `Math.max(0, …)` offset clamp in the repo even though the DTO rejects `page<1`). Not redundant: DTO = reject bad requests with a clean 422; deeper guard = don't crash a non-HTTP caller. **Procedure:** (1) decidable from payload alone? → DTO; (2) needs state/clock/aggregate? → UC; (3) non-HTTP caller also needs protecting? → cheap guard deeper too. Full writeup in `~/til`.

## Decode a transport sentinel at the DTO boundary, not inward
HTTP query strings can't carry a real `null`, so a "filter for NO integration" is sent as the sentinel string `'null'`. Decode that sentinel at the **Zod DTO** (the boundary that already coerces query strings), NOT in the use case or repo. A specific instance of the "where validation lives" rule above. Pattern: `integration: z.enum(INTEGRATION_FILTER).optional().transform(v => v === 'null' ? null : v)` → output `TIntegrations | undefined`; the enum also validates (typo → clean 422). Three states stay distinct end-to-end: absent=`undefined`→no filter, `null`→`IS NULL`, value→`= ?`. **Keep the sentinel out of the domain:** `TIntegrations` entity exports only the pure `INTEGRATIONS` const-object (`{ velox }`) + `type TIntegrations = (typeof INTEGRATIONS)[keyof typeof INTEGRATIONS] | null` (named export, TPaymentStatus-style — NOT default; all consumers use `import { TIntegrations }`). The sentinel-augmented enum is composed at the boundary: `const INTEGRATION_FILTER = { ...INTEGRATIONS, null: 'null' } as const` in the DTO — the spread auto-updates when a new integration is added to `INTEGRATIONS`, but the `'null'` string + the zod-facing const live at the edge, not in the domain (a `*_ZOD_SCHEMA` const in a domain file is an infra-leak smell). Payoff: all inner findMany interfaces type `integration?: TIntegrations` (no `string | null` leaking), repo `build*Where` keeps its clean tri-state contract receiving a REAL null. nestjs-zod field-level `.transform()` runs through the global `ZodValidationPipe` at runtime (same machinery as `z.coerce`).

## Bulk mutation: guarded updateMany + best-effort "skipped report"
A bulk admin action over an array of ids where some rows may be in a non-mutable state (Voucher bulk status change: `reserved`/`purchased` can't move). Policy chosen = **best-effort + report** (over all-or-nothing 422 or count-only): apply to every eligible id, return `{ updated: number; skipped: [{ id, reason: 'ineligible' | 'notFound' }] }` — one bad id never blocks the rest, and skips aren't silent. Shape: dedupe ids (`[...new Set]`) → **snapshot** `findManyByIds` (for categorizing the report) → **guarded** `updateMany({ where: { id: { in: ids }, status: { in: ALLOWED } }, data })` returning `{ count }` → `{ updated: count, skipped: buildReport(ids, snapshot) }`. The `status: { in: ALLOWED }` guard is the serialization point (same idiom as the single-row guarded soft-delete), so a row that races into a forbidden state is never clobbered and no row lock is needed; the write is authoritative, the snapshot-based report is best-effort. Allowed-status set is ONE const (`VOUCHER_UPDATABLE_STATUS`, derived off the `const`-object `VOUCHER_STATUS`) reused by the zod enum, the Prisma `in` guard, and the UC eligibility `Set`. Route is `PUT /<entity>` (no `:id`) with a body DTO — a bulk op, not a per-id edit.

## Derive DBO row types from the Prisma select (satisfies + GetPayload), never hand-write them
For a repo read backed by a Prisma `select`, don't hand-write the row type the DBO consumes — derive it so it can't drift from the select. House pattern (OrderDetailsDBO, VeloxOrderConfirmationDBO, now MovieListing/MovieDetails/LocationDetails/LocationIntegrationInfo/ProducDetails/ProductIntegrationOrderListing/OrderListing):
```ts
export const FIND_X_SELECT = { id: true, chain: { select: { logo: true } } } satisfies IPrisma.<Model>Select;
type XRow = IPrisma.<Model>GetPayload<{ select: typeof FIND_X_SELECT }>;
```
- **`satisfies` (NOT `as const`, NOT `: IPrisma.<Model>Select`)**: `satisfies` keeps the literal `true`s that GetPayload needs AND validates keys against the model (typo → compile error); `as const` validates nothing; a plain annotation widens `true→boolean` and breaks GetPayload. (`IPrisma` = the Prisma namespace re-exported from `@infra/repository/prisma/Prisma`; `import type { IPrisma }`.)
- The same select const is passed to the query (`select: FIND_X_SELECT`) AND feeds the row type → one source of truth. Export it from the DBO; the repo imports it. (DBO owns the select, since repo→DBO import direction; don't keep the select in the repo.)
- Bonus: lets you delete unsafe `as SomeRow` casts at the call site (did this for OrderListing — select moved into the DBO, `new OrderListingDBO(order)` with no cast).
- Enum/nullable columns: GetPayload yields the Prisma enum (`$Enums.X`) / `| null`; existing DBO `as TDomainEnum` casts still bridge fine.
- **Does NOT apply to `$queryRaw`** — raw SQL has no select object, so its row type stays hand-written (`LocationRawRow` Haversine, `ProductLockRow` FOR UPDATE, `ProductListingRow` raw listing). Keep a hand-written type only for a genuine **domain** contract that must not import Prisma.
- **Columns storing stringified JSON → make them Prisma `Json`.** If a model used a `String` column holding `JSON.stringify(obj)` with a manual `*Db` row interface + `JSON.parse` in the DBO (a pre-Prisma-`Json` workaround), switch the column to `Json`: GetPayload then types it as `JsonValue` (cast to the domain shape at the DBO, `x as unknown as T`), writes pass the object directly (`as unknown as IPrisma.InputJsonValue`, no stringify), and the `*Db` interface + `jsonParser` both go away. Did exactly this for `VeloxScreening` (theater/offers/screeningStatus `String`→`Json`, deleted `IVeloxScreeningDb`, row now `IPrisma.VeloxScreeningGetPayload<{ include: { workPresented: true } }>`).

## Structured logging: use the ErrorLogger adapter, not console.*
Log errors/warnings through the `ErrorLogger` adapter (`infra/adapter/logger/ErrorLogger`, impl of `domain/adapter/logger/IErrorLogger`), never `console.*`. **Why:** `console.log` AND `console.error` both write unstructured text via `util.inspect` — on AWS ECS/CloudWatch an object dumps as MULTIPLE lines (`[Object]`, nested), none queryable. The app uses **nestjs-pino** (`LoggerModule.forRoot` in AppModule; prod = raw JSON, dev = `pino-pretty` singleLine), which emits ONE structured JSON line (level/context/msg/meta) → tidy + queryable. `.error` is NOT tidier than `.log` — same messiness, different stream.
- **API:** `error(context, message, meta?)` + `warn(context, message, meta?)` → `pino.error/warn({ context, ...meta }, message)`. `context` = `'ClassName.method'`; `meta` = structured detail (ids, counts, the caught error). `error` for failures, `warn` for recoverable/partial problems.
- **Injection:** nestjs-pino's `LoggerModule` is `@Global`, so `PinoLogger` injects anywhere; `ErrorLogger` wraps it. Consumers import `ErrorLoggerModule` and inject the concrete `ErrorLogger` (like DateUtil/ExcelUtil adapters). `GlobalExceptionFilter` already logs request exceptions via `PinoLogger` directly.
- **In use:** `MovieRepository.upsertMany` (best-effort batch failures), `VeloxOrderUseCase._recordPaidFailure` (error), `VeloxCron._findManyEvents` (warn — failed placeIds).
- **Leave as console:** bootstrap logs in `main.ts` (DI/logger not up yet — the catch wraps `NestFactory.create`). Temporary dev debug is fine but strip before commit.

## Share a cross-repo SQL predicate as fragments with a documented alias contract
When the SAME SQL rule must hold in two repositories (so it can't drift), extract it into a shared module of `IPrisma.sql` fragments rather than duplicating or filtering in JS. Did this for the "a product is available to sell" rule (`infra/repository/product/availableProductSql.ts`): `AVAILABLE_VOUCHER_JOINS` (batch/voucher joins), `AVAILABLE_PRODUCT_ACTIVE` (`p.active = TRUE`), `AVAILABLE_PRODUCT_HAVING` (`COUNT(v.id) > p.sold_out_quantity`), plus a `buildChainHasAvailableProductExists(chainIdColumn: IPrisma.Sql)` correlated-EXISTS builder. Consumed by `ProductRepository.buildFindManyAvailableQuery` (top-level GROUP BY/HAVING) AND `LocationRepository.buildAvailableProductsWhere` (correlated `AND EXISTS(... l.chain_id ...)`).
- **Alias contract is the tax:** fragments reference bare aliases (`p`/`b`/`v`) and assume a `GROUP BY p.id, p.sold_out_quantity` — document it in the module header; a query embedding them with different aliases breaks at runtime, not compile time. Acceptable when both current call sites already use those aliases.
- `IPrisma.sql` nests (`sql\`AND ${otherSql}\``). Pass the correlation column as `IPrisma.sql\`l.chain_id\`` — a **code constant, never user input**, so no injection surface. The ProductRepository refactor emitted byte-identical SQL (fragments reproduce the old text), so behavior was preserved without a test (repo has no `*.spec.ts`).
- **SQL fragment, not JS filter, when the query paginates:** a `WHERE`/`EXISTS` fragment runs before `LIMIT/OFFSET`/`ORDER BY`; JS-filtering the returned page silently drops rows (fewer than `limit`) and misaligns the next offset. Add it as a conditional `buildXxxWhere(flag?)` fragment (returns `sql\`\`` when off) matching the repo's existing `WHERE 1 = 1` composable-fragment style, driven by a new optional input field.

## Email bodies: email-safe HTML as a pure template in the case layer; keep transport thin
Composing an email's content (which tables, which copy) is business/presentation logic → lives in the case layer as **pure free functions** (`case/global/stockReport/stockReportEmailTemplate.ts`, only `import type` deps, no I/O/framework → unit-testable). The transport (`StationsIntegration.sendEmail`) stays plumbing in infra. See [[project-stock-report]].
- **Email-safe HTML only:** `<table>` layout + fully **inline** CSS, web-safe/fallback fonts. Email clients (Gmail/Outlook) strip `<style>` blocks, ignore flex/grid, don't load external stylesheets. Approximate a dashboard look within those limits — not pixel-perfect. `escapeHtml` every interpolated value.
- Simple date/number formatting for the body (`dd/MM/yyyy`, days-remaining `Math.ceil` diff) is fine with **built-in Date** — no date-fns adapter needed (same "built-in Date is enough" precedent as `BatchUseCase.parseFutureExpireDate`). Compute derived display values (e.g. "days remaining") in the template/use case rather than adding a SQL column.
- The gather+render use-case method returns `string | null` with **`null` = nothing to report = skip send** (don't send an "all clear" email); the caller's send path gates on non-null.
- Visual QA without a mail client: render the pure template with sample data via `ts-node -T`, pipe to an `.html`, screenshot with `google-chrome --headless --screenshot`.

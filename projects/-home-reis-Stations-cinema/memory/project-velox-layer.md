---
name: project-velox-layer
description: "Velox integration: integration methods + error typing, order create/paid flow, status audit fields, cron"
metadata: 
  node_type: memory
  type: project
  originSessionId: e186d972-5622-4a16-8be4-e97890cba234
---

## Velox integration
`VeloxIntegration` (`src/infra/integration/velox/`) wraps the Velox 3rd-party API. Reads `VELOX_API_URL`, `API_USERNAME`, `API_PASSWORD` from env. Auth via HTTP Basic (`authCredentials()` returns `AxiosRequestConfig`).

Current methods: `findManyScreenings`, `findOneMovie`, `createCustomReserveId`, `reserveChairs`, `confirmOrder`.

Domain contract: `IVeloxIntegration` in `src/domain/integration/velox/IVeloxIntegration.ts`.

**Error typing (not `any`):** every catch uses private `_extractErrorMessage(error: unknown)` — guards with `isAxiosError<IVeloxIntegrationErrorResponse>` (`{ Message: string }`, external interface) and returns `error.response?.data.Message`, else undefined. Centralized so the Velox error shape lives in one place; also fixes the old unguarded `error.response.data.Message` which threw a TypeError (masking the real error) on a network/timeout failure with no `.response`. Import axios bits `from 'axios'` (the old `node_modules/axios/index.cjs` path was wrong).

## Velox use cases
- `VeloxMovieUseCase` (global) — `create`, `findOne` — uses `VeloxMovieRepository`; module imports `RepositoryModule`
- `VeloxMovieAppUseCase` (app) — `findMany(input)` — delegates to `VeloxScreeningUseCase.findManyGrouped`; module imports `VeloxScreeningUseCaseModule`

## Velox controller tree
- `VeloxAppControllerModule` at `src/infra/controller/app/velox/` — exports `veloxAppRoutes`
  - Registered in `AppControllerModule` at path `velox`
  - Child: `VeloxMovieAppControllerModule` at path `movie` → `GET /app/velox/movie`

## Velox order flow (implemented)
Controller tree now also has `VeloxOrderAppControllerModule` at path `order` → `/app/velox/order` with `POST /` (create), `POST /reserve`, `POST /resolve` (`@AuthMicroservice`). Also `VeloxMovieAppControllerModule` covers movie.

**Webhook routing by integration (no cycle):** `OrderUseCase._webhookPath(integration)` builds the payment webhook URL at create time — `/cinema/app/order/resolve` for null, `/cinema/app/velox/order/resolve` for velox. So the Payment API calls the integration's own resolve endpoint. `VeloxOrderUseCase.resolve` handles `paid` itself (velox `_paid`) and delegates the other statuses to `OrderUseCase.resolve`. Dependency stays one-way: velox → order; `OrderUseCase` never imports velox. See [[feedback-patterns]] (aggregate-boundary rule).

**Velox order create is fully atomic on the DB side.** `VeloxOrderUseCase.create`: assert ticket==chair counts → reserve chairs (Velox API) → `OrderUseCase.initialize` (prep) → `VeloxOrderRepository.create` (ONE tx: base order + vouchers + VeloxOrder + seats) → `OrderUseCase.requestPayment` (pays LAST). Payment-last means the existing compensation (`release` → `failedOnRequest`) covers the whole DB state; no "paid but seatless". Returns paymentId.

**Repos/primitives:** `VeloxOrderRepository` (create → IOrderNew, update) + tx-bound `createVeloxOrder`/`updateVeloxOrder`; `VeloxSeatRepository` (create = createMany) + tx-bound `createVeloxSeat`. `VeloxOrderRepository.create` composes the tx-bound `createOrderWithVouchers` (extracted from `OrderRepository.create`) + `createVeloxOrder` + `createVeloxSeat`. `orderId` is generated inside the tx, so seats are built WITHOUT orderId and the repo injects it.

**Voucher ↔ VeloxSeat** one-to-one: `VeloxSeat.voucherId Int? @unique` (FK on seat, nullable — assigned only on paid). Removed the relic `voucher String?`; also fixed `IVeloxSeat.voucherId` entity type from `string` to `number` (schema is `Int?`).

## Velox `_paid` (implemented)
`VeloxOrderUseCase._paid`: read → assert → `confirmOrder` (external, OUTSIDE tx) → finalize (ONE tx). Steps:
- **Read model (velox-owned):** `VeloxOrderRepository.findOneForConfirmation(orderId)` → `IVeloxOrderConfirmationDetails` (`orderId, userId, customReserveId, placeId, isConfirmed, seats[], ticketVouchers: {id,code}[]`). Built via `VeloxOrderConfirmationDBO` + `CONFIRMATION_SELECT` (order.userId + veloxOrder + seats ordered by id + vouchers filtered to `batch.product.type='ticket'` ordered by id). Carries what `IOrderDetails` lacks (userId, ticket-only vouchers, voucher id). Repo returns null when order/veloxOrder missing; DBO gets veloxOrder pre-narrowed non-null.
- **Voucher↔seat pairing by index:** `seats` and `ticketVouchers` BOTH ordered by id, so index `i` pairs the same voucher with the same seat in both the confirm-order coupon (`formatConfirmOrderInput`) and the seat update `voucherId` (`formatVeloxSeatsUpdate`). Lengths asserted equal before use. Barcode is still matched back by seatNumber (Velox may reorder orderedItem).
- **`VeloxOrderRepository.confirmPaid({orderId, seatsUpdate, veloxOrderUpdate})`** = ONE tx (READ COMMITTED, 10s): `confirmVouchersForOrder` + new tx-bound `updateVeloxSeats` (per-row update, distinct voucherId/barcode each) + `updateVeloxOrder` + guarded `order.updateMany({where:{paymentStatus:'waiting'}, data:{paymentStatus:'paid', expireAt:null}})`. Dropped the old `_orderUseCase.resolve` delegation from the paid path.
- **Mapper extraction:** the three pure build fns live in `veloxOrderConfirmationMapper.ts` (`formatConfirmOrderInput` takes `dateUtil` as a param to stay pure; `formatVeloxSeatsUpdate`; `formatVeloxOrderUpdate` which also writes `status: 'success'`). Extracted because the try/catch plumbing pushed the use case past the 300-line `max-lines` limit. See [[feedback-patterns]].
- **Saga caveat (known, unfixed):** `confirmOrder` commits on Velox before the tx; a tx failure after a successful confirm isn't caught by the `isConfirmed` guard (movieName not yet persisted) — relies on Velox `confirmOrder` idempotency on retry.

**Decisions:** chair-release on failure relies on Velox's own routine (no release route our side); failed velox orders KEEP their seats/VeloxOrder rows for audit.

## VeloxOrder status/error audit fields (implemented)
`VeloxOrder.status VeloxOrderStatus @default(created)` + `error String? @db.Text`. Enum `VeloxOrderStatus`: `created | success | voucherQuantityMismatch | failedOnVeloxOrderConfirm | failedOnDbOrderConfirm`. TS mirror `VELOX_ORDER_STATUS`/`TVeloxOrderStatus` (const-object pattern like `TPaymentStatus`). **Scoped to the `_paid` phase only** — create-phase failures (chair reserve, db-create rollback) happen before the row exists/commits so they can't be persisted (log on `customReserveId` instead), and create is synchronous so the caller already sees the error. See [[feedback-patterns]] (durable audit state only where a row exists). Write-only: `status`/`error` live on `IVeloxOrderRepositoryUpdate` (NOT `IVeloxOrderInfo`) since no read model needs them yet. `success` written inside the confirmPaid tx (via the mapper); failures recorded by best-effort `_recordPaidFailure` in `_paid`'s catches (`failedOnDbOrderConfirm` buckets ALL post-confirm failures incl. barcode-match, since Velox already committed). `orderNotFound`/already-confirmed stay throw-only. Needs a prisma migration (`migrate dev --name add_velox_order_status`).

## VeloxScreeningCron
Located at `src/infra/scheduler/velox/screening/VeloxScreeningCron.ts`. Uses `findManyLocationIntegrationInfo('velox')` to get all velox locations, then fetches screenings from the Velox API for each location. Uses `pLimit` for concurrency control. Caches movie posters in a `Partial<Record<string, string | null>>` map during the cron run.

**Why:** Velox screenings need to be synced periodically since they come from a 3rd-party API; caching avoids redundant `findMovie` calls for movies showing at multiple locations.

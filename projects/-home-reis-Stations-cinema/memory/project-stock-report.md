---
name: project-stock-report
description: "Stock report feature — daily digest email of low-stock products + soon-to-expire batches. Repo queries (ProductRepository.findManyLowStock raw SQL, BatchRepository.findManyExpiring ORM), StockReportUseCase.composeReport (gather+render, null=skip), email-safe HTML table template, shared availableProductSql. Email send/recipients/cron wired by the user."
metadata: 
  node_type: memory
  type: project
  originSessionId: d7b0a2eb-847d-4336-91c9-164942959ffa
---

Daily ops digest emailed to a hardcoded recipient list: two tables — **low-stock products** and **batches near expiry**. Built in the `stockReport` slice; the email *transport/recipients/daily cron* were wired by the user separately (not in the use-case code), so `composeReport` is the integration seam.

## Two conditions (business rules live in the use case, not the repo)
Thresholds are named constants in `case/global/stockReport/StockReportUseCase.ts` (`LOW_STOCK_THRESHOLD`, `EXPIRY_WINDOW_DAYS`) — the use case owns the "how low / how soon" rule and the date-window math; repos are dumb parameterized queries.
1. **Low stock** — active products whose count of `available` vouchers in **active**, non-expired batches is `<= threshold`. (Originally included inactive batches for reassignment-in-progress, but the PO changed it to **active batches only** — `b.active = TRUE` filter. Note this diverges from condition-2 which keeps inactive batches.)
2. **Expiring** — batches (both **active AND inactive**) with `now < expireAt <= now + N days`. Already-expired excluded. Flat row shape (one row per batch carrying product+chain), ordered by soonest expiry.

## Repository methods
- `ProductRepository.findManyLowStock(maxVouchers)` → **raw SQL** (ORM can't express `GROUP BY product HAVING COUNT(voucher) <= n` across the product→batch→voucher join). `LEFT JOIN`s so a product with 0 stock surfaces; `CAST(COUNT(v.id) AS SIGNED)` + DBO normalizes bigint→number (`Number(row.voucherTotal)`); `ORDER BY voucherTotal ASC`. DBO `ProductLowStockDBO` / `IProductLowStock { productId, productName, chainId, chainName, voucherTotal }`.
- `BatchRepository.findManyExpiring({ from, to })` → **plain ORM** `findMany` with nested `select`, `orderBy expireAt asc`, no active filter. Typed via satisfies-select + GetPayload (`BATCH_EXPIRING_SELECT`). DBO `BatchExpiringDBO` / `IBatchExpiring { batchId, expireAt, createdAt, productId, productName, chainId, chainName }`. Window bounds (`new Date()` + `now+Nd` via built-in Date) are computed in the use case and passed in via `IBatchRepositoryFindManyExpiringInput`.

## Use case (`StockReportUseCase` / `IStockReportUseCase`)
`findLowStockProducts()`, `findExpiringBatches()` (computes the window), and `composeReport(): Promise<string | null>` — gathers both (Promise.all), returns **`null` when both are empty** (PO: no "all clear" email → null is the caller's skip signal), else the rendered HTML. Injects `ProductRepository` + `BatchRepository` only (no email dep — the user's send path calls `composeReport` and hands the string to the transport).

## Email template (`stockReportEmailTemplate.ts`, pure free functions)
`buildStockReportEmailHtml({ lowStock, expiring, now })`. **Email-safe HTML**: `<table>` layout + fully **inline CSS** (Gmail/Outlook strip `<style>`, ignore flex/grid, no external CSS), `Arial` fallback font. Styled to approximate the Starbase dashboard (light-gray uppercase header row, bold product name, muted ids, subtle borders, purple `#7c3aed` chain links). Pure string assembly (only `import type` deps) → unit-testable, no I/O/framework. "Dias restantes" computed in JS (`Math.ceil` day diff) and dates formatted `dd/MM/yyyy` via built-in Date — **no query change** needed, no date-fns adapter. Chain name on both tables links to `https://starbase.stations.cloud/#/cinema/redes/${chainId}?aba=estoque`. Template renders rows in received order (does NOT re-sort) — relies on repo `ORDER BY`. `escapeHtml` on all interpolated text. Per-section empty-state line when one list is empty but the other isn't.

## Shared availability rule
Condition-1's "available product" criteria is the SAME as `ProductRepository.buildFindManyAvailableQuery`, extracted into `infra/repository/product/availableProductSql.ts` (single source of truth) — see [[project-location-layer]] (which reuses it for the `onlyChainsWithAvailableProducts` filter) and [[feedback-patterns]] (shared-SQL-fragment + alias-contract pattern).

Preview tip: the HTML can be rendered headless for visual check — ran the template with sample data via `ts-node -T`, piped to an `.html`, screenshotted with `google-chrome --headless --screenshot`.

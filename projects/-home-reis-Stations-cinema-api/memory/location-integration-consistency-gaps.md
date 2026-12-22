---
name: location-integration-consistency-gaps
description: "Status of Location integration typing/consistency invariants — now enforced at DB, write path, read, and type level"
metadata: 
  node_type: memory
  type: project
  originSessionId: 53a6499b-1566-4c6f-a803-42847aa57ab4
---

History of the Location integration consistency work (context: [[location-integration-strategy]]). Resolved 2026-10-07.

**Invariant "integration='velox' ⟺ VeloxLocation row exists" is now enforced at four layers:**
1. **DB** — `VeloxLocation` has shared PK `locationId` + constant `integration` discriminator + composite FK `(locationId, integration) → Location(id, integration)` (backed by `@@unique([id, integration])`). Enforces "satellite row ⟹ integration='velox'". Migration `enforce_velox_integration_invariant`.
2. **Write path** — all integration mutations go through `LocationRepository.setVeloxIntegration` / `clearIntegration`, each a single `$transaction` ordered to respect the FK. Enforces the "integration='velox' ⟹ satellite row" direction for app writes.
3. **Read path** — `toLocationDetails` / `toLocationIntegrationInfo` (factory functions in the DBO files) throw if the discriminant and satellite row disagree, catching out-of-band corruption.
4. **Type level** — `ILocationDetails` and `ILocationIntegrationInfo` are now real **discriminated unions** (`INull... | IVelox...`), each built on a shared `*Base` interface. Narrowing on `integration === 'velox'` narrows `integrationInfo` to non-null. The velox variants extend the base (no more `Omit<...>`), and the DBOs are factory functions (a class can't `implements` a union).

**Why:** this was the real correctness risk, ahead of the PK choice (the shared PK ended up adopted as part of layer 1).

**Still worth revisiting later:** `IOrder` ([src/domain/entity/order/IOrder.ts]) is still flat (`integration: TIntegrations`, `integrationInfo: null`, plus a `expiteAt` typo) — give orders the same discriminated-union treatment when the per-integration OrderUseCases are built.

---
name: location-integration-strategy
description: "How Location/integration architecture works — frontend-dispatched strategy pattern keyed on the `integration` discriminant"
metadata: 
  node_type: memory
  type: project
  originSessionId: 53a6499b-1566-4c6f-a803-42847aa57ab4
---

The Location system is an integration **strategy pattern with the frontend app as the dispatcher**.

Flow:
1. Frontend calls `GET /location` → `ILocationListing[]`.
2. User picks one; frontend calls `GET /location/:id` → `ILocationDetails`.
3. `ILocationDetails.integration` is the discriminant (`TIntegrations = null | 'velox'`, more integrations later). `null` = no integration; `'velox'` = Velox; TypeScript narrows on `integration: 'velox'` (see `IVeloxLocationDetails`).
4. Once the frontend knows the integration, it calls that integration's own namespaced routes (`/velox/movie`, future `/velox/order`, etc.) to do movie search, order creation, order viewing, seat selection.

Each integration gets its **own** per-concern use cases/controllers (`VeloxMovieAppUseCase` exists; `VeloxOrderUseCase` etc. still to be implemented), under `src/case/app/<integration>/` and `src/infra/controller/app/<integration>/`, routed under `/<integration>/*` (see `AppControllerModule` / `VeloxAppControllerModule`). The generic `/location` endpoints stay shared across all integrations; only the integration-specific behavior is namespaced.

**Why:** integrations (Velox, future ones) have genuinely different movie/order/seat APIs, so the backend exposes one strategy per integration rather than one polymorphic endpoint. The frontend does the dispatch because it already holds the chosen location's `integration` value.

**How to apply:** when adding an integration, add its `TIntegrations` literal, a narrowed `I<X>LocationDetails` type, its namespaced use cases/controllers/routes, and keep `/location` generic. See open design gaps in [[location-integration-consistency-gaps]].

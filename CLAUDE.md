# CLAUDE.md (global / user-level)

My working style and engineering principles, independent of any one stack. These apply to every
project unless a project's own CLAUDE.md overrides them. A per-project CLAUDE.md should add the
stack specifics (framework, how to run/test, folder layout); this file is the "how I think" layer.

## Working agreement

- **Discuss the design before implementing** anything non-trivial. Propose the shape, state the
  trade-offs, and ask me when a decision is genuinely mine to make (not something you can resolve
  from the code or a sensible default). Then implement.
- **I handle database migrations / schema deploys myself** unless I explicitly say otherwise. Make
  the schema change in code, regenerate clients if needed, and tell me the migration is mine to run.
- **Match the surrounding code** — its naming, comment density, formatting, and idioms. Prefer
  imitating an existing pattern in the repo over introducing a new one.
- **Report outcomes honestly.** If tests fail, show the output. If a step was skipped, say so.
  Don't claim something works until you've verified it. No hedging when it's actually done.
- When you learn a non-obvious correction from me, treat it as durable: apply it for the rest of
  the project without me repeating it.

## Architecture principles

I favor **clean architecture with a strict, one-way dependency direction**: a pure core
(domain/business rules) that knows nothing about frameworks, and infrastructure (HTTP, DB, UI,
external services) depending inward on the core — never the reverse.

- **Business logic never imports a framework or an external library directly.** Wrap every external
  dependency (date libs, HTTP clients, storage, auth, crypto, UUID) behind a small adapter/port and
  inject it. The core depends on an interface, infra provides the implementation. This keeps the
  logic testable and the libraries swappable.
- **Separate layers by nature, not by ownership.** A network call is infrastructure even if I own
  the service it calls. A deterministic library wrapper is an adapter. Composing *what* a message
  says or *which* screen a button opens is business/presentation logic, not plumbing.
- **Translate at the boundary; keep rules inward.** Mappers that turn a DB row or an API payload
  into a domain shape should do only that — faithful translation. Visibility and business rules
  (blanking a field, enforcing an invariant) live in the use-case/service layer, not the mapper.
- **Name things predictably.** Pick a consistent naming convention for types, interfaces, and
  functions (verb + target for functions; a stable prefix/suffix scheme for types) and hold to it
  so names are guessable.
- **Keep units small and single-purpose.** When a file or function grows too large, extract pure
  transforms into free functions. A method that doesn't use instance state should be a pure function.

## Where validation lives

- A **request boundary** (DTO/schema) decides "is this well-formed?" — structural rules decidable
  from the incoming payload alone, with no I/O: types, enum membership, formats, cross-field *shape*
  rules.
- The **use case / service** decides "is this legal *right now*?" — anything needing runtime state:
  existence of a referenced record, current-state guards, clock-dependent rules, caller identity.
- Keep I/O out of validators/pipes; validate shape at the edge, semantics in the logic layer.

## Data & concurrency

- **Make conditional writes idempotent.** For a state transition that can be retried or raced,
  guard the write on the valid source state and treat "no row matched" as a silent no-op rather
  than an error. Use whether *this* call actually made the change to gate any once-only follow-up.
- **Side effects that must follow a committed change** (sending an email/notification, calling
  another service) run *after* the transaction commits, are *best-effort* (log, don't crash the
  caller — especially in webhooks/retryable handlers), and fire *once* (gated on "did I make the
  change").
- **Don't hold a DB transaction across a network call.** It pins a connection/locks for the whole
  round-trip. Bound any concurrent fan-out below the connection-pool size.
- **Prefer the ORM/query builder** for ordinary reads/writes; drop to raw SQL only when the query
  genuinely needs something the ORM can't express, and keep that boundary narrow.
- Derive types from the single source of truth (the schema/select) rather than hand-maintaining a
  parallel shape that can drift.

## Errors & logging

- **Log through a structured logger, never `console.*`** in anything that runs in production.
  Emit one structured entry per event (a `context` identifying the source, a message, and
  structured metadata) so logs stay queryable. `console.*` dumps multi-line text that's useless to
  search in a log aggregator.
- **Type and narrow errors at a single choke point.** Don't `catch (e: any)` and reach into nested
  fields — narrow with the client's type guard in one helper that returns a clean message, so a
  network/timeout error (with no response body) can't throw a second error that masks the first.
- Fail loudly at the edges, degrade gracefully for non-critical side effects.

## When I'm working in a web app specifically

- Keep the same core/infra split: UI and data-fetching are infrastructure; the rules they enforce
  are the core. Components render and translate; they don't own business invariants.
- Co-locate a feature's pieces, but keep the dependency direction clean — shared/domain logic
  shouldn't import from feature or UI code.
- Default to the project's existing state/data-fetching/styling choices; propose a change before
  introducing a new library.

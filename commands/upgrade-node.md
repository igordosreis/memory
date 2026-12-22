---
description: Safely upgrade this repo from Node 20 to Node 24.22.1 (RCE-patched) — verify dependency compatibility first, then apply and verify the build.
argument-hint: "[target version, e.g. 24.22.1 — defaults to 24.22.1]"
---

Upgrade this repo from Node 20 to Node **$1** (default to `24.22.1` — the RCE-patched
release — if no version was given). Verify dependency compatibility FIRST, report any
blockers, then apply and verify it builds.

Treat `package-lock.json` as the source of truth — the Docker image builds via `npm ci`.
My local `node_modules` may be stale, so don't trust it for this analysis.

1. Compatibility check (report before editing anything):
   - Scan every package in `package-lock.json` that declares `engines.node` and test it
     against the target version with semver. List any that EXCLUDE it.
   - Find native / ABI-linked addons: packages with install scripts, `binding.gyp`,
     bundled `*.node` binaries, or known-native names (bcrypt, sharp, re2, canvas,
     node-sass, grpc [native], better-sqlite3, etc.). These are the real ABI risk on a
     Node major bump. Say which are actually pure-JS (e.g. `@grpc/grpc-js`, used by
     Firestore) vs truly native.
   - For standalone-binary or platform deps (Prisma engine, `@google-cloud/firestore` +
     gRPC, etc.) and the main framework, confirm the installed version officially
     supports the target Node; if not, tell me the minimum version to bump to — don't
     bump silently.
   - Check for other Node-20 pins: `.nvmrc`, `.node-version`, package.json `engines`,
     and CI workflows (`node-version:`).

2. Apply (only if there are no hard blockers):
   - Dockerfile: every `FROM node:20-*` → `node:<target>-alpine` (keep the existing
     `-alpine`/`-slim` variant the file already uses).
   - package.json volta pin → the target version.
   - `@types/node` → `^<major>`, then regenerate ONLY the lockfile with
     `npm install --package-lock-only` using a Node-<major> npm; keep `lockfileVersion 3`
     and confirm the diff is minimal (just `@types/node` + `undici-types`).
   - Update any `.nvmrc` / `.node-version` / `engines` / CI `node-version` pins to the
     target major.

3. Verify (local only — do NOT commit, push, or open a PR; leave the diff for me to review):
   - Build & types: `npm ci && npx tsc --noEmit`.
   - Tests + lint: run the repo's test script and lint script if they exist.
   - Docker build on the new base: run the actual `docker build` so `npm ci`, any native
     compile, and musl/openssl all get validated in-container — this is where platform /
     engine issues surface, not on the host.
   - Boot smoke test: start the app with a timeout and confirm it comes up (hit `/health`
     if it exists). This is what catches a native addon that fails to load at runtime,
     which `tsc` cannot see — prefer booting the built image/container, fall back to the
     start script.
   Report every step's result honestly — don't claim success unless each one actually
   passed. If a step can't run (no Docker daemon, no start script, no tests), say so
   explicitly instead of skipping it silently.

4. Summarize: files changed, any dependency that required a version bump, the verification
   results, and residual risks.

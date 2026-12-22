---
name: node-requires-bash-c-wrapper
description: "In this harness bare `node`/`pnpm` resolve to system Node v12; wrap in `bash -c` to get nvm v24"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: ecf78725-c2db-4824-bf24-c0a748ef3552
---

Run Node tooling here as `bash -c '<cmd>'` (e.g. `bash -c 'pnpm run build'`, `bash -c 'node node_modules/typescript/lib/tsc.js --noEmit'`). Bare `node`/`pnpm`/`npm` hit `/usr/bin/node` v12.22.9 and fail; the project needs nvm's v24.14.1.

**Why:** VS Code is launched by the systemd user manager (not the terminal), so it inherits a PATH with `/usr/bin` first and nvm at position ~9. The harness spawns a fresh bash per call and injects settings `env` via prepended `export` *after* startup, so `env.PATH` is ignored and `BASH_ENV` isn't sourced by the top-level shell — bare `node` can't be fixed at runtime. A nested `bash -c` is a fresh non-interactive shell that DOES read `BASH_ENV` at its own startup.

**How to apply:** `~/.claude/settings.json` sets `env.BASH_ENV` → `~/.claude/harness-env.sh`, which prepends the nvm v24.14.1 bin. That makes any `bash -c` wrapped command resolve to v24. The user chose this over the permanent fix (`~/.config/environment.d` + full logout/login) to avoid a re-login and version-hardcoding. If node is upgraded from v24.14.1, update the path in `harness-env.sh`. `node -v` in a normal login terminal already shows v24 — this only affects the Claude Code harness.

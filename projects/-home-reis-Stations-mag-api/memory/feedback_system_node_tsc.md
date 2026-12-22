---
name: system-node-vs-nvm-tsc
description: "Bash tool uses system Node (/usr/bin/node v12), not nvm. TypeScript 6 crashes on Node 12; workaround is to call tsc via full nvm node path."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 4d79a3f0-659f-4946-b8ba-de93ad6a48fb
---

The Claude Code Bash tool does not source `.bashrc`/nvm, so it always runs with the **system Node** (`/usr/bin/node`). On this machine (Ubuntu 22.04 LTS) that is **v12.22.9** — the version shipped in Ubuntu's default apt repos.

**Why TypeScript 6 fails but TypeScript 5 didn't:**
TypeScript 6 uses `??=` (nullish coalescing assignment) in its own compiled source, which is a syntax error on Node 12. TypeScript 5.1.x still runs on Node 12, so projects using `^5.1.3` appeared to work fine.

**Workaround — call tsc directly with the nvm node:**
```bash
/home/reis/.nvm/versions/node/v24.22.1/bin/node \
  node_modules/.pnpm/typescript@X.Y.Z/node_modules/typescript/bin/tsc --noEmit
```

**Long-term fix applied:** add `.nvmrc` with `24.22.1` to any project using TypeScript 6+. Tools that respect `.nvmrc` (nvm `use`, editors, CI) will auto-select the right version.

**Why:** Ubuntu 22.04 LTS packages Node 12.22.9 as the system nodejs. nvm-managed versions live under `~/.nvm/versions/node/` and are only active in interactive shells that source `.bashrc`.

**How to apply:** Whenever `pnpm run build` or `tsc --noEmit` fails with a `SyntaxError: Unexpected token '?'` or similar, this is the cause. Use the full nvm path workaround above, and add `.nvmrc` if the project doesn't have one.

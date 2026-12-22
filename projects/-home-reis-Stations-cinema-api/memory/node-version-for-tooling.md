---
name: node-version-for-tooling
description: Node on PATH is an old v12 that breaks prisma/tsc/eslint — prefix commands with the nvm v24 bin
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 53a6499b-1566-4c6f-a803-42847aa57ab4
---

`node` on PATH is system **v12.22.9** (`/usr/bin/node`), which crashes modern tooling (prisma CLI, tsc 6.x, eslint) with syntax errors like `Unexpected token '?'`/`Unexpected token '.'`. The real runtime is nvm **v24.14.1** at `/home/reis/.nvm/versions/node/v24.14.1/bin/node`.

**Why:** fresh repo clones don't carry the local permission allowlist, so this resurfaces each clone.

**How to apply:** prefix tooling commands with the v24 bin on PATH, e.g.
`PATH=/home/reis/.nvm/versions/node/v24.14.1/bin:$PATH pnpm exec prisma validate`
(works for `prisma generate`, `tsc --noEmit`, `eslint`). Plain `pnpm exec`/`node ...` alone still picks up v12. Relates to [[location-integration-strategy]] work.

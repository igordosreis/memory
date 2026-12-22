---
name: skill-typescript-expert
description: "TypeScript Expert skill installed at .agents/skills/typescript-expert — covers type-level programming, performance, migration, monorepo, and modern tooling"
metadata: 
  node_type: memory
  type: reference
  originSessionId: db56efee-d799-4790-a89b-d855c0a80a6c
---

A community-sourced skill is installed at `.agents/skills/typescript-expert/` in this project.

**Invoke when:** User asks for TypeScript help, type system improvements, tsconfig tuning, migration, monorepo setup, or tooling decisions (Biome vs ESLint, Vitest, etc.).

**Defer to specialist agents when:**
- Deep bundler internals → `typescript-build-expert`
- ESM/CJS migration or circular deps → `typescript-module-expert`
- Type performance profiling or compiler internals → `typescript-type-expert`

## What's included

| File | Purpose |
|------|---------|
| `SKILL.md` | Full skill instructions (workflow, patterns, checklists) |
| `references/typescript-cheatsheet.md` | Quick reference for types, generics, utility types, type guards, etc. |
| `references/utility-types.ts` | Ready-to-copy utility types: `Brand`, `Result`, `Option`, `DeepReadonly`, `DeepPartial`, `Merge`, `PathOf`, `JsonValue`, `assertNever`, etc. |
| `references/tsconfig-strict.json` | Strict TypeScript 5.x tsconfig template |
| `scripts/ts_diagnostic.py` | Python script — run `python3 .agents/skills/typescript-expert/scripts/ts_diagnostic.py` from project root to audit versions, tsconfig flags, `any` usage, type errors, and performance |

## Key patterns from the skill

- **Branded types** for domain primitives to prevent primitive obsession
- **`satisfies` operator** (TS 5.0+) to validate shapes while preserving literals
- **`as const`** for maximum literal inference
- **Discriminated unions + `assertNever`** for exhaustive switch cases
- **`interface` over `type`** for object shapes (better error messages, extensible)
- **`unknown` over `any`** everywhere — narrow with type guards

## Validation commands

```bash
npm run -s typecheck || npx tsc --noEmit
npm test -s
python3 .agents/skills/typescript-expert/scripts/ts_diagnostic.py
```

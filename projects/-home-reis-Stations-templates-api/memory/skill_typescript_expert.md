---
name: skill-typescript-expert
description: The typescript-expert community skill is installed and must be invoked for TypeScript tasks in this project
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 4a112f45-e9a9-4b0a-984c-c540ec5762b1
---

Always invoke the `typescript-expert` skill (via `Skill` tool, `skill: "typescript-expert"`) when working on TypeScript-related tasks in this project.

**Why:** The user installed this community skill specifically for TypeScript expertise and noticed it wasn't being used.

**How to apply:** Trigger it when diagnosing type errors, designing type-level patterns, fixing generics, resolving module/path issues, improving build performance, or reviewing TypeScript code for type safety. Skip only for pure runtime/logic tasks with no type-system involvement.

The skill is at `.agents/skills/typescript-expert/SKILL.md` and registered in `skills-lock.json`.

---
name: feedback-end-of-turn-summary
description: Always end implementation turns with a short summary of what changed and notable decisions
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e00fda96-2bac-4336-8c37-ed1d06c854e9
---

Always close an implementation turn with a short summary: what files changed and any non-obvious decisions made. Do this automatically after completing a task, without waiting to be asked.

**Why:** User explicitly noted it was missing and expects it as standard practice.

**How to apply:** After the last code change in a turn, write 2–4 sentences covering (1) what was created/modified and (2) any non-obvious decisions (e.g. why something is static, why a type is optional, etc.).

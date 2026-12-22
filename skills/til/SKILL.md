---
name: til
description: Capture a "Today I Learned" note from the current conversation into the personal TIL knowledge base at ~/til/README.md. Formats each note with date, repo, file, before/after code, detailed reasoning, and (only when genuinely useful) further reading, grouped by subject with a table-of-contents index and collapsible <details> blocks. Use when the user types /til, or asks to "save this as a TIL", "add a TIL", or record a coding insight/lesson.
---

# TIL — Today I Learned

Append a note capturing something learned in the current session to `~/til/README.md`.

> This skill runs from `~/.claude/skills/til/SKILL.md` and is mirrored at `~/til/SKILL.md` so it
> can be published in the TIL git repo alongside the notes. If you edit this file, copy the new
> version to `~/til/SKILL.md` too (keep the two identical).

## 1. Identify the insight
- If the user passed a hint after `/til` (e.g. `/til the updateMany idempotency thing`), use it to locate the relevant exchange.
- Otherwise infer the most recent, substantive insight from the conversation (a non-obvious decision, gotcha, or technique — not a trivial fact).
- If it's genuinely ambiguous which insight to capture, ask the user briefly rather than guessing.

## 2. Gather the fields
- **title**: a short, specific phrase (e.g. "updateMany vs update for guarded idempotent writes").
- **date**: today's date, `YYYY-MM-DD`. Get it from the environment/context, don't guess.
- **repo**: the basename of the current git root (`git rev-parse --show-toplevel`), or the working-directory name if not a repo.
- **file(s)**: the file(s) the lesson relates to (name, or `path:line` if useful). May be omitted for a purely conceptual note.
- **before / after**: minimal code snippets showing the change or contrast. Keep them tight — just enough to make the point. Omit if the lesson isn't code-diff-shaped.
- **why**: the reasoning, in more depth than a code comment would carry — the *why*, the trade-offs, the failure mode it avoids. This is the heart of the note.
- **further reading**: 0–3 references. ONLY include real, relevant resources you're confident exist (official docs, specs). Never invent URLs or titles. Omit the section entirely if you have nothing solid.

## 3. Pick the subject
Choose the best-fitting subject heading. A starter set is seeded (`Architecture`, `Concurrency`, `NestJS`, `Prisma`, `SQL`, `TypeScript`) but subjects are open-ended — reuse an existing one if it fits, otherwise **create a new subject on demand** (e.g. `Testing`, `Git`, `Performance`). Prefer a small, stable set over many narrow ones. If a note spans two subjects, file it under the most actionable one rather than duplicating.

## 4. Write the note
Read `~/til/README.md` (create it from the skeleton below if missing). Then:
- If the subject section exists, insert the note at the **top** of that section (newest first). If that section currently holds only the `_No notes yet._` placeholder, replace the placeholder with the note.
- If the subject is new, create its `## <Subject>` section in alphabetical order among existing subjects, and add a matching entry to the Index TOC.
- Keep the Index in sync with the subject sections (one bullet per subject, linking to its anchor).

Note format (a collapsible block so the file stays scannable as it grows):

```markdown
<details>
<summary><strong>&lt;title&gt;</strong> — &lt;date&gt; · &lt;repo&gt; · &lt;file&gt;</summary>

**Before**
` ``ts
<before code>
` ``

**After**
` ``ts
<after code>
` ``

**Why it matters**
<detailed reasoning>

**Further reading**
- <only if genuinely useful>
</details>
```

(Drop any of Before/After/Further reading that don't apply.)

## 5. Confirm
Tell the user what was added and under which subject — don't paste the whole file back. Do not run git; the user manages committing/pushing `~/til` themselves unless they ask.

## Skeleton for a new file
```markdown
# TIL — Today I Learned

A personal compilation of coding insights. Each note: what changed, and the reasoning behind it.

> Maintained with the `/til` Claude Code skill (`SKILL.md` in this repo — install to `~/.claude/skills/til/`).

## Index
- [Architecture](#architecture)
- [Concurrency](#concurrency)
- [NestJS](#nestjs)
- [Prisma](#prisma)
- [SQL](#sql)
- [TypeScript](#typescript)

---

## Architecture

_No notes yet._

## Concurrency

_No notes yet._

## NestJS

_No notes yet._

## Prisma

_No notes yet._

## SQL

_No notes yet._

## TypeScript

_No notes yet._
```

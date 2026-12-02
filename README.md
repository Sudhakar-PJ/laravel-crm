# PulseCRM — a Laravel course

A step-by-step Laravel course where the student builds **PulseCRM** (a multi-tenant B2B CRM) by hand,
with any AI assistant acting as instructor.

**Everything lives in one file: [`AGENTS.md`](AGENTS.md)** — rules (Part 1), syllabus (Part 2),
progress (Part 3). `CLAUDE.md` and `GEMINI.md` just point to it for tools that auto-load those names.
The Laravel app goes in `pulsecrm/` (created in Module 0).

## Starting a session (any AI)

Give the AI **`AGENTS.md`** — attach it, paste it, or (for AIs with repo access) just open this folder.
No other prompt is needed; the file tells the AI what to do. Optionally add: *"Start today's session."*

## Ending a session

Say **"let's stop here"**.
- AI with repo access: it updates Part 3 of `AGENTS.md` itself.
- Chat-only AI: it prints the Part 3 block (`<!-- PROGRESS:START -->` … `<!-- PROGRESS:END -->`).
  Replace that block in `AGENTS.md` with it and save.

Then commit:

```
git add -A
git commit -m "<message the AI suggested>"
```

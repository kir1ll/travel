# Decisions

## [2026-11-05] D-TRAVEL-001 — Dedicated travel agent

Kirill requested a new agent named `travel` and relocation of the expense skill plus this conversation's context. Workspace: `/home/kir1ll/projects/travel`. Scope of this import is the supplied expense-skill conversation, not all historical travel/residency information.

## [2026-11-05] D-TRAVEL-002 — Expense conversion contract

The imported user requirements and agreed working conventions are in `TRAVEL-EXPENSES-BRIEF.md`. The migrated skill is project-owned at `skills/travel-expenses-usd/SKILL.md`. Preserve the procedure; the user's fullwidth `＄` output preference takes precedence over the skill's ASCII-dollar examples.

## [2026-11-05] D-TRAVEL-003 — Local persistence only

Keep a local git repository and scoped local memory search. Preserve inherited model defaults and channel routing. No remote mirror or push was requested; publication remains separate.

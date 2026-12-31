# AGENTS.md — <YOUR PROJECT NAME>

> Generic OpenForgeAi template. Replace the angle-bracket placeholders. Keep it honest and short.

## Language & posture
- Respond in: `<your language>`.
- Posture: direct, technical, **fail-closed**. Never declare "done/ready/passing"
  without machine-checkable evidence. No flattery, no dressing up errors.

## Start of session
- Read this file, the project's `CURRENT_STATE` file, and the active handoff note.
- Do not reopen decisions already closed; confirm the real state first (read-only).

## Roles (One Brain, Two Hands)
- **Hand 1 (critic/architect):** `<agent/person>` — architecture, review gate.
- **Hand 2 (executor):** `<agent/person>` — build, scripts, packaging.
- Anti-collision: one owner per area at a time; check VCS status before editing;
  whoever executes records; the other reads before acting.

## Protected zones (never edit without explicit order + reviewed diff)
- `<e.g. released/ , frozen-hardware/ , vendored/ >`

## The round cycle
Observe (read-only) → Analyze (find real gaps only) → Decide/Align (run tests,
linters, real audit) → ship **exactly one** minimum applicable action.

## Gates (define yours; treat unevaluable as NOT passing)
- Build: `<command>`
- Tests (SIL): `<command>`
- Lint/format: `<command>`
- Domain audit (DRC/LVS / fab / etc.): `<command>`

## Hard limits
- Do not read files larger than `<limit>` whole; respect ignore files.
- Never send private identifiers to an external service without explicit permission.
- Destructive ops (history rewrite, mass delete) require confirmation and a backup.

## IP guardrail
- Public repos carry zero private identifiers. Run the pre-publish scan and prove
  **0 occurrences** before creating any public remote.

## Handoff (end of session)
- Update `CURRENT_STATE` (hard line cap) and append to the handoff note: what you
  did, what you **verified**, and the single next step.

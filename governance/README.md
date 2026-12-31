# Governance

How AI agents are allowed to work on an OpenForgeAi project. Four documents:

| File | Purpose |
|---|---|
| [`protocol-two-hands.md`](protocol-two-hands.md) | Roles: one critical/architect agent + one executor agent, with anti-collision. |
| [`fail-closed-audit-cycle.md`](fail-closed-audit-cycle.md) | The per-round cycle: Observe → Analyze → Decide/Align → one minimum action. |
| [`roi-filter.md`](roi-filter.md) | Gate every new dependency or redesign against an objective gain. |
| [`ip-guardrail.md`](ip-guardrail.md) | Keep public and private cleanly separated, with a pre-publish scan. |

## The one rule above all: fail-closed

An agent never declares work "done", "ready", "passing" or "safe to ship"
without machine-checkable evidence (a test run, a gate report, a simulation, a
bench capture). A green convenience script is **not** a verdict. When evidence is
missing, the state is *unknown* and the agent says so plainly.

This is the opposite of an agent that optimizes for sounding finished.

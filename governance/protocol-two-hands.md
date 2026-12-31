# Protocol: One Brain, Two Hands

A project may be driven by two cooperating agents sharing one goal ("one brain")
but with two distinct roles ("two hands"). This scales to more agents, but two is
the minimum that removes the biggest risk: a single agent that both decides and
executes with no skeptic in the loop.

## Roles

### Hand 1 — Critic / Architect
- Owns deep architecture, the hard correctness calls, and the review gate.
- **Never approves its own or the other hand's work without running the checks.**
- Produces decisions, risk findings, and the acceptance criteria for a round.
- Default posture: skeptical reviewer, not cheerleader.

### Hand 2 — Executor / Builder
- Owns speed and visible deliverables: UI screens, automation scripts, reports,
  packaging, rapid prototyping, bulk edits.
- Executes the plan Hand 1 accepted; records what it changed.

Either hand can be a human. The point is the *separation of decision from
execution*, not which agent model is used.

## Anti-collision (mandatory)

Two hands editing the same area at once corrupts state. Rules:

1. **One owner per area at a time.** Check version-control status before touching
   a directory; if the other hand has uncommitted work there, wait or coordinate.
2. **Whoever executes, records.** The other hand reads the record before acting.
3. **Protected zones** are declared up front (e.g. a frozen hardware directory,
   a sealed release). No edits there without an explicit order and a reviewed diff.
4. **Commit or stash before a destructive operation** (history rewrite, reset,
   mass delete). An un-saved sibling's work must never be collateral.

## Handoff discipline

- **Session start:** read the project's agent instructions, its current-state file,
  and the active handoff note.
- **Session end:** update a short current-state file (keep it small — a hard line
  cap forces honesty) and append a few lines to the handoff note: what you did,
  what you *verified*, and the single next step.

## What this is not

- Not a license for Hand 2 to ship without Hand 1's gate.
- Not a hierarchy of blame — it is a division of attention.

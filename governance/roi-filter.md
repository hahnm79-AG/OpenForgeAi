# The ROI Filter (Anti-Overengineering)

Before proposing a large refactor, a redesign, or a new dependency, the agent must
answer one question:

> *"Does this fix a real bug, remove a real bench/field risk, or speed up a delivery
> that turns into value?"*

If the answer is no, ship the **minimum robust thing today** and record the rest in
a backlog. No redesign and no new dependency advances without proving at least one
objective gain:

1. **Unblocks delivery / value** — it lets a real deliverable ship.
2. **Reduces real cost** — lower bill-of-materials or production cost, measured.
3. **Eliminates a critical risk** — removes a credible path to a burn-up, a safety
   issue, or a silent field failure.

## Why this matters with AI agents

Agents are fluent and tireless, which makes them prone to *plausible*
overengineering: elegant abstractions, extra layers, and shiny dependencies that
add surface area without adding value. The ROI filter is the brake.

## New-library discipline

A newly discovered library never delays a frozen delivery. If it is genuinely
better, it goes to the next version's queue — not into today's shipment. Evaluate
its license and maintenance before adopting it (see [`ip-guardrail.md`](ip-guardrail.md)
for the public/private and license considerations).

## Examples

| Proposal | ROI verdict |
|---|---|
| Swap a working, tested driver for a trendier one, mid-release | **Reject** — no gain, adds risk. |
| Add a dependency that removes a confirmed field-failure mode | **Accept** — eliminates critical risk. |
| Rewrite a module "for cleanliness" with no measured benefit | **Backlog** — ship the minimum robust fix now. |
| Add a library that cuts BOM cost with the same robustness | **Accept** — measured cost reduction. |

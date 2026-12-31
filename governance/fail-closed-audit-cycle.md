# The Fail-Closed Audit Cycle

Every working round follows the same loop. It exists to stop two failure modes:
re-deciding things already settled, and declaring success without evidence.

```
   OBSERVE  ->  ANALYZE  ->  DECIDE / ALIGN / (REPROGRAM)  ->  ONE MINIMUM ACTION
   (read)       (scope)      (skeptical review)                (ship exactly one)
      ^                                                                |
      +----------------------------------------------------------------+
```

## 1. Observe (read-only)

Audit the **real** state on disk, in version control, and in CI against what was
already decided. Do not reopen a closed decision as if it were a new discovery.
No edits in this phase.

## 2. Analyze (closed scope)

Cross-check what the project **already has** against consolidated references, only
to locate **real gaps** — never to reinvent what already works.

- **Hardware:** field robustness (vibration, surge, temperature, ingress rating,
  derating and thermals at *real* current, elimination of single points of failure
  at connectors and seals) — using common industry practice and semiconductor app
  notes, never a single vendor's proprietary solution.
- **Firmware:** field resilience — OTA with rollback, secure boot, and a watchdog
  that survives loss of a bus, a failed sensor, and no connectivity.
- **Software / UI:** the anti-freeze pattern (never update a widget directly inside
  a bus/IO callback; use a queue + timed refresh + a row cap) and dynamic diagnostics
  for enabled components only.

Record **only** divergences that carry real field risk.

## 3. Decide / Align / Reprogram (skeptical reviewer)

- **Decide:** name concrete risks and real violations. Never approve or praise
  without running the project's tests, linters and real audit.
- **Align:** validate against the *current* architecture, not a superseded one.
- **Reprogram:** change course only if the audit finds a real blocker to
  fabrication, safety or field use.

## 4. One Minimum Applicable Action

Close the round with **exactly one** action that is executable today. Not a generic
list of future improvements — one concrete, shippable step. Everything else goes to
a backlog.

## Evidence rules

- A verdict of "ready to fabricate / release" comes from the **real gates**
  (DRC/LVS/fabrication checks, test suites, simulations), never from a convenience
  wrapper script that only re-states inputs.
- If a gate cannot evaluate something (no routed copper yet, no BOM yet), it reports
  **"blind spot / unevaluable"**, which is a fail-closed state — not a pass.
- "Unconnected because not routed yet" is an expected *pre-routing* state, reported
  honestly, and must never be dressed up as a passing result.

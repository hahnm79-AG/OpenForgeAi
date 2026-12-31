# Anti-Freeze Software & the UI↔Hardware Contract

A standard for the software layer — typically a UI, HMI, or host tool that talks to
a device — so that an AI agent cannot ship something that freezes or misreports.
Tool-neutral; examples assume a desktop/embedded GUI talking to a serial/bus device.

## The anti-freeze pattern (mandatory)

**Never update a widget or redraw a screen directly inside an I/O or bus callback.**
A high-rate bus will flood the UI thread and freeze the app.

```
  bus/IO callback  ->  push to a bounded queue  (fast, non-blocking)
       (any rate)
  timer tick (e.g. 10-30 Hz)  ->  drain queue, coalesce, update UI once
```

Rules:
1. Callbacks only enqueue; they never draw.
2. A **timed refresh** drains the queue and updates the UI at a human rate.
3. Cap the backlog (a **row/line limit**) so a burst cannot grow memory without
   bound; drop or summarize the overflow.

## UI↔Hardware contract

Define a single, versioned contract between the UI and the device so neither side
guesses:

- A machine-readable map of every variable/endpoint the UI reads or writes
  (id, type, range, units, read/write direction).
- One source of truth for it, shared by firmware and UI (generated, not hand-copied
  on both sides).
- The UI renders and controls **only** what the contract declares.

## Dynamic diagnostics

- Show diagnostics for **enabled components only** — do not display or alarm on
  hardware that is not populated or not configured.
- Derive the active set from the contract/config at runtime, so the same UI adapts
  to different device builds without code forks.

## Theming / assets

- Keep a **single** theme/spec source. Do not fork a duplicate theme just for a
  simulator or a demo — it drifts from the real product.

## Verification

- Bench the UI against a device (or a simulator that replays real traffic) at the
  real bus rate and confirm it does not freeze, leak, or misreport.
- "It launched" is not a pass; a timed soak at rate is.

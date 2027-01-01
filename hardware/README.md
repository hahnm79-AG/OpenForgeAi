# Hardware as Code

A reproducible flow for designing PCBs with an AI agent, where the **source of
truth is a script**, not a mouse. Tool-neutral in spirit; the examples assume a
modern open EDA suite with a command-line interface (e.g. KiCad 10 `kicad-cli`).

## Principle: the board is generated, not hand-drawn

1. **Schematic / netlist as code.** Describe the circuit in a programmatic EDA
   library (netlist-as-code). The generator emits a netlist and an LVS reference,
   deterministically, from source. Re-running it reproduces the same electrical
   intent byte-for-byte.
2. **Deterministic physical base.** A placement/outline/keepout/plane script emits
   a **base** board: board outline, mounting holes, connector/IC placement by
   zones, copper planes, isolation keepouts, and the design-rule file. This base is
   100% reproducible and committed to version control.
3. **Signal routing stays human/interactive** in the EDA tool, reviewed against the
   gates below. **No blind autorouting** is promoted into the design.

## Why "no blind autorouting"

An autorouter that nobody reviews produces copper that passes connectivity but
fails EMC, thermal, and manufacturability in ways a DRC alone will not catch. The
flow treats autorouter output as a *suggestion to review*, never as a result to
ship. If a router cannot be reviewed trace-by-trace, it does not enter the board.

## Fabrication gates (fail-closed)

Run a fixed battery of gates and treat any un-evaluable gate as **not passing**:

| Gate | Checks |
|---|---|
| ERC / DRC / parity | Electrical-rule and design-rule violations; netlist↔layout parity (LVS). |
| Netlist lint | Topology sanity (termination, pull-ups, decoupling presence). |
| DFx / yield | Mechanical/assembly manufacturability. |
| Physics / current | Trace width vs real current (IPC-2152 style), plane awareness. |
| EMC / ESD / isolation | Protection-device stub length, creepage/clearance, isolation keepouts. |
| Derating / PVT | Part derating across process-voltage-temperature corners. |
| SPICE / PVT | Simulated rails/margins across corners. |
| CAM / LVS | Fabrication-output integrity and final layout-vs-schematic parity. |

**Verdict rules**
- "Ready to fabricate" comes only from the real gate battery — never from a
  convenience wrapper that merely restates inputs.
- A gate that inspects **zero** routed items on a board that *has* components must
  report a **blind spot**, not "0 violations = pass".
- Parsers must track the exact syntax of your EDA tool's current version. A parser
  that silently reads zero nets will silently pass every physics gate — guard
  against it with a parser regression test.

## 3D models and enclosure / case guide

- **Placeholder vs real 3D.** A generated bounding-box solid (few faces, no curved
  surfaces, a "bounding solid" description) is fine for coarse collision/height
  checks but is **not** a real manufacturer model. Verify it before trusting any
  fit or render: count geometric entities (real models have curved surfaces and
  many faces; a box has six).
- **Download real models** from the manufacturer for mechanically critical parts:
  field/sealed connectors (they define panel cutouts and harness mating), relays,
  fuse holders, bus studs, tall magnetics, and modules whose height matters.
- **Standard IC/SMD packages** can point to the real models already shipped in your
  EDA tool's library instead of custom downloads.
- **Enclosure / case:** design to the real Z-clearance from the verified 3D stack;
  keep cable entries sealed (glands) and bench a watertight/ingress check before
  calling an enclosure "rated".

## External tool integrations

Assisted routing and other external tools plug in as **reviewed stages**, never as
the authority. They are separate programs you install yourself; none of their code
lives here. See [`integrations/`](integrations/):

- [`integrations/kelvin-mcp/`](integrations/kelvin-mcp/) — driving the third-party
  [Kelvin](https://github.com/hridaya423/kelvin) autorouter (GPL-3.0, **external use
  only**) as an MCP server in the Hybrid Fail-Closed flow: deterministic base →
  assisted group routing → manual last-mile (dense nets / differential pairs) →
  mandatory final audit. Includes bench-proven pitfalls and upstream improvement
  drafts.

## Field robustness checklist (vendor-neutral)

- Vibration, surge and temperature per a recognized environmental standard.
- Derating and thermals computed at **real** current, not nameplate.
- No single point of failure at connectors and seals.
- Protection (TVS/ESD) placed at the connector with a short stub; isolation
  barriers with correct creepage/clearance and a keepout "moat".

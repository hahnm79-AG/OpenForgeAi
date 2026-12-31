# Worked Example (fictional): "ExampleCorp SmartLamp"

A fully **fictional** walkthrough showing the OpenForgeAi cycle end to end. Every
name, part and number here is invented for teaching. It resembles no real product.

## The fictional brief

ExampleCorp wants a small desk lamp controller:
- A generic 32-bit MCU dev module.
- One ambient-light sensor (I²C) and one momentary button.
- One PWM output driving an LED channel through a low-side driver.
- USB-C power in, a 3.3 V regulator, and a physical watchdog IC.
- A tiny desktop UI over USB-serial to set brightness and read the light level.

## Round 1 — Observe
Read-only: there is nothing yet but the brief. State = greenfield. No decisions to
reopen.

## Round 1 — Analyze (find real gaps)
- Hardware gap: the LED driver has no flyback/clamp; PWM node needs a gate resistor.
- Firmware gap: brightness loop must not block on serial; watchdog must be serviced.
- Software gap: UI must not redraw inside the serial read callback.

## Round 1 — Decide / Align
Skeptical review accepts the brief, names the three gaps as acceptance criteria,
and aligns on a single-board architecture (MCU + sensor + one PWM channel).

## Round 1 — One Minimum Action
Write the netlist-as-code generator for the power input + MCU + regulator only
(not the LED stage yet) and run ERC. **Ship exactly that.**

```text
# pseudo netlist-as-code (illustrative, not a real library)
usb_c      = Connector("USB_C_2P")
reg_3v3    = Regulator("LDO_3V3", vin=5V, vout=3.3V)
mcu        = Module("MCU_DEVKIT")
wdog       = Supervisor("EXT_WATCHDOG", wdi=mcu.gpioA, reset=mcu.nrst)
usb_c.vbus  -> reg_3v3.vin
reg_3v3.vout -> mcu.v3v3
emit_netlist("smartlamp.net"); emit_lvs_ref("smartlamp.lvs.json")
```

Gate result (honest): ERC 0 errors; DRC **not run** (no layout yet) → reported as
*unevaluable*, i.e. not a pass. Correct fail-closed state.

## Round 2 — One Minimum Action
Add the LED stage (driver + gate resistor + clamp), regenerate, re-run ERC, and
generate the **deterministic base** (outline, mounting holes, placement by zones,
ground plane, the design-rule file). Promote `smartlamp.kicad_pcb` and
`smartlamp.net` to version control. Signal routing is left for interactive review;
**no autorouter is promoted**.

Gate battery (honest): ERC 0 / LVS parity 0 mismatches / DRC errors 0 /
DRC unconnected = N (not routed yet) → verdict **NO-GO**, because unrouted is not
shippable, and that is stated plainly rather than hidden.

## Round 3 — Firmware minimum action
Native SIL build of the brightness state machine with a test that proves the loop
never blocks and the watchdog service cadence holds under a stalled serial link.
CI green = SIL pass; HIL still pending on the bench, so the feature is **not** done.

## Takeaways
- Each round shipped exactly one thing and reported an honest verdict.
- "Unevaluable" and "unrouted" were surfaced, never dressed up.
- Nothing proprietary appears — because there is nothing proprietary to begin with.

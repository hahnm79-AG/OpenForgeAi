# Fail-Safe Firmware

A standard for embedded firmware written or reviewed by an AI agent, aimed at
devices that must not fail silently in the field. Tool-neutral; examples assume a
modern 32-bit MCU and a C11 / embedded-C++ toolchain.

## Coding standard (safety-critical flavor)

Follow a "power of ten"-style rule set for critical loops:

- No dynamic allocation (`malloc`/`new`) or heap-growing string types inside the
  main loop or ISRs.
- No blocking I/O (serial prints, flash/NVS writes) inside an interrupt context.
- Respect the MCU's pin constraints (e.g. input-only pins must never be configured
  as outputs; strapping pins must boot to a safe level).
- Bounded loops, checked return values, small functions, assertions on invariants.
- Never block the control loop on connectivity.

## Physical watchdog (not just the internal one)

- Use an **external** watchdog/supervisor IC that the MCU must service, so a hung
  CPU is reset even if the internal watchdog is misconfigured.
- Drive a hardware **enable/fail-safe** line from a known-good condition
  (watchdog OK **AND** a safety signal), so loss of either forces a safe state.
- Define the safe state for every actuator (de-energized, output disabled).

## Field resilience

- **OTA with rollback:** an update that fails to confirm health reverts to the last
  known-good image automatically.
- **Secure boot:** verify image authenticity before running it.
- **Degraded modes:** keep operating safely under loss of a bus, a failed sensor,
  or no connectivity — never wedge the whole device on one missing input.

## Bench and SIL/HIL

- **SIL (software-in-the-loop):** a native/host build of the logic with a test
  suite that runs in CI, with no hardware attached.
- **HIL (hardware-in-the-loop):** a bench rig that exercises the firmware against
  real or simulated I/O, including fault injection (pull a sensor, drop the bus).
- A feature is not "done" until its SIL test passes in CI **and** its HIL behavior
  is observed on the bench. A convenience script that compiles is not a pass.

## Bus / diagnostic safety (when a device talks to a field bus)

- Treat an external field bus as **read-only / diagnostic** unless a write is
  explicitly authorized and captured first.
- Never perform tuning, third-party firmware flashing, or security-handshake
  sequences on a bus without confirmed authorization.
- Gate every transmit behind an explicit enable flag and an always-available stop.

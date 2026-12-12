# Chrononaut OS Architecture

## Purpose and status

Chrononaut OS is a conceptual Dark Tower OS (DTOS) profile for a fictional
time-travel machine. Version 0.1 is a DTL boot-screen and deterministic mission
demo, not a hardware operating system. The current DTL CLI only executes
literal `print` statements, so this release has no input, persistent journal,
device drivers, or control path.

**Safety boundary:** this project does not enable, control, or validate any
physical machine. Displayed checks and mission events are fabricated demo
values. Hardware authorization is unavailable by design.

## Proposed service layers

1. **DTOS microkernel:** process isolation, memory management, scheduling, and
   capability-checked IPC.
2. **Temporal device service:** a future, isolated adapter for a fully
   specified simulator interface. No such adapter exists in this project.
3. **Mission service:** validates a proposed destination, records operator
   intent, and manages a mission state machine.
4. **Safety monitor:** independent interlocks, immutable audit records, and a
   fail-closed authorization boundary.
5. **Chrononaut shell:** status, mission planning, diagnostics, and journal UI.

## Mission lifecycle (design)

`STANDBY -> PLAN_REVIEW -> PREFLIGHT -> AUTHORIZED -> SIMULATING -> RETURNED`

Any failed preflight, lost return-anchor signal, invalid mission, or revoked
authorization must transition to `ABORTED` or `SAFE_HALT`. The demo never enters
`AUTHORIZED`; its displayed lifecycle is illustrative only.

Before any future hardware integration is considered, the project needs a
verifiable device specification, threat model, independent safety review,
hardware-in-the-loop test plan, and a runtime with explicit capability
boundaries. Until then, all mission execution must remain simulation-only.

## DTL implementation roadmap

- Replace the fixed output with input and structured control flow when these
  features are supported by the DTL runtime.
- Add a pure mission-planning module with validation tests.
- Add a simulator service and deterministic virtual clock.
- Add signed capability manifests and append-only mission journals.
- Keep any future physical interface absent or disabled by default; never treat
  simulated interlock output as real authorization.

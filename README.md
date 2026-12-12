# Dark Tower Chrononaut OS

A Dark Tower Language (DTL) prototype for the operating console of a fictional
time-travel machine. It boots a text-mode temporal operations dashboard with a
sample mission and safety interlocks.

> **Simulation only.** This project is a software demonstration. It cannot
> control hardware, alter time, or verify real-world safety. Do not connect it
> to machinery.

## Run

The current DTL toolchain is hosted in the
[Dark Tower language repository](https://github.com/jcampbell1870/dark-tower).
Clone that repository, then run this project's source with its CLI:

```bash
bash /path/to/dark-tower/dt run src/main.dt
```

The language prototype currently executes `print` statements only. Accordingly,
this release is a deterministic boot-screen/demo rather than an interactive
kernel; the planned operator controls and hardware services are documented in
[`docs/architecture.md`](docs/architecture.md).

## Project layout

- `src/main.dt` — DTL boot screen and sample temporal mission simulation
- `DarkTower.toml` — DTL package manifest
- `docs/architecture.md` — OS layers, safety model, and implementation roadmap

## Demo

The program reports a simulated boot, mission parameters, interlock checks, and
a simulated return to the present. The display explicitly marks all readings
as simulated; no time-travel or hardware operation occurs.

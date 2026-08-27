# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Klipper/Moonraker firmware configuration for "Utopia Planetia," a Voron 2.4 350mm CoreXY 3D printer (LDO Rev D kit). There is no build, lint, or test tooling — this is declarative INI-style config (`.cfg`) consumed directly by Klipper, plus Moonraker/Mainsail/KlipperScreen/crowsnest configs for the host-side services. "Testing" a change means restarting Klipper and observing behavior on the printer (or via `TEST_SPEED`, `PREFLIGHT_CHECK`, etc. — see below), not running a test suite.

## Hardware reference

- **Machine:** Voron Design 2.4 r2, 350mm build, LDO Rev D kit (Leviathan V1.1 board + Nitehawk-SB toolboard). BOM: https://docs.ldomotors.com/en/voron/voron2/350_BOM/Rev_D
- **Kinematics:** CoreXY, `max_velocity: 600`, `max_accel: 4960`, `max_z_velocity: 30`, `max_z_accel: 350` (`configs/main_printer.cfg`)
- **MCUs:** primary `stm32h743xx` (Leviathan board), secondary `nhk` = `rp2040` (Nitehawk-SB toolboard). Serial paths are pinned by `/dev/serial/by-id/...` in `configs/main_printer.cfg` — resolve via `ls -l /dev/serial/by-id/` if a board is swapped.
- **Steppers:** X/Y are LDO-42STH48-2004MAH motors, direct belt-driven (no `gear_ratio`), on TMC5160 drivers (SPI, `spi4`, `sense_resistor: 0.075`). Z0-Z3 are LDO-42STH48-2004AC motors on TMC2209 drivers (UART, `sense_resistor: 0.110`) through an 80:16 planetary gearbox (`gear_ratio: 80:16` in `configs/steppers.cfg`) — different driver family and current-sense wiring from X/Y, not just different tuning. Extruder is a Bondtech CW2 (see below) on its own driver.
- **Extruder:** Bondtech CW2 (Clockwork 2) with a 50:10 gear ratio, Revo HF hotend.
- **Probe:** KlickyNG dockable inductive probe wired to the Nitehawk toolboard (`nhk:gpio10`); used only for QGL/bed mesh, not for Z homing (see Klicky macros below).
- **Accelerometer:** ADXL345 on the Nitehawk toolboard, used by `resonance_tester`/`shaketune`.
- **Bed:** 350x350, PID-tuned (values live in the `SAVE_CONFIG` block, not in source `.cfg` files — see below).

## Accessing the live printer

The printer host is reachable on the LAN at `10.10.2.151` (user `cbowles`) — SSH (deploying config changes, checking `klippy.log`) and Mainsail over HTTP (web UI, live status, running macros/gcode). This repo is just the config source; changes here aren't live until deployed to and picked up by the running Klippy instance on that host.

On the host, this repo is checked out at `~/printer_data/config` (a real git clone, same `origin`) — that's what Klipper actually reads. Klipper, Moonraker, Mainsail, KlipperScreen, crowsnest, mobileraker_companion, klippain_shaketune, and klipper_z_calibration each live in their own `~/<component>` dir with a matching `~/<component>-env` Python venv (standard KIAUH layout). Plugin/component installs and updates are managed via [KIAUH](https://github.com/dw-0/kiauh) (`~/kiauh` on the host), not by hand — use it rather than manually cloning/installing a new Klipper plugin.

**Workflow preference:** given the experimental, test-in-prod nature of tuning a physical machine, work on a feature branch and check that branch out on the printer host itself (its config dir is a git checkout of this repo) rather than merging to `master` first. Only merge to `master` once the change has been validated live on the printer.

**Safety note:** always check the printer's current state (e.g. `curl "http://10.10.2.151/printer/objects/query?print_stats=state"`) before deploying a config change or issuing `firmware_restart` — never reload Klipper or push a live config change while a print is in progress.

## Repo structure

- `printer.cfg` — top-level entry point. Just three `[include]` directives (`mainsail.cfg`, `macros/*.cfg`, `configs/*.cfg`) followed by Klipper's auto-generated `SAVE_CONFIG` block.
- `configs/` — one `.cfg` per subsystem (steppers, extruder, heater_bed, probe, homing_and_gantry, bed_mesh, resonance, fans, leds_*, displays, thermistors, filament_sensor, z_calibrate, nozzle_scrub, klicky-variables, misc, main_printer). Section names inside each file are what Klipper actually keys on — file boundaries are purely organizational.
- `macros/` — G-code macros: `PRINT_START.cfg`/`PRINT_END.cfg` (slicer-invoked print lifecycle), `G32.cfg` (homing + QGL), `klicky-macros.cfg`/`klicky-quad-gantry-level.cfg`/`klicky-bed-mesh-calibrate.cfg` (dockable probe attach/dock + QGL/mesh wrappers), `PREFLIGHT_CHECK.cfg` (pre-print self-test, e.g. part-fan tachometer check), `TEST_SPEED.cfg` (X/Y speed and skipped-step testing), `cancel_print.cfg`, `sb_leds.cfg` (Stealthburner status LEDs), `spoolman.cfg`, `stock.cfg`.
- `moonraker.conf` — Moonraker API server config: `update_manager` entries for every managed component (Klipper, Mainsail, mainsail-config, crowsnest, klipper_z_calibration, mobileraker_companion, Klippain-ShakeTune), plus `[spoolman]` pointing at an external Spoolman instance.
- `mainsail.cfg` — symlink to `~/mainsail-config/mainsail.cfg` (managed by the separate `mainsail-config` git repo, not this one).
- `mobileraker.conf`, `KlipperScreen.conf`, `crowsnest.conf` — companion service configs (push notifications, touchscreen UI, webcam streaming).

## Config-editing conventions specific to this repo

- **Includes are load-order-sensitive for later-wins overrides**, but Klipper does *not* allow duplicate keys within the same section in the same file — `configparser` (strict mode) raises on that. When editing a section, check the whole file for a pre-existing key of the same name before adding one.
- **The `SAVE_CONFIG` block at the bottom of `printer.cfg` is authoritative and auto-generated** by Klipper's `SAVE_CONFIG` gcode (e.g. after `PID_CALIBRATE`, `BED_MESH_CALIBRATE`, `Z_ENDSTOP_CALIBRATE`). It overrides commented-out or absent values in the source `.cfg` files above it — e.g. PID values are commented out in `heater_bed`/`extruder` sections on purpose because the real values live in `SAVE_CONFIG`. Never hand-edit below the `#*# <---------------------- SAVE_CONFIG ---------------------->` marker; regenerate via the corresponding calibration macro instead.
- **Klicky probe homing**: `homing_override` in `macros/klicky-macros.cfg` supersedes the commented-out `safe_z_home` block in `configs/homing_and_gantry.cfg`. That's intentional — the probe must be attached via `ATTACH_PROBE_LOCK` before any Z-touching macro (QGL, bed mesh, Z calibrate) and docked via `DOCK_PROBE_UNLOCK` after; `PRINT_START` brackets the whole QGL→Z-cal→mesh sequence with a single attach/dock pair rather than re-attaching per step. Preserve that pairing in any macro that touches Z.
- **250/300/350mm variants**: several files (`steppers.cfg`, `resonance.cfg`, etc.) carry commented-out alternates for the 250mm/300mm builds inherited from the upstream LDO/Voron template. This machine is the 350mm variant — leave the smaller-build blocks commented unless explicitly asked to change build size.
- Files under `configs/` still contain original LDO/Voron template comment banners (`## *** THINGS TO CHANGE/CHECK: ***`) — useful as a checklist of what's been customized vs. left stock, not necessarily accurate about current state.

## Known trade-offs & open work

A few things that look like unfinished config are deliberate "good enough" choices favoring a fast `PRINT_START` over per-print precision — don't propose "fixing" these back without being asked:

- **`configs/bed_mesh.cfg` `probe_count: 5,5`** — intentionally reduced from 7,7 (which is what the stale saved `SAVE_CONFIG` mesh profile in `printer.cfg` still reflects) because a denser mesh is too slow to run before every print. Future idea (not yet started, needs scoping before picking up): trend bed mesh history over time and derive a preloadable/cached mesh good enough for most prints instead of recalibrating every time.
- **`PRINT_START.cfg` heatsoak branch** — the `TEMPERATURE_WAIT SENSOR="temperature_sensor chamber"` line is intentionally commented out, again for print-start speed.
- **Filament runout sensor** commented out in `configs/filament_sensor.cfg` — hardware isn't installed yet, not merely disabled.

Genuinely open items (unlike the above, these do need work — just not started yet):

- **`pressure_advance`** is commented out in `configs/extruder.cfg` (effectively PA=0) and needs a `PRESSURE_ADVANCE_CALIBRATE` pass.
- **TMC current tuning / X-Y skipped steps** — all steppers (X, Y, Z0-Z3) sit at `run_current: 0.8` in `configs/steppers.cfg`; for X/Y that's 40% of the 2.0A-rated LDO-42STH48-2004MAH against `max_accel: 4960`, below the ~65–80% Ellis' Print Tuning Guide recommends for TMC5160, and a suspected cause of observed X/Y skipped steps. This is a standalone project the user will pick up separately — don't start it unprompted or bundle it into unrelated changes. When it does happen, the validation loop is: raise `run_current` in small increments, restart Klipper, run `TEST_SPEED` (`macros/TEST_SPEED.cfg`) and check `GET_POSITION` MCU stepper counts for drift, and monitor motor case temp (target <80°C) — if motors get hot before skipping stops, suspect mechanical causes (belt tension, binding, resonance) rather than continuing to raise current. `klipper_tmc_autotune` (https://github.com/andrewmcgr/klipper_tmc_autotune) is worth evaluating once `run_current` is dialed in, but doesn't choose `run_current` itself.

# Plasma Donut — Pico 2 firmware

C firmware (Raspberry Pi Pico SDK 2.3.1) for the Plasma Donut control board (UVA ECE capstone,
Fall 2026). A Raspberry Pi Pico 2 reads board temperatures, coil supply
voltages and the A/B phase signal, and shows them on a 128x64 ST7565R LCD.
**The firmware only monitors — it never controls the HV side.**

## Status (Milestone 2 target: about Nov 19, 2026)

Working and confirmed on the Rev A board (results in `docs/BRINGUP.md`):
Pico alive, buttons, LCD, backlight dimmer, MCP3208 and Pico ADC readings.
Written and host-tested, not yet confirmed on the board: thermistor conversion (the NTCs weren't plugged in yet).

**Not written yet:** the frequency counter on GPIO22, phase readout and zero-phase calibration, the five UI pages, the 2 Hz CSV log, the main loop with watchdog, and calibration storage in flash. The plan for each is in `CLAUDE.md`. Until `src/main.c` exists, the firmware is the bring-up programs in `tests/hw/`.

## Layout

| Path | What it is |
|---|---|
| `src/` | Firmware: `config/` (pins, limits), `drivers/` (MCP3208, Pico ADC, LCD), `sensors/` (unit conversions), `ui/` (text and graphics, buttons, backlight) |
| `tests/host/` | Tests that run on the host computer with plain `cc`: `make -C tests/host` |
| `tests/hw/` | One small program per bring-up step, each built as its own UF2 |
| `tools/` | `cal_thermistors.py`: calibrate the four thermistors against a thermal camera |
| `PINMAP.md` | GPIO → net → function, from the KiCad netlist |
| `CLAUDE.md` | Firmware brief: architecture, conversion math, bring-up sequence |
| `FIXES.md` | Firmware side of the known board issues |
| `docs/ISSUES.md` | Known board issues the firmware works around (`ISSUES #n` in code) |
| `docs/REWORK.md` | Optional hardware bodges (the firmware flag for the f_A/f_B bodge isn't written yet) |
| `docs/design-requirements.md` | Design requirements (`DC-xx` in code) |
| `docs/BRINGUP.md` | Bench results for each bring-up step |
| `docs/RULES.md` | Claim-tag rules: `(part p.N)`, `[netlist]`, `[calc]`, `[web]`, `[assumed]` |
| `docs/parts/` | Datasheet notes + `specs.csv` for the parts the firmware talks to |
| `hardware/` | V2 board material: every datasheet PDF with a full-text `.md` beside it (`hardware/datasheets/INDEX.md`), and the Rev A KiCad files, gerbers and BOMs once imported (`hardware/README.md`) |

The source of truth for pins is the KiCad schematic. Until it's imported into
`hardware/rev-a/kicad/` with `hardware/import_from_mac.sh`, it lives on OneDrive
(`CAPSTONE/Microcontroller-PCB/`). The datasheet PDFs that `(part p.N)`
citations point to are in `hardware/datasheets/`.

## Build

```bash
make -C tests/host                        # host tests, no board needed

export PICO_SDK_PATH=~/pico/pico-sdk      # SDK 2.3.1
cmake -B build -DPICO_BOARD=pico2
cmake --build build                       # one build/<program>.uf2 per tests/hw program
# hold BOOTSEL, plug in the Pico 2, copy the .uf2 to the drive that appears
```

# src/

Firmware for the Pico 2 (RP2350), in C with the Pico SDK 2.3.1 (`~/pico/pico-sdk`).

| Folder | What is in it | Needs the SDK? |
|---|---|---|
| `config/` | `pins.h` (every GPIO, from `../PINMAP.md`) and `config.h` (limits and calibration numbers) | no |
| `drivers/` | MCP3208 (SPI ADC), Pico internal ADC, ST7565R LCD | yes |
| `sensors/` | `convert.c`: ADC codes to volts, degrees and phase | no, so `tests/host/` runs it on the Mac |
| `ui/` | `gfx.c` (framebuffer and text), `buttons.c` (debounce, short/long press), `backlight.c` | `gfx` and `buttons` no; `backlight` yes |

**Not written yet:** `main.c` (the cooperative main loop, UI pages, CSV log, watchdog), `drivers/freq.c` (FC0 frequency counter on GPIO22), `config/cal.c` (calibration saved to flash). The plan for each is in `../CLAUDE.md`.

Until `main.c` exists, the firmware is the bring-up programs in `../tests/hw/`.

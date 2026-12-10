# tests/

- `host/`: pure-C tests that compile with the Mac's `cc` and need no board. Run `make -C tests/host`. They cover `src/sensors/convert.c`, the MCP3208 frame helpers, `src/ui/gfx.c` and the button state machine.
- `hw/`: one small program per bring-up step in `../CLAUDE.md`, each built as its own UF2 (`../CMakeLists.txt`) and confirmed on the board before the next. Results are in `../docs/BRINGUP.md`.

| Program | Step |
|---|---|
| `step1_pico` | Pico alive: LED blink, clock, VSYS, chip temperature |
| `step2_buttons` | button presses on the LCD and USB serial |
| `step3_lcd` | LCD init, contrast, test patterns |
| `step4_backlight` | backlight dimmer on the two buttons |
| `step5_mcp3208` | all 8 MCP3208 channels as raw codes |
| `step6a_picoadc` | VDD taps against a multimeter |
| `step6b_temps` | thermistors in degrees C |
| `adc_live` | every reading on the LCD; `../tools/cal_thermistors.py` reads its serial log |

Steps 7 (frequency counter) and 8 (phase) wait on firmware that isn't written yet.

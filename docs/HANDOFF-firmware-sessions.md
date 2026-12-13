# Handoff: firmware work done outside this repo

This file collects what other Claude sessions did on the Rev A control board that is **not yet in this repository**. It was assembled on 2026-12-13 from the transcript summary of the bench-side session (Mac checkout, branch `firmware/rev-a-bringup`, HEAD `198729e`). Nothing here has been re-run from the cloud, so treat every number as a bench report, not a verified result.

Claim tags follow `docs/RULES.md`. Items marked **[unverified]** were not confirmed against a known reference.

## 1. Code that exists only in the bench checkout (uncommitted)

| File | What it is | Status |
|---|---|---|
| `tests/hw/step7_freq_probe.c` | Frequency probe for the oscillator tap on GPIO22. GPIO22 is an even pin, so it is routed to **GPIN1 → FC0** (rp2350 p.19, p.476) instead of the PWM edge counter (rp2350 p.980). 32 ms gate, reading in kHz plus a 1/32 kHz fraction, so one step is $\frac{1000\,\text{Hz}}{32} = 31.25\,\text{Hz}$. Below 1 kHz it prints "no signal" and the pin level. | Confirmed on the bench with a generator, see section 2 |
| `tests/hw/adc_live.c` (changed) | The LCD's spare-channel line now shows phase in degrees and volts (`Ph %5.1fd %5.3fV`, with $\phi_0 = 0$). | Reads 0 counts; **[unverified]**, see section 2 |
| `CMakeLists.txt` (changed) | Adds `add_hw_test(step7_freq_probe ${DONUT_LCD})`. | |
| `docs/BRINGUP.md` (changed) | A 2026-12-10 section on the quartz test. | |

To bring these in: commit them in the bench checkout, then merge or rebase onto `origin/main` (the cloud work is already on `main`, so expect `CMakeLists.txt` and `docs/BRINGUP.md` to need a manual merge). An untracked `AGENTS.md` in that checkout belongs to another tool and should not be committed.

## 2. Bench results since the last `docs/BRINGUP.md` update

- **Oscillator tap (GPIO22), pass.** With nothing connected the probe reads 0 Hz and the pin is low. With a signal generator at about 13 MHz it reads 12 999 750 to 12 999 781 Hz and shows "OSC OK". The `clk_sys` check read 150 000.0 kHz. The signal has to go on the **right-hand screw of J9**; the round pad is not the input. Not yet tested: 13.56 MHz exactly and the edges of the ±5 % window.
- **ADC sanity checks, pass.** Open MCP3208 inputs read about 4087, grounded inputs about 0, and repeat readings agree within 1 LSB.
- **Phase (MCP3208 CH6), not verified.** It reads 0.0 counts (0°), which cannot tell "no signal" from "in phase". The squarers need about 17 to 47 V peak at J16/J17 as built (see `docs/REWORK.md` step D), so a bench generator cannot drive them directly.
- **Coil VDD taps, not verified.** They have never been checked against a known voltage. With nothing connected they read about 0.06 V.
- **Thermistor (MOS A).** Raw readings of 19.9 kΩ (8.2 °C) and 17.0 kΩ (11.9 °C) against a thermal camera at 36 °C. Adding a 10 kΩ series term gives 25.3 °C and 34.5 °C. The 10 kΩ was fitted from the camera points, and its value on the oscillator board is unconfirmed, so this is **not** independent verification. MOS B and both coil thermistors are untested.
- **UI, pass.** One count per tap, long press at 0.8 s, LCD legible, backlight up to 75 %.
- **Supply, partial.** Only VSYS self-reading (4.59 to 4.68 V). No multimeter, current or scope measurement is recorded.
- **Local demo.** A video-to-LCD demo ran (6 572 frames in 219.1 s at 30 fps, 0 skipped). Its frames are copyrighted material: they stay local and are never added to this repo. The demo code was removed from the repo on purpose.

## 3. Findings about the other boards

These came from reading their design files and a datasheet, not from a physical board.

- **Spark board, D1:** the schematic symbol is drawn backwards (anode on the U1 output, cathode on ground). The silkscreen band is on the OUT side, which is correct.
- **Spark board, T2** (Excelitas ZS 1052-S HT(H), rev 09): the real pin spacing is 5.0 mm (pins 1 to 2) and 6.1 mm (pins 3 to 4), but the footprint pads are 1.8 mm apart. The pins miss the pads by about 0.5 and 1.1 mm and would rest on solder mask over ground copper, with pin 4 at 9 kV or more. **Tell the spark-board owner.**
- **Spark gerbers vs KiCad:** copper, mask, outline and drills are identical. The front silkscreen in the gerber zip has 74 extra lines that were not traced.
- **Pickup coils:** coil A/B frequencies have no path to the ADC or a GPIO on Rev A (CH4/CH5 are undriven), so the only coil measurement is phase.

## 4. Standing rules from the bench sessions

- The Rev A KiCad files are read-only. KiCad must be closed before any edit, and a backup is made before every edit.
- Rule changes in `board_rules.py` need the board owner's approval.
- Nothing is emailed or posted on anyone's behalf without direct approval.
- Admin folders (`_Organization/`, `Parts Orders/`, `Meeting Notes/`, `For Upload/`) are private and are never copied into this repo.
- Assembler paperwork stays standard only.
- The firmware only monitors: no GPIO may drive the HV boards.
- Do not push to `main` or open a PR without approval.

## 5. Where the rest lives

- **Board graphics** (schematic and PCB renders for both boards, made with `kicad-cli` 10.0.6): `CAPSTONE/PCB Graphics/` and `CAPSTONE/PCB Graphics/Spark Board/` on the Mac. Originals were copied, not modified.
- **Tools used for the PCB** (as reported): KiCad 10, ngspice, Freerouting 2.1.0, `kicad-cli`, a Python flag checker, Claude Code.
- **Toolchain note:** the Arm GNU toolchain on the Mac was unpacked into a temporary folder. The permanent fix is `brew reinstall --cask gcc-arm-embedded`, which needs an admin password. Build line used: `PICO_SDK_PATH=~/pico/pico-sdk PICO_TOOLCHAIN_PATH=<toolchain> cmake -B build -DPICO_BOARD=pico2 && cmake --build build -j8`, flash with `picotool load -f -x build/<program>.uf2`.
- **Purchase orders:** a spreadsheet of cost per person (66 line items, $1,737.06) was built by another session. It lives with the private order files and is not in this repo.
- **Full bench-session transcript:** `~/.claude/projects/-Users-<user>-plasma-donut/51e300e9-8d00-4054-ba15-ef21a611bca7.jsonl` on the Mac.

## 6. Still open

- Phase test once J16/J17 are driven, and a VDD tap check against a known voltage.
- 13.56 MHz and window-edge tests for the frequency counter.
- MOS B and coil thermistors; the series resistor value on the oscillator board.
- `freq.c`, phase and zero-phase calibration, the five UI pages, the CSV log, `main.c` with watchdog, and flash calibration are still unwritten in the repo (the probe above is the starting point for `freq.c`).

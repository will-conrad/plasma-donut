# sensors/

`convert.c`: raw ADC codes to real units, with fault detection. **Plain C with no SDK headers**, so `tests/host/` compiles it on the Mac.

- Thermistors: Beta model, series-resistance and per-sensor calibration, open and short detection (`../../docs/parts/ntcs0603e3.md`)
- Coil supply voltage from the 100k/10k divider
- A-B phase from the XOR detector's filtered output
- VSYS and the RP2350 chip temperature

Not written yet: oscillator frequency and the "oscillating?" flag. Limits are in `../../docs/ISSUES.md` and `../../docs/design-requirements.md`.

# config/

- `pins.h`: one `#define` per GPIO, from `../../PINMAP.md`. Never edit a pin without checking the KiCad schematic.
- `config.h`: limits, thresholds and calibration numbers. Each carries its source: `(part p.N)`, `[netlist]`, `[calc]` or `[assumed]`.

Both are plain C with no SDK headers, so the host tests can include them.

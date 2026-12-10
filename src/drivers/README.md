# drivers/

One `.c`/`.h` pair per chip. These need the Pico SDK, so they only build for the board.

| Driver | Part | Notes |
|---|---|---|
| `mcp3208` | MCP3208 external ADC (SPI0) | `../../docs/parts/mcp3208.md`. The frame helpers in the header are pure C and host-tested |
| `picoadc` | RP2350 internal ADC (GPIO26-28, VSYS, chip temperature) | `../../docs/parts/rp2350.md` |
| `st7565` | ST7565R in the NHD-C12864LZ LCD (SPI1, write-only) | `../../docs/parts/st7565r.md`, `nhd_c12864lz.md` |

`adc_burst.h` is the result type both ADC drivers return (mean, min, max of a burst).

Not written yet: `freq.c`, the FC0 frequency counter on GPIO22 (`../../CLAUDE.md`, Frequency counter).

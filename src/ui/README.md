# ui/

- `gfx.c`: 128x64 framebuffer, lines, rectangles and 5x7 text. Pure C.
- `buttons.c`: debounce and short/long press detection. Pure C, tested in `tests/host/test_buttons.c`. Part: `../../docs/parts/omron_b3f.md`.
- `backlight.c`: PWM on the AO3400A gate, duty capped at 75 % (`../../docs/ISSUES.md` #7).

Not written yet: the five UI pages and the status bar (`../../CLAUDE.md`, UI).

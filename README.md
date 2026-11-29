Generate hue-shifted pixel-art color ramps from hex colors or a reference image.

Installation:
```bash
uv pip install iroai
```

Usage:
```bash
uv run iroai 3a7bd5 e0533a [options]
uv run iroai 3a7bd5 f2f2f2:0.78:1 [options]
uv run iroai input.png [options]
```

`COLOR:DARK:LIGHT` gives one color its own lightness range, e.g. `f2f2f2:0.78:1` for off-white highlights.

Options (defaults shown):
- `-n 9` shades per ramp (3–16)
- `-k 6` ramps to extract from an image
- `--shift mid` hue shift: `none`, `mid`, `strong`, or `LIGHT,DARK` degrees
- `--light ffd700` / `--shadow 2a0c42` colors highlights and shadows shift toward
- `--merge 0.04` make similar colors in different ramps identical (off by default)
- `--range 0.2 0.96` lightness range (`1` = pure white top)
- `--tint 0.03` warm/cool cast on grays
- `-o palette` output path, e.g. `out/forest` or `out/` (folders are created); writes `.png`, `.gpl`, `.hex`, `.aseprite`
- `--scale 16` swatch size in the PNG
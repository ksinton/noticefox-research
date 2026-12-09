# Notice Fox — final logo (vector)

Source: AI-generated PNG (green line-art fox with three sparkles + "Notice Fox" wordmark), supplied by Kim on 2026-08-31.

## What the SVG is
- `noticefox-logo.svg` — single colour `#0F4633` (sampled from the PNG), viewBox `0 0 801.7 395` (≈2:1, tight crop, 6px padding), ~96 KB (≈27 KB gzipped). Two `<path>` elements: the fox (potrace, 4× upsampled, despeckled) and the wordmark as outlines.
- Wordmark font: **Playfair Display Regular (wght 400)** — Google Fonts, SIL OFL. Matched by width, x-height ratio (0.72) and letterforms (N, ball-terminal c, curled x). Set with about −0.018 em tracking to match the PNG.
- Text baseline / left edge / cap height taken from the PNG so the lockup matches exactly.

## Pipeline (in session workspace `noticefox/trace/`)
`make_final.py`: separate green foreground from the baked checkerboard by luminance → 4× soft mask → open/close + island/pinhole removal → `potrace -t 20 -a 1.3 -O 0.8 --flat` → bake transform, round to 0.1 px, re-emit drift-free relative path → wordmark from font via HarfBuzz → tight viewBox.

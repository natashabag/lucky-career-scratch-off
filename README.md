# 🪙 Lucky Career Scratch-Off

An interactive scratch-off ticket that reveals motivational pep talks for job seekers.

## Features

- Realistic silver scratch surface with procedural noise texture
- Grid-based reveal system — works identically on Retina and standard displays
- 24 unique pep talk messages curated for job seekers
- Canvas-based particle and confetti system (no DOM thrashing)
- Animated intro with floating coin, smooth page transitions
- Responsive across phones, tablets, and desktops
- Touch + mouse with interpolated strokes
- Single file, zero dependencies, ~12KB

## Customize

**Messages** — edit the `M` array in the script.

**Scratch feel** — constants at the top of the scratch engine:

- `THRESHOLD` — area % needed to reveal (default `0.38`)
- `BRX` / `BRY` — brush radius (default `28 × 23`)
- `GRID` — tracking resolution (default `12`)

**Colors** — CSS variables in `:root`.

## Performance

- Fonts loaded async with `display=swap` and only needed weights
- Noise texture applied via single `ImageData` batch write (no 4000 individual draws)
- All particles and confetti render on one shared canvas (zero DOM elements)
- FX loop auto-pauses when no particles are active
- Canvas reused between tickets — no element replacement
- SVG grain texture via inline data URI (no network request)

## License

MIT

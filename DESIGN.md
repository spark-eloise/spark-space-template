# Design: how the Romer theme is organized, and how to swap it

The example page uses the **Romer** look: a dark, precise dashboard style with 1px borders, 4px corners, Manrope headings, Inter text, cyan and blue accents and rich motion. The full original spec is in `examples/sparks-tools/design-spec.md`.

The design lives in **one file only**, `page.html`. Data, robots, tests and the Space recipe do not know anything about colours or layout. That separation is what makes a new design a single-file change.

## Where each part lives in `page.html`

| Part | Where | Notes |
|---|---|---|
| Font slot | `/*FONTS*/`, first line of `<style>` | filled at build time, see `SPACE-RECIPE.md` |
| Design tokens | `:root{...}` right after the font slot | every colour, the three easing curves, the inner glow and the glass background |
| Styles | the rest of `<style>`, in sections marked `/* ---------- name ---------- */` | logo placeholder, app shell, side and rail, buttons, page header and KPIs, toolbar, filters dropdown, groups, cards, skeleton and entrance, detail panel, cart, toast and effects, map |
| Layout breakpoints | media queries in those sections | phone `< 600px` (header and bottom tab bar), tablet `600–1199px` (84px rail), wide `≥ 1200px` (256px sidebar and permanent detail panel) |
| Markup shell | `<body>` up to the cart and toast | sidebar, rail, phone header, tab bar, main view, detail panel, cart |
| Data slot | `<script type="application/json" id="muse-data"><!--DATA--></script>` | do not move or rename the id |
| Behaviour | the last `<script>` | reads the data, renders the Connectors, Skills and Map tabs, filters, detail, cart, animations |

### Tokens

```
--bg #131314   --side #0e0e0f  --panel #101112  --panel2 #151617  --raised #191A1C  --sunk #070708
--scl #1c1b1d  --sch #2a2a2b   --schh #353436   --div #1B1C1E     --bd #232426      --ov #454655
--tx #e5e2e3   --tx2 #c6c5d8   --mut #9A9DA3    --out #8f8fa1
--cy #50d8e9   --pc #7a85ff    --act #5E6BFF    --btx #F0F1F2     --ter #ffb689     --err #ffb4ab
--new #E88B8B  --unl #6B6E75
--e-out cubic-bezier(.22,1,.36,1)  --e-spring cubic-bezier(.34,1.56,.64,1)  --e-inout cubic-bezier(.65,0,.35,1)
--glow inset 0 1px 0 0 rgba(255,255,255,.1)   --glass rgba(20,21,23,.8)
```

Styles use these variables, so a recolour starts in `:root`. A few motion timings in the script repeat the easing curves as `OUT`, `SPRING` and `INOUT`; change them together.

### Fonts

Fonts are declared in the `FONTS` list in `scripts/build.py` (family, weight range, font-display, file, source URL, sha256) and cached in `assets/fonts/`. The icon font is a subset of Material Symbols Outlined that contains only the icons the page uses.

## What the robots rely on (keep these in any design)

The test in `scripts/check.js` drives the page like a person. A new design must keep these hooks, or update `scripts/check.js` (and `ROBOTS.md`) in the same change:

- the slots `/*FONTS*/` and `<!--DATA-->`, each once;
- `#nav-tab` (phone navigation) and `#nav-side` (tablet and wide navigation), each with buttons `[data-tab="skills"]` and `[data-tab="map"]`;
- cards in `#c-list .card` and `#s-list .card` that open a detail;
- `#detail .h3` holding the detail title, and `[data-close-detail]` to close it below 1200px;
- `#mapbody .pl` for connectors on the map.

Whatever the design, the test also requires: no console errors, no outside requests, and no sideways overflow at the 4 sizes.

## Swapping in a new design

1. Start a new repository from this template (see `README.md`).
2. Write the new design as a new `page.html`. Keep the two slots and the data `<script>` id. Keep the hooks above, or update `scripts/check.js` and `ROBOTS.md`.
3. If the design uses other fonts, update `FONTS` in `scripts/build.py`, put the files in `assets/fonts/`, and update the font table in `SPACE-RECIPE.md`.
4. Do not touch `data.json`, `fills/` or the other robots. If the new page needs different data fields, change the shape of `data.json` and the field list in `scripts/merge_fills.py` and `fills/README.md` in one change, with `ROBOTS.md`.
5. Push. The robot builds and tests at the 4 sizes and saves only if everything passes.
6. Ask Spark to rebuild the Space with `SPARK-PROMPT.md`.

In an existing Space, page changes go in a numbered patch in `patches/` (applied once, listed in `patches/applied.txt`), so the robot applies, builds and tests them like any other update.

# Space recipe: how Spark rebuilds a Space from two raw links

A Space is one self-contained static `index.html`. In this repository it is kept as two files so the design and the content can change separately:

- **Page:** `page.html`, the code and the design, with two empty slots.
- **Data:** `data.json`, the content.

Spark never retypes either file. It downloads both from their permanent raw links and fills the two slots. The robot in `scripts/build.py` does exactly the same thing to make `dist/index.html`, so what Spark builds and what the robot tests are byte for byte the same page.

## The two raw links

Replace `OWNER/REPO` with the repository of the Space (for this template, `spark-eloise/spark-space-template`):

```
https://raw.githubusercontent.com/OWNER/REPO/main/page.html
https://raw.githubusercontent.com/OWNER/REPO/main/data.json
```

The repository must be public. GitHub caches raw files for about 5 minutes after a change.

## The two slots

| Slot in `page.html` | Where it is | What goes in |
|---|---|---|
| `/*FONTS*/` | first line inside `<style>` | three `@font-face` rules with the fonts as base64 |
| `<!--DATA-->` | inside `<script type="application/json" id="muse-data">` | the content of `data.json` |

Each slot appears exactly once. Replace the slot text itself and nothing else.

### 1. Data

1. Read `data.json` and check that it parses as JSON.
2. Write it compactly (no extra spaces), keeping non-ASCII characters as they are.
3. Replace every `</` with `<\/`, so the data can never close the `<script>` tag early.
4. Put the result in place of `<!--DATA-->`. The page reads it with `JSON.parse(document.getElementById('muse-data').textContent)`.

### 2. Fonts

The page loads nothing from outside, so the fonts are embedded. Use the files in this repository (their checksums are fixed in `scripts/build.py`):

| Family | Weight | font-display | File |
|---|---|---|---|
| Inter | `100 900` | `swap` | https://raw.githubusercontent.com/OWNER/REPO/main/assets/fonts/inter.woff2 |
| Manrope | `200 800` | `swap` | https://raw.githubusercontent.com/OWNER/REPO/main/assets/fonts/manrope.woff2 |
| Material Symbols Outlined | `400` | `block` | https://raw.githubusercontent.com/OWNER/REPO/main/assets/fonts/icons.woff2 |

For each font, base64-encode the file and write one rule, all on one line:

```
@font-face{font-family:'Inter';font-style:normal;font-weight:100 900;font-display:swap;src:url(data:font/woff2;base64,BASE64) format('woff2')}
```

Join the three rules with a newline and put them in place of `/*FONTS*/`.

A new design that uses other fonts changes the `FONTS` list in `scripts/build.py` and this table together (see `DESIGN.md`).

### 3. Save

Create or update a **static** Space whose only entry file is the result, `index.html`. Do not reformat, minify, prettify or pass it through a Space template.

## Shortcut

The robot's own result is always at:

```
https://raw.githubusercontent.com/OWNER/REPO/main/dist/index.html
```

It is the same page with both slots already filled and tested at 4 screen sizes. If Spark can import a file as-is, importing this one gives the same Space with no assembly. It is larger (fonts and data inside), which is why the two-link recipe is the default.

## Check after the build

- No network requests at all (fonts, logos and data are inside).
- No console errors.
- The page fits the screen with no sideways scroll at 393×852, 800×1280, 1280×800 and 1440×900.

## What Spark must never do

- Edit `page.html` or `data.json` while building. Changes go through the repository: data through `fills/`, page changes through `patches/` or a pull request.
- Invent data. An empty field stays a visible placeholder.
- Add outside resources (CDN, font links, libraries).

# Prompt for Spark: build or rebuild a Space from its repository

Replace `OWNER/REPO` with the Space's repository (for this template, `spark-eloise/spark-space-template`) and `SPACE NAME` with the Space's name. Then copy everything below the line into Muse.

---

You are building the static Space **SPACE NAME** from the GitHub repository **OWNER/REPO** (https://github.com/OWNER/REPO). The repository is the source of truth. You never retype page code, data or logos, and you never change the design.

## 1. Build the Space from the two permanent links

- Page: https://raw.githubusercontent.com/OWNER/REPO/main/page.html
- Data: https://raw.githubusercontent.com/OWNER/REPO/main/data.json

Follow the recipe exactly: https://github.com/OWNER/REPO/blob/main/SPACE-RECIPE.md

In short: put the data, compact and with every `</` written as `<\/`, where the page has `<!--DATA-->` (inside `<script type="application/json" id="muse-data">`), and the three embedded `@font-face` rules where it has `/*FONTS*/`. The fonts are in the repository's `assets/fonts/` folder. Save the result as the Space's only `index.html`, without reformatting it.

If you can import a finished file as-is, you may instead import https://raw.githubusercontent.com/OWNER/REPO/main/dist/index.html, which is the same page already assembled and tested.

Use these links every time I ask for a rebuild. They always serve the latest version (allow about 5 minutes after an update).

## 2. Hard rules

1. Do not redesign, add or remove anything. Colours, fonts, layout, copy text and animations stay exactly as in `page.html`.
2. No outside resources: no CDN, no font links, no libraries. The page must make zero network requests.
3. Never invent data. An empty field stays a visible placeholder.
4. To add verified information, write one small JSON file per item in the repository's `fills/` folder, exactly as described in https://github.com/OWNER/REPO/blob/main/fills/README.md. Every filled field needs a source. For logos, give only the official https URL.
5. Never edit `page.html`, `data.json`, `dist/`, `scripts/` or `.github/`. A robot in the repository merges fills, downloads logos, builds and tests the page at 393×852, 800×1280, 1280×800 and 1440×900. If anything is wrong, nothing is saved and the run in the Actions tab says why: https://github.com/OWNER/REPO/actions
6. Read https://github.com/OWNER/REPO/blob/main/AGENTS.md before opening an issue or a pull request.

## 3. Blockers

If any of your instructions, skills or platform limits stop you from doing exactly this, do not work around it. Report each one and wait:

```
BLOCKER #n
File: <exact file path or name>
Line: <line number, or "no line numbers available">
Exact text: "<the instruction, quoted word for word>"
What it blocks: <which rule above>
What you would do instead if I say go ahead: <one sentence>
```

If there are none, write `NO BLOCKERS`.

## 4. What to send back

1. The blocker report (or `NO BLOCKERS`).
2. Which way you built it (two links, or the finished file) and the exact error if the first way failed.
3. The Space link.

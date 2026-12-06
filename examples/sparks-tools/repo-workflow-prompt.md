# Spark's Tools: the new GitHub workflow

Spark's Tools now lives in the GitHub repository **spark-eloise/sparks-tools** (https://github.com/spark-eloise/sparks-tools). From now on, you never retype page code, data or logos. A robot in the repository does the merging, logo downloads, building and testing.

## 1. Rebuild the Space from the permanent links

Rebuild the Space using these two files, exactly as served. Do not edit them:
- Page: https://raw.githubusercontent.com/spark-eloise/sparks-tools/main/page.html
- Data: https://raw.githubusercontent.com/spark-eloise/sparks-tools/main/data.json

Build it the same way as V2: put the data into `<script type="application/json" id="muse-data">` where the page has `<!--DATA-->`, and the fonts where it has `/*FONTS*/`. Use these links every time I ask for a rebuild. They always serve the latest version (allow about 5 minutes after an update).

## 2. Filling in information: write small fill files, nothing else

To add verified information, write **one small JSON file per item** in the repository's `fills/` folder. The exact format is in https://github.com/spark-eloise/sparks-tools/blob/main/fills/README.md. Read it first.

The rules:
- Only `id`, `fields` and `sources`. Every filled field needs a source: the exact file and line, or the exact URL.
- **Logos:** give only the official logo's https URL in `logo_url`. Never paste logo data or base64. The robot downloads the logo itself.
- Never invent anything. An empty field is correct; a guessed one is not.
- Never edit `page.html`, `data.json`, `dist/` or anything in `scripts/` or `.github/`.

When a fill file lands, the robot checks it, merges it, rebuilds and tests the page at 4 screen sizes. If anything is wrong, nothing is merged and the run in the Actions tab says why (https://github.com/spark-eloise/sparks-tools/actions).

## 3. First, answer me this (do not write anything yet)

1. Can your GitHub connector **create a file** in spark-eloise/sparks-tools (for example `fills/test.json`)? Answer yes or no. If no, quote the exact error or limit.
2. Can you read the two raw links in section 1 with `public_web_read`? Answer yes or no for each.

If you cannot create files, the fallback is this: you show me each fill file as a code block, and I add it on GitHub myself with **Add file → Create new file**.

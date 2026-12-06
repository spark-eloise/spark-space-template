# Spark Space template

**This repository is an example.** It is a lightweight copy of [Spark's Tools](https://github.com/spark-eloise/sparks-tools), the inventory page of the Muse agent Spark, kept as a worked example of how a Muse **Space** is built, tested and rebuilt from GitHub. Use it as the starting point for future Spaces with different designs.

Everything works exactly as in Spark's Tools: the same page, the same robots, the same tests at 4 screen sizes. The only trim is the data: `data.json` holds a small sample (23 connectors, 13 skills, 11 links) instead of the full inventory (209 connectors, 440 skills), so the example stays easy to read.

## What is in here

| File or folder | What it is |
|---|---|
| `page.html` | The page code (HTML, CSS, JS) with two slots: `/*FONTS*/` and `<!--DATA-->`. Holds the Romer design. |
| `data.json` | The content (sample inventory). The page reads it from the `<!--DATA-->` slot. |
| `dist/index.html` | The finished page with fonts and data embedded. Built by the robot. |
| `assets/` | Embedded fonts (checksum-verified) and logos the robot downloaded. |
| `fills/` | Where verified information is dropped, one small JSON file per item. See `fills/README.md`. |
| `patches/` | Numbered changes to `page.html`, applied once each. |
| `scripts/`, `.github/` | The robots: build, test, metadata, format check, privacy scan, CI. See `ROBOTS.md`. |
| `AGENTS.md` | Rules for any AI agent working in the repository. |
| `SPACE-RECIPE.md` | How Spark rebuilds a Space from two raw links. |
| `DESIGN.md` | How the Romer theme is organized, and how to swap in a new design without touching data or robots. |
| `SPARK-PROMPT.md` | A ready-to-send prompt for Spark. |
| `examples/sparks-tools/` | The original design spec, Muse prompts and branch ruleset used for Spark's Tools. |

## Start a new Space from this template

1. On this repository's page, press **Use this template** → **Create a new repository** ([GitHub's guide](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)). Pick the `spark-eloise` account, a name, and **Public** (raw links only work without sign-in on public repositories).
2. In the new repository, replace the content of `data.json` with the new Space's data (same shape, or a new shape if the new page needs one), and change the title in `page.html`.
3. For a new look, follow `DESIGN.md`: change `page.html` only. Data and robots stay as they are.
4. Push. The **Update** robot builds `dist/index.html` and tests it at 393×852, 800×1280, 1280×800 and 1440×900. Nothing is saved unless every test passes.
5. Open `SPARK-PROMPT.md`, replace `OWNER/REPO` with the new repository, and send it to Spark. Spark rebuilds the Space from the two raw links, as described in `SPACE-RECIPE.md`.

Things that are tied to an account and may need checking in a new repository (all explained in `ROBOTS.md`):
- the issue field ids in `.github/scripts/metadata.js` (Priority, Start date, Target date, Effort);
- the assignee login `spark-eloise` in the same file;
- the optional `PRIVACY_TERMS` secret, which is never copied by a template;
- the branch ruleset in `examples/sparks-tools/main-ruleset.json`, which you import under **Settings → Rules → Rulesets** ([GitHub's guide](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/managing-rulesets-for-a-repository)).

## The live example

- Repository: https://github.com/spark-eloise/sparks-tools
- Raw page: https://raw.githubusercontent.com/spark-eloise/sparks-tools/main/page.html
- Raw data: https://raw.githubusercontent.com/spark-eloise/sparks-tools/main/data.json

The raw links of this template itself:
- https://raw.githubusercontent.com/spark-eloise/spark-space-template/main/page.html
- https://raw.githubusercontent.com/spark-eloise/spark-space-template/main/data.json

Raw links are cached for about 5 minutes after an update.

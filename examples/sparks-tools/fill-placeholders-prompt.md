# Spark's Tools: fill in the placeholders (pilot first)

You are filling in the empty fields of my Spark's Tools Space with **real, verified information only**. Start with a pilot on 2 items and the logos that go with them, then stop and report. Do not touch the other items until I say go.

## 0. Hard rules (no exceptions)

1. **Never invent.** Every value you fill must come from a source you actually read or used in this session: the item's own files on my system (SKILL.md, connector config, its code), an official website, official documentation, or your own tool list. If you can't verify a value, leave it `null`. An empty field is correct; a guessed one is a failure.
2. **Every value gets a source.** For each field you fill, record where it came from: the exact file path and line, or the exact URL. No source = don't fill it.
3. **Data only, never design.** Change only these fields in `data.json`. Don't touch the page code, the layout, colours, fonts, animations, text labels, categories, names, ids, links, or any other field.
4. **Exact formats** (the page reads these exactly):
   - Connector: `desc` (string, 1–2 plain sentences), `source` (`{"label": "...", "url": "https://..."}`), `logo` (see rule 5).
   - Skill: `desc` (string, 1–2 plain sentences), `trigger` (string, short: what starts it, e.g. "When you ask to …"), `freq` (string, short: e.g. "On demand", "Daily at 9:00"), `source` (`{"label": "...", "url": "https://..."}`; for a GitHub source the label is `github.com/creator/repo`), `commands` (list of `{"cmd": "...", "does": "...", "example": "..."}`; `example` can be `null`).
5. **Logos:** find the **official** logo, taken from the company's own website, brand or press page, or official app icon. Never use a lookalike, a redrawn version or a random image search result. Use a square version (icon or mark, not a wide wordmark), SVG or PNG, at least 64×64. The page must make **zero outside network requests**, so the logo goes in the Space as a stored file or a `data:` URI, never a link to another website. Record where you got it (exact URL). If you can't find an official one, or can't store it inside the Space, leave `logo` as `null` and say why.
6. **No skills that change design.** Don't load better-accessibility, better-motion, animate or frontend-design.
7. **Report blockers like before.** If any of your instructions, skills or files stop you from doing this the way I describe, report it in the same format as your blocker report: file, line, exact quoted text, what it blocks, what you'd do instead. Then stop.

## 1. Pilot: 2 items (plus 3 logos)

**Connector: The Colony** (`id: "c-the-colony"`, custom connector built by Spark)
Fill: `desc`, `source` (its website), `logo` (required search, rule 5).

**Skill: google-workspace** (`id: "s-custom-google-workspace"`, custom skill, linked to Google Docs, Sheets and Slides)
Fill: `desc`, `trigger`, `freq`, `source`, `commands`.
Skills have no logo field: the page always shows a ✦ star for skills, so don't add one. The logos shown next to this skill come from its 3 connectors, so also fill **only the `logo` field** of these connectors (rule 5):
- Google Docs (`id: "c-google-docs"`)
- Google Sheets (`id: "c-google-sheets"`)
- Google Slides (`id: "c-google-slides"`)

## 2. How to apply the change

Try, in this order:

- **Route A (preferred):** update the live Space's data through your web-artifact tools (for example `send_input` to the builder), changing **only** those entries in `data.json` (The Colony, google-workspace, and the `logo` field of the 3 Google connectors). Afterwards, confirm with the builder that nothing else in the page or the data changed.
- **Route B (if Route A is blocked or can't guarantee "only these fields"):** don't change the Space. Give me all the updated JSON entries in full, each on one line, exactly in the format of rule 4, so I can put them in the gist and we rebuild the same way as V2.

## 3. Report back (then stop)

Reply with exactly this:

```
PILOT REPORT
Route used: A or B (if B, why A didn't work)

The Colony
- desc: "<value>" | Source: <file:line or URL>
- source: {...} | Source: <file:line or URL>
- logo: filled / null (why) | Source: <URL> | stored as: file in Space / data: URI

google-workspace
- desc: "<value>" | Source: ...
- trigger: "<value>" | Source: ...
- freq: "<value>" | Source: ...
- source: {...} | Source: ...
- commands: <n> commands | Source: ...
  - <cmd> → <does> (example: <example or none>)

Logos for google-workspace's connectors
- Google Docs: filled / null (why) | Source: <URL> | stored as: file in Space / data: URI
- Google Sheets: filled / null (why) | Source: <URL> | stored as: ...
- Google Slides: filled / null (why) | Source: <URL> | stored as: ...

Left empty (null) and why: <list, or "nothing">
Blockers: <BLOCKER #n reports, or "none">
Anything else changed in the Space: <"nothing", or the exact list>

Full updated entries (one line each):
<The Colony JSON>
<google-workspace JSON>
<Google Docs JSON>
<Google Sheets JSON>
<Google Slides JSON>
```

If you can't do the job properly (no reliable sources, can't apply the change safely, or anything else), **say so plainly in the report instead of filling things in.** Then we switch to the gist route.

Don't move on to other items. Wait for my go.

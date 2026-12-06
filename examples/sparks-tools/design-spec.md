# Spark's Tools: Design Document (v2)

Date: 2026-12-05 · Status: approved and built. Page: `sparks-tools/index.html`.
Replaces v1. Fixes in v2 are listed at the end.

## 1. What it is and why

A personal inventory page for everything Muse can use: about 209 connectors and 436 skills. It answers three questions at a glance:

1. What do I have, and what state is it in?
2. Which skills use which connectors, and which ones use nothing?
3. What do I want to change? Collect items in a cart, then copy the list out and give it to Muse.

It is a website, not a document. It should look like the Romer screens and move beautifully.

## 2. Goals, non-goals, anti-goals

**Goals**
- Every connector and every skill is reachable, searchable and filterable.
- The default view shows only connected connectors and active (non-archived) skills.
- A map shows the links between connectors and skills, focused on whatever you tap.
- A cart collects items and exports them as plain text with one copy button.
- Exact Romer look: colours, fonts, shapes, components.
- Rich motion everywhere it helps.
- Works on iPhone portrait, tablet portrait and landscape, and the web.

**Non-goals**
- No connect, disconnect, on/off or install buttons. Nothing on the page changes Muse.
- No author field.
- No live data, and no saving between visits.
- No logo design. A labelled placeholder holds its place.

**Anti-goals** (failure even if it technically works)
- Generic "AI dashboard" styling: gradients, rounded bubbly cards, purple glow, emoji icons.
- Invented facts: links, descriptions, triggers, frequencies or commands that aren't in your data. Unknown means a visible placeholder.
- Fake live activity. Motion on the map is decorative.
- Hidden items with no way to reveal them.
- Anything you'd have to fix by hand to make it work.

## 3. Constraints

- **Runtime:** a static Muse Space. One self-contained `index.html` with inline CSS, inline JS and inline SVG. Fonts and icons are embedded in the file as base64, so nothing loads from outside. No libraries, no CDN, no server.
- **Devices:** iPhone 16 portrait 393 × 852. Galaxy Tab S7 800 × 1280 portrait and 1280 × 800 landscape. 2014 MacBook Pro on Windows 10 (Boot Camp), browser about 1440 wide. Phone and tablet are touch-only: every hover effect has a tap equivalent.
- **Motion:** full. `prefers-reduced-motion` is deliberately not used (your decision).
- **Testing:** none by you. I verify with headless Chromium at the four sizes. I can't reproduce Safari on the iPhone, the Samsung browser or Boot Camp exactly, and the report will say so.

## 4. Approaches

- **A. One static HTML file (chosen).** Muse supports it, there's no state to keep (the cart is copied out before closing), and it's a single file that Muse can import.
- **B. Fullstack Space.** Could save the cart, but you don't need that, and it adds a server layer.
- **C. Native app (React Native).** Needs building and installing per device. Too heavy for a personal inventory.

## 5. Visual system: Romer, exact

Source of truth: the Romer screen code (`romer_command_dashboard`, `romer_workspace_settings`, `romer_signals_feed`). Where the "Cinematic Precision" notes disagree with the screen code, the code wins, because the code is what the screens look like.

**Colour tokens**
| Token | Value | Use |
|---|---|---|
| background | `#131314` | page |
| sidebar | `#0e0e0f` | sidebar, rail |
| panel | `#101112` | cards, inputs, panels |
| panel-alt | `#151617` | hover rows, table heads, raised panels |
| raised | `#191A1C` | active segment, open states |
| sunken | `#070708` | segmented-control track, code block |
| surface-container-low | `#1c1b1d` | active nav background |
| surface-container-high | `#2a2a2b` | chips, badges background |
| surface-container-highest | `#353436` | scrollbar thumb |
| divider | `#1B1C1E` | internal 1px lines |
| border | `#232426` | structural 1px borders, secondary buttons |
| outline-variant | `#454655` | sidebar edge, chip borders |
| text | `#e5e2e3` | primary text |
| text-variant | `#c6c5d8` | secondary text |
| text-muted | `#9A9DA3` | meta text |
| outline | `#8f8fa1` | tertiary text, axis labels |
| secondary (cyan) | `#50d8e9` | active nav, links on the map, connected dot |
| primary-container | `#7a85ff` | second line colour |
| action blue | `#5E6BFF` | primary button, focus ring, spotlight tint |
| button text | `#F0F1F2` | text on the primary button |
| tertiary | `#ffb689` | warnings (duplicates, not in inventory) |
| error | `#ffb4ab` | errors only |
| new dot | `#E88B8B` | new item (soft, light red) |
| unlinked dot | `#6B6E75` | linked to nothing (hidden by default) |

No other colours. Logos keep their own colours inside their tile.

**Type:** embedded variable fonts.
- **Manrope 520** for headings. h1 48/1.1, −0.05em. h2 32/1.2, −0.05em. h3 24/1.2, −0.04em. h4 18/1.4, −0.02em. On phone, h1 drops to 32px.
- **Inter** for everything else. body-lg 16/1.6, body-md 14/1.5. label-sm 12px, weight 500, uppercase, 0.1em tracking (Romer's `tracking-widest`). Mono-data 13px, −0.01em, tabular figures. Tiny caps 10px uppercase for table heads and segments.

**Shapes and depth**
- Radius 4px for cards, buttons, inputs and panels. 2px for chips and badges. Full circle only for status dots and logo tiles.
- 1px borders only, with no drop shadows except the Romer inner glow (`inset 0 1px 0 rgba(255,255,255,.1)`) on KPI tiles and detail headers.
- Glass for overlays, sheet, header and bottom bar: `rgba(20,21,23,.8)` with a 20px backdrop blur and a `#1B1C1E` border.
- Grid background, 40px lines in `#1B1C1E`, on the map canvas only, as in Romer's telemetry panel.
- Status dots are 6px circles.
- Spacing on a 4px base: 8 and 12 inside components, 20 gutter, 32 page margin on desktop, 16 on phone.

**Icons:** Material Symbols Outlined, as Romer uses. Only the icons needed are embedded as a subset font.

**Logo:** a dashed `#454655` box with a faint hatch, 44 × 44 in the sidebar and rail and 32 × 32 in the phone header, with the text "placeholder / logo", next to "Spark's Tools" in Manrope 520.

## 6. Layout and navigation

| Width | Device | Navigation | Detail view |
|---|---|---|---|
| < 600 | iPhone | glass header (logo, title, cart) and a glass bottom tab bar with 3 tabs | bottom sheet, 92% height |
| 600–1199 | tablet portrait | 84px left rail: logo, 3 icons with labels, cart at the bottom | panel slides over from the right (440px) |
| ≥ 1200 | tablet landscape, web | 256px sidebar as in Romer: logo, uppercase labels, cart button at the bottom | permanent right panel (400px on tablet, 440px on web) |

The 3 tabs are **Connectors**, **Skills** and **Map**. The active nav item uses Romer's style: cyan text, a `#1c1b1d` background and a 2px cyan edge. The edge slides between items.

## 7. Connectors tab

- **Header:** title, a one-line summary, and 4 KPI tiles: Connected, Available, Not connected, Custom.
- **Toolbar:** a search box and one **Filters** button (tune icon, chevron, cyan count badge for every filter that differs from the default). It opens a glass dropdown menu (340px, right-aligned; full width under the toolbar on phone) with sections: Status (radio: Connected default, Available, Not connected, All, with counts), Source (checkboxes: Native, Custom · Spark), Category (radio list, A–Z; in the style of Claude's Discover page, provisional), Show (switches: Regional connectors off, Unlinked dot off). A sticky footer has Reset and Done. The menu stays fixed to its button: one vertical scroll area, no inner scroll boxes, no sideways movement, and its height fits the screen so Reset and Done stay visible above the phone tab bar. Changes apply live. Outside tap or Esc closes it. No chip rows or toggle rows on the page.
- **Grouping:** by **category** (Communication, Design & media, Developer, Docs & knowledge, Email & calendar, and so on), **never by company**. Sections are sorted A–Z, with "Other" last. A results line ("n of 209 connectors") sits above the sections with one **Collapse all / Expand all** button on the right; each section keeps its own toggle. Custom connectors stay with their provider and carry a "Custom · Spark" chip.
- **Card:** logo tile (or monogram), name, provider (or "Custom · Spark"), linked-skill count, and a new dot if new. A status label appears only outside the Connected view. Tapping the card opens the detail.
- **Detail:** large logo, full name, company, a status chip (always shown here; it's only hidden on cards in the Connected view), a description (placeholder if unknown), linked skills (tap to open), source (label and URL, or a placeholder), and an **Add to cart** button.
- **Source rules:** native connectors link to their Muse docs or resources page. Custom connectors link to the website. Only URLs I'm sure of are filled in: Context7, Excalidraw, Firecrawl, Parallel, Google Stitch, ApexCharts, Cloudflare API, GitHub and Infomaniak. Everything else is `placeholder`.
- **Regional:** these are hidden unless the Regional switch in the Filters menu is on, and the flag is my call: マネーフォワード ME, Chavruti, Carrefour, Argos, Debenhams, Despegar, Rappi, Grab, Kavak and JustPark.

## 8. Skills tab

- **Header:** title, summary, and KPI tiles: Custom, Built-in, Archived, Wired to a connector.
- **Toolbar:** search and the same **Filters** dropdown: Set (radio: Active default, Custom, Built-in, Archived, All), Category (radio list, A–Z), Show (Unlinked dot switch). Reset and Done in the footer.
- **Grouping:** by category, in collapsible sections with counts, sorted A–Z with "Uncategorized" last, plus the **Collapse all / Expand all** button. The categories are provisional, from my reading of the names, until you send the Muse skills-page categories. Names I can't place go to "Uncategorized".
- **Card:** name, one-line description, then meta rows for trigger, how often it runs, and the connectors it needs (logo chips). A › arrow sits on the right. Flags: new dot, a "Duplicate" chip (`research`, `web-design-guidelines`), and a "Not in inventory" chip for map skills that are missing from your list. Tapping the card (or the ›) opens the detail.
- **Detail:** name, kind (custom, built-in or archived), description, trigger, frequency, connectors, source (`github.com/creator/repo`, a website name with its link, or a placeholder), **Add to cart**, and below that a **Command cheat sheet** made of small command boxes (monospace, wrapping). Tapping a box expands it to full width to reveal what it does and an example; tapping again folds it. There are no copy buttons on commands, since copy is for the item itself (via the cart). All of these are placeholders until real data exists.

## 9. Map tab

This is the ego-centric bipartite view. Connectors (planets) are on the left, skills (stars) on the right, and only links in the middle. There's no centre node.

- **Connectors are one flat A–Z list** (no provider groups). **Skills are grouped by category**, A–Z, "Uncategorized" last.
- A segmented control switches between **By connector** (skill groups collapsed into constellations, one tiny star per skill) and **By skill** (skill groups open).
- Toolbar: the **Filters** dropdown, whose content **changes with the view**. By connector: Planets (Connected only / All connectors), Wiring · connectors (All / Wired · used by a skill / Unwired · no skill yet), Show (Unlinked dot). By skill: Wiring · skills (All / Wired · uses a connector / Unwired · no connector), Category (A–Z), Show (Unlinked dot). Only the current view's filters apply and count in the badge; switching views closes the menu. Then the focus chip, a **Collapse all / Expand all** button for the skill groups, and the legend.
- **Planet:** a card with a circular logo tile, name and link count.
- **Star:** a compact row with a ✦ star glyph and the name.
- **Tapping a node** selects it as the ego. The node moves into a "Focus" slot at the top of its column, and its partners move into a "Linked" slot at the top of the other column (an animated reorder). Lines draw in, then a pulse travels along each one. Everything else dims to 28% and loses its colour. Tapping the same node again, the background or the focus chip clears the focus and returns to the full view. The whole row is the tap target.
- **Opening detail:** only from the blue **Details ›** button in the Focus slot header. Nothing else on the map opens details.
- **No links:** a selected node with no links shows "No skill wired yet", or "Runs without a connector" for `documents`.
- **KPIs:** Links, Wired (a progress ring), Unwired (connected, no skill) and Solo skills (no connector).
- Line positions come from layout offsets, not on-screen positions, so they're correct even while nodes are still gliding.
- **Layout:** on phone, the two columns are 42% and 46%, with a 12% link gutter, in one scroll. On tablet and web, the columns are wider, with a 120–200px link gutter and the detail panel on the right.

## 10. Cart

- **Add to cart** on any detail adds the item: its type, full name and status or kind. Adding an item twice is ignored, with a short message.
- The cart opens from the header, rail or sidebar. It shows a list of items with a × remove button on each, a counter, and a "Clear" button.
- At the bottom, an **Export** code block (sunken `#070708`, mono) shows the plain text, with **Copy** and **Download .txt** buttons. Format:

```
SPARK'S TOOLS · CART · 2026-12-05
CONNECTORS (2)
- Google Docs · Google · connected
SKILLS (1)
- google-workspace · custom
```

- The cart lives in memory and resets on reload, by design.

## 11. Motion system

Easing: `out` = `cubic-bezier(.22,1,.36,1)`, `spring` = `cubic-bezier(.34,1.56,.64,1)`, `inout` = `cubic-bezier(.65,0,.35,1)`.

| Moment | Motion |
|---|---|
| First load | skeleton shimmer for 650ms, then the subtitle types out (24ms per character), then cards rise 16px and fade in (520ms out, staggered 35ms, first 18 cards) |
| KPI tiles | count-up over 1200ms out, every time the tab opens. The map's ring draws in over 1200ms |
| Tab change | the old view fades and lifts away (180ms). The new view rises in (460ms out). The nav edge slides (460ms spring) |
| Card hover (mouse) | lifts 2px, the border brightens to `#232426`, a soft shine sweeps across (900ms), and a blue spotlight follows the pointer |
| Card press (touch) | scales to 0.985 with a ripple (600ms) |
| Segmented controls | crossfade of the raised segment (240ms). No sliding pill (you rated it "meh") |
| Group open/close | height accordion (380ms inout), with the chevron rotating |
| Filters menu | drops in from 6px above with a 0.97 scale (280ms out), sections stagger 40ms, closes in 160ms. Radio dots and check marks spring in (380ms); the count badge pops |
| Collapse / expand all | sections fold one after another (35ms stagger) and the icon flips (450ms) |
| Command box | widens to full row and the explanation unfolds (450ms out), text fades in after 120ms |
| Toggles | springy switch (360ms spring), inside the Filters menu |
| Detail panel | slides in from the right (560ms out). On phone, a bottom sheet with a spring (620ms). Inside content staggers 40ms. The description reveals word by word |
| Map select | the reorder glides (650ms out), lines draw in (700ms out, staggered 60ms), then a dash flow loops (1.2s) and a glowing pulse travels each line (2.4s). Other nodes dim (400ms). The selected planet gets a slowly rotating orbit ring (8s), and lit stars twinkle |
| Map background | about 70 faint twinkling stars on the grid. They pause when the map isn't visible |
| Add to cart | particle burst from the button, a dot flies along an arc into the cart icon (650ms), the badge rolls like an odometer (450ms), and the button morphs to "Added" with a check |
| Remove from cart | the row slides left and collapses (360ms) |
| Copy | the button morphs to "Copied" and the code block's border flashes cyan (600ms) |
| New dot | a soft halo pulse (2.2s loop) |
| Toast | springs up from the bottom (420ms) and fades after 1.8s |

- Banned: pointer tilt, sliding-pill tabs as a signature move, bounce on text, parallax, and confetti.
- Performance: animate `transform` and `opacity`. Pause loops when they're off-screen. Only the selected node's lines pulse.

## 12. Data

- Everything lives in one `<script type="application/json" id="muse-data">` block, so Muse can update data without touching the code.
- **Connectors:** 193 native (19 connected, 174 available, WhatsApp marked new) and 16 custom (15 connected, Outlook IMAP not connected).
- **Skills:** 315 custom, 57 built-in and 64 archived, plus map skills that aren't in your lists, which are flagged.
- **Links:** google-workspace → Google Docs, Sheets and Slides. knowledge-organization → Google Drive and Notion. email-management → Gmail and Outlook Mail. scheduling → Google Calendar and Outlook Calendar. music-discovery → Spotify. messaging → WhatsApp. documents → no connector.
- **Matching:** `google-workspace` matches the custom skill. `scheduling` and `documents` match the built-ins "Scheduling" and "Documents" (case-insensitive, exact). knowledge-organization, email-management, music-discovery and messaging aren't in your lists, so they appear with a "Not in inventory" chip. I don't merge them with similar built-ins (Email, Music, Messaging Other People) by guesswork.
- **Placeholders:** descriptions, triggers, frequencies, commands, sources (except the confirmed ones), logos and categories.

## 13. Deliverables

1. `sparks-tools/index.html`, the page.
2. `sparks-tools-muse-prompt.md`, a strict prompt for Muse. It says to import the file as-is. If that's impossible, recreate it exactly from the spec, with no deviations. Muse must report any instruction, skill or system file that blocks something, with the exact file and the exact line quoted. Then it fills placeholders only with verified data.
3. This document.

## 14. Verification (me, not you)

Headless Chromium at 393 × 852, 800 × 1280, 1280 × 800 and 1440 × 900. I check for:
- no horizontal overflow and no console errors
- all 3 tabs reachable
- search and filters working
- the detail opening on every size
- the cart working end to end (add, add twice, remove, copy, download)
- map selection drawing lines to the right partners
- no network requests at all

## 15. Calls I made (change any of them)

- The screen code overrides the design notes, for example the page background `#131314` and the 4px card radius.
- Fonts and icons are embedded, so nothing loads from outside.
- Tablet portrait uses a rail. 1200px and wider uses the sidebar.
- The regional list and the provisional categories are my classification.
- Archived skills are hidden by default.
- Map skills missing from your inventory are shown and flagged, not merged.
- Segmented controls crossfade instead of sliding.
- KPI tiles use 2 columns whenever the content area is 760px or narrower, so labels never squeeze.

## 16. What changed from v1

- The grey dot means "linked to nothing", not "not connected".
- Card tap behaviour is split. In the lists, a tap opens the detail. On the map, a tap focuses, and the logo, name or › opens the detail.
- Exact tokens come from the Romer code, not approximations.
- Fonts and icons are embedded.
- The map focus behaviour is specified: ego to the top, partners to the top, dimming, lines.
- Mapped skills missing from the inventory are flagged.
- The full motion spec has timings.
- The data block is separated for Muse.
- Muse prompt added.

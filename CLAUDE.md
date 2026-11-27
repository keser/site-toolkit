# site-toolkit

Public toolkit for permaculture site analysis and design: demo microsite (`docs/`), tools
(`tools/`), design language (`design-language/`), and a per-site workspace template
(`template/`). Maintained by Andrew Keser under the `keser` GitHub account; Highlands Land
Systems Design (HLSD) is referenced by name where relevant, and its own structure is not
settled.

## Privacy (public repo — be strict)
- Private by default. The demo property (Lot #86, 58 Freestone Avenue, Portland, CT) is the
  only site whose address and coordinates may appear here.
- Never add another site's address, parcel data, survey scans, photos, or household details.
- Never name neighbors or other private third parties; use roles.
- Never write a utility account number. `docs/water.html` `#water-use` has one redacted on
  purpose; if that section is re-ported from its source, strip the number again and don't quote it.
- Anything committed to a public repo is permanently public. Every file in `docs/assets/` is a
  deliberate decision to publish it.
- **The demo shows real Lot 86 imagery** (owner's decision, 2026-10-23), and only Lot 86. Images
  come from high-resolution sources, added deliberately: Figma map sheets exported at full size,
  CT ECO orthoimagery, the owner's own iNaturalist photos. Never screenshots of slides. Each image
  gets a source credit on its page. Images still missing stay checkerboard placeholders (SVG, gray
  and white tiles) labeled with the subject.
- Lot 86 images are built by `site-plan/data/microsite_assets_build.py` in the Lot 86 repo
  (parcel aerial, species photos) or exported from the Figma map sheets. Species photos live in
  `docs/assets/species/`, resized to 600 px; no remote photo URLs.

## Layout
- `docs/` — demo microsite, GitHub Pages source (`main` / `/docs`). Plain static HTML, no
  generator, no build step at serve time. Must remain `docs/` (Pages only serves root or `/docs`).
- `tools/` — Python tools; each module's docstring says what it does, and `tests/` covers them.
  The tools are an installable package (`pyproject.toml`, top-level modules). Locally they live in
  the shared environment `~/Code/keser/.venv`, installed editable, so site repos import them
  without path hacks. Run tests with `~/Code/keser/.venv/bin/python -m pytest`. New dependencies go in
  `pyproject.toml`.
- `design-language/` — docs and history for the shared visual system. Figma is the source of truth.
  **Design-system specs and plans for the permaculture files are authored here** (decided 2026-10-13),
  not in any site repo.
- `template/` — copy into a new private repo for each site, at `~/Code/keser/site-plans/<site-name>/`.

## Microsite and profile (cross-cutting)
- Microsite conventions (links, partials, prefixing, page and chart tokens, findings, anchors) live
  in `.claude/rules/microsite.md` and load when working under `docs/`. After any palette or token
  change, run `python3 tools/check_chart_tokens.py tokens`.
- **Raster renders take colors from tokens, not hex.** A build script that colors a map raster calls
  `tokens.rgb("map" | "species", name)`; the values live in `design-language/tokens/map.json` and
  `species.json`, mirroring Figma's Map Semantic and Species collections. External palettes (USDA
  zones, colors sampled from a photo) live in Figma's **Reference** collection and
  `design-language/tokens/reference.json` at their source values, with the source in each
  variable's description; a raster may use them raw with the source noted.
- Cite original data sources (NOAA, station IDs, lidar, USGS), never course lessons or private
  repo paths.
- **The site file's Site Profile page mirrors the microsite** (spec
  `design-language/specs/2026-10-26-site-profile-sheets-design.md`). Each chart is a 1920 × 1080
  profile sheet, built from the library's `00P` template parts, in a section per microsite page.
  The two outputs are built separately and may differ in layout; they must agree on data, tokens,
  and findings. A sheet's findings panel quotes its page's "Findings for design" word for word, so
  when a page's numbers or findings change, update the matching sheets too. Each site repo keeps
  the sync checklist (Lot 86: the `site-profile-sync` skill in its `.claude/skills/`).

## Figma (library and site files)
- **Toolkit floor** (2026-11-15; map-sheet spec, "Toolkit floor"). In site files and decks, every
  paint binds a toolkit variable or style, every text node uses a toolkit text style, and stroke
  weights bind `Stroke`. Any ramp or alpha is fine; semantic tokens are optional until a color
  graduates. Nothing from the slide template file. Reusable map views get library keys; concept
  maps may keep local keys. Bring a sheet up to the floor before editing it by hand.
- **Map keys are local to each sheet** (Andrew, 2026-11-18). A site sheet's `key` is a frame on
  the sheet, detached from the library's `map-key`, so the map and its key are edited together.
  Its rows stay `map-key-row` instances and its title, note and panel keep toolkit styles and
  variables, so the floor still holds. The library's `map-key` variants are examples with
  placeholder labels ("Lot boundary / Source and area"): to start a key, place one and detach it,
  or copy a neighboring sheet's key. Never put a site's values in a library variant.
- **Markers over imagery use `map-site-marker` `Theme=Light`** (white fill, black stroke and
  number). `Dark` (black fill, white number) is for drawn base maps. Keys placed on imagery sheets use the
  same contrast as their map.
- **Two kinds of file** (split 2026-10-25; spec `design-language/specs/2026-10-25-figma-library-split-design.md`).
  - **Site Design Toolkit** (`aF9SVeTLwFN8PCEiU2OSBQ`) is the published library: Cover
    (with Permaculture resources), Styles, Components, Demo – Lot 86, Assets (patterns). It holds
    no site content except the demo page, and never mentions the course.
  - **Slide components** (Components page, `Slides` section, since 2026-11-01): `header–deck`,
    `section-tag`, table cells, sub-heading, footer, all with placeholder text. Figma Slides can't
    bind component properties and links from a library open a new tab, so each deck pastes a local
    copy of the header and adds its own slide number field and in-deck links there.
  - **One site file per site**, which uses the library. Lot 86's is Lot 86 – Site Plan
    (`iFt6im4itRdGt8UJ44GHyc`): its maps, charts, inspiration, imagery, and course work. Its map
    sheets are components, so its decks place them live. It is the upstream source for every Lot 86
    map and chart; check it before using a slide export.
- **Demo – Lot 86 is a snapshot**: dated image exports of finished site-file work, linking to the
  site file. Refresh it on request, like the microsite's project plan page.
- **Map keys & legends ship placeholder text** ("Project site", "Name, address"). A site sheet
  overrides every row. Never type a site's details into a library component.
- **Scripts that edit a site file import library assets by key** (`importVariableByKeyAsync`,
  `importStyleByKeyAsync`, `importComponentByKeyAsync`). A site file has no local variables or
  styles, and the team-library API lists nothing for these files.
- **Two audiences for maps.** Brainstorm and practice maps are course work and live on the site
  file's Course page until the course ends. A property owner gets polished sheets only: current (`NNa`) and
  proposed (`NNb`). That's a default, not a rule (the owner added the resilience brainstorm as
  `23a`). When a new map appears, ask which it is. Sheet spec:
  `design-language/specs/2026-10-15-map-sheet-design.md`.
- **Legend location field stays hidden** unless a map needs it, to limit exposure of the site's
  location.
- **The Styles page is generated documentation.** Swatches are live-bound; captions are static.
  After a Ramps, Color Roles, Species, or text-style change, re-sync it from the plans
  (`plans/2026-10-11-map-tokens-v3.md` Task 5,
  `plans/2026-10-14-species-palette.md` Task 4). Edit frames in place rather than rebuilding them,
  so the owner's manual tweaks survive. The page is now one section per collection (Color ramps, Color roles,
  Fill styles, Stroke, Typography, Charts, Species, Sheet & map display, Map semantic, Page). To add a
  token, clone a sibling row or swatch, rebind its fills, and resize the section to fit. Give a
  translucent (alpha) swatch an explicit backing: white for Light, charcoal/900 for Dark. Hue order in docs: magenta, coral, amber, gold, moss, sage, teal,
  cobalt, violet, slate, charcoal, neutral.
- **Navigation is generated too, in both files.** Each page (except Cover) has a `Contents` section left of its
  content: a linked list of the page's top-level sections, built from `doc-toc-item` instances
  (Components › Documentation). Each entry's summary is the first sentence
  of that section's `doc-title` body. The Cover has a `Pages` frame beside the cover with one
  linked card per page. These are snapshots: after adding, renaming, or moving a section, or
  adding a page, rebuild that page's `Contents` and the `Pages` frame. Delete the old one by name,
  then build fresh; nothing else references them.
- **Translucent colors are copies.** Figma can't alias a color and change its alpha, so each
  `alpha/<hue>-<step>-<percent>` Ramps variable copies its base step. After changing a Ramps value
  or a hue's Tint step: update the matching `alpha/*` copies in Figma (the Tint/25 and /50 fill
  styles reach them through Color Roles `<hue>/Tint/<25|50>`), mirror them in
  `design-language/tokens/ramps.json`, and run `tools/check_chart_tokens.py tokens`, which fails
  on any copy that no longer matches. Don't run map-tokens v2 Task 3; it would unbind the styles.
- **Plugin API gotchas.** General MCP gotchas (connection drops, fonts, retries) are in
  `~/Code/keser/CLAUDE.md`.
  - Binding a paint to a variable writes the variable's alpha into the paint's opacity, so an opaque
    variable resets it to 1. A translucent style binds a Color Roles variable (`<hue>/Tint/50`)
    that aliases an `alpha/*` Ramps copy.
  - JetBrains Mono has no SemiBold; use Bold.
  - `fills`/`strokes` return fresh objects on every read. Replace a paint by index, never by
    comparing to a paint from an earlier read; read back to confirm.
  - On frames, rectangles and instances a `Stroke` binding is stored per side (`strokeTopWeight`…).
    Check those keys too, or a floor scan reports bound strokes as unbound.
  - `findAll` from a component doesn't always reach into nested instances; walk instance children
    explicitly when scanning for overrides.
  - Paint styles live in per-hue folders, so `moveLocalPaintStyleAfter` across hues throws. Use
    `moveLocalPaintFolderAfter`. Its order comes out reversed in `getLocalPaintStylesAsync`; the
    effect-folder version doesn't. Read the order back after moving.

## Working rules
- The course rubric is a floor, not the scope. Track every site view and dataset that makes the
  design better.
- Sections first, tools later (see README, "How work flows"). Once a lesson has worked on a real
  site, add its structure to `template/`: headings, questions, data to collect. Generalize tools and
  pages only when a second site actually needs them.
- Reusable tools take a site as input. No site-specific values in shared code.
- Never distinguish meaning by color alone.

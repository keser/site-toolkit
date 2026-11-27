# Map sheet: standard canvas for the property map set

> **Amended 2026-11-15:** the base map holds current fixtures only. Its `state=proposed` variant and concept toggles are retired; proposals are drawn locally in each sheet's `annotations` layer (a short-lived overlay component was retired the same day). Drawn shapes in overlays are frames, not rectangles or ellipses. See `2026-11-15-concept-plan-overlay-design.md`.

**Date:** 2026-10-15
**Status:** Andrew answered the open questions on 2026-10-15 (see **Decisions**). Built in steps
from 2026-10-15; see **Built** and the dated sections after it. Latest: Lesson 9 concept plan
sheets (2026-11-14).
**Scope:** personal project, so there's latitude to be opinionated.
**Builds on:** `2026-10-15-property-map-set-audit.md` (inventory, findings, Andrew's answers).

## Goal

Every map in a property's map set uses one sheet: same canvas, same layer order, same key and legend.
That includes lot drawings, the garden detail, regional maps, and aerial overlays. A property owner
should be able to flip through the set and read every map the same way. Slide decks keep their own
layouts and can still crop from these sheets.

## What exists today (Keys page)

| Component | Node | Today | Gap |
|---|---|---|---|
| `map-legend` | `168:1310` | One component. North is two child layers, one hidden. `Show location` boolean added 2026-10-15. | No scale options. Every field is hand-typed. Long titles overflow 1920. |
| `map-scale` | `1160:2867` | One component: 0 / 20′ / 40′ | Fixed to the lot scale. |
| `north-indicator` | `174:4869` | Variants `-65.43˚`, `Up` (property named `Property 1`) | Fine. Rename the property. |
| `map-key` | `153:2052` | 16 `Map Type` variants × `Theme` (Tints, Shades, Default) | Each variant holds Lot 86's rows. That doesn't work for other properties. |
| `map-key-row` | `480:889` | Heading, body, swatch type, size | Fine. This is the building block. |
| `caption` | `640:4373` | `Style` White, Black, Shade, Tint × `Size` | Fine. |

## The sheet

### Canvas

- **1920 × 1080**, frame name `<NN> <Title>`, for example `07 Species – Layer`.
- Clips content and has a solid background bound to a token.
- The lot maps already use this size. These need re-laying-out:
  - Zone Circulation (1938 wide)
  - Frame 38, sun paths (1856 × 839)
  - the elevation frames (1856 wide)

### Layers, bottom to top

| Layer | Type | Holds |
|---|---|---|
| `content` | frame, 1920 × 1080, clips | One of the three content kinds below. Nothing else. |
| `annotations` | frame, 1920 × 1080, no fill | Lines, regions, captions, markers, badges, region labels. |
| `key` | `map-key` instance | Top left at (40, 40). It moves only when it would cover the subject, and then to top right. |
| `legend` | `map-legend` instance | Pinned to the bottom: (0, 940), 1920 × 140. |

`content` and `annotations` share the canvas's coordinates, so drawn work lines up with the map under it.

### Content kinds

1. **Property:** an instance of the grayscale base map component (its own spec, next).
   - Lot drawings use it at 1:1.
   - The **garden detail** uses the same instance, scaled up and cropped to the garden. Plants and
     structures scale with it.
   - A garden-only base map would be a second copy to keep in sync, so there isn't one.
2. **Regional:** a source image, as an image fill, from `site-plan/maps/sources.md`. It's optionally
   redrawn as vectors in `annotations`, the way the watershed maps already work.
3. **Overlay:** an aerial image in `content`, with the drawn layers in `annotations`. Examples: sun paths
   (Frame 38), North Up sector maps, and later the 3D sun scene.

### Light and dark

Dark is part of the standard set. Rule: **dark over full-color imagery, light over the grayscale base
map**.

- **Mechanism:** a `Sheet` variable collection with `Light` and `Dark` modes. It drives the legend,
  the key panel, the caption text, and the sheet background. Each sheet sets one mode on its frame.
- **Why not variants:** today a dark map is a duplicate frame (`[Dark]`). With a mode, light and dark
  become one frame with one switch. That removes 6 duplicate sector frames and keeps future edits in
  one place.
- Caption `Style` variants stay for one-off emphasis.
- The key's `Theme` (Tints, Shades) is about region fill colors, not light and dark, and stays as is.

### Plant labels

The `Map display` variable collection (`Labels on` / `Labels off`) from the base map plan is set on the
sheet frame too. Both switches sit on the sheet:

- `Sheet`: Light or Dark
- `Map display`: Labels on or off

### Toolkit floor (Andrew, 2026-11-15)

Every sheet meets this floor, including site-specific design maps. It applies to the Figma
files (site files and decks), not to the microsite. Audit and reasons:
`2026-11-15-toolkit-usage-audit.md`.

- **Color:** every paint binds a toolkit variable or style. Any Ramps step, `alpha/*` copy,
  Color Roles entry, semantic variable or toolkit paint style is fine. A semantic token is not
  required; design maps pick whatever ramp suits what they show. An industry palette (USDA
  hardiness, a photo's own colors) binds the **Reference** collection, on its own map type only
  (2026-11-18).
- **Text:** every text node uses a toolkit text style.
- **Stroke weight:** binds the `Stroke` collection. Off-token weights snap to a neighbor
  (1.5 → 2, 2.5 → 3, 5 → 4, or 6 for emphasis). **Dot rows** (a dash pattern starting under 1,
  round caps), where the weight sets the dot size, bind `dot/sm|md|lg` (10, 12, 14), added
  2026-11-27. A detail sheet takes its overview's dot token, like any other stroke. The dash and gap
  stay raw: Figma can't bind a dash pattern.
- **Alphas:** a translucent color binds an `alpha/<hue>-<step>-<percent>` Ramps copy, ideally
  through Color Roles `<hue>/<Tint|Base|Shade>/<25|50>` (every hue has all six, 2026-11-27). If
  the step you need has none, add it (Ramps, `tokens/ramps.json`, Styles page) rather than typing hex.
- **Nothing from the slide template file** (`Template – PDC-PRO`): no `Pill`, no
  `TEMPLATE: PDC PRO` variables, no `Custom Style` variables.

**Graduating to semantic tokens.** A color or style becomes a candidate for a semantic variable
when either of these is true:
1. It belongs to a reusable map view (see Key). Graduate it when the view is built.
2. The same meaning repeats on three or more sheets, or on a second site.

Graduating means: add the variable to Map Semantic (or a sibling collection), add the library key
variant if the view has one, mirror it in `tokens/*.json`, and run `check_chart_tokens.py tokens`.

## Legend

### Fields

Site fields come from the property's `site-legend` component (see **Site values** below). Sheet fields
are typed on each sheet.

| Field | Set on | Notes |
|---|---|---|
| Title | sheet | Long titles take a manual line break if needed. |
| Scale statement + north text | `site-legend`; regional sheets type their own | "SCALE: 1″ = 20′ / NORTH: −65.43°" |
| Scale bar | `map-scale` variant, exposed on the legend | `Lot`, `Garden detail`, `Regional` |
| North indicator | `North` variant: `Rotated` or `Up` | Replaces the two stacked child layers. |
| Location | `site-legend` | `Show location`, default off. |
| Elevation | `site-legend` | **Two lines** ("Min: 103 ft" / "Max: 107 ft"), matching area. `Show elevation`, off for regional maps. |
| Area | `site-legend` | `Show area`, off for regional maps. |
| Source credit | sheet | New. `Show source`, on for regional and overlay sheets. Text comes from the sources list's Attribution column. |
| Author | `site-legend` | |
| Date | sheet | Lowercase, auto width, never wraps. |

**Overflow fix:** two-line elevation (about −170 px) plus a 48 px gap between fields instead of 64
(6 gaps, −96 px). A 360 px title cap was dropped: the title sits inside the shared `label` component,
whose heading has a fixed height, so wrapping it would mean layout overrides inside a nested component
that's also used on the maps. Measured after the build, every one of the 28 legends ends at or before
1842 px. The build check fails any legend whose last visible child ends past 1880, which leaves room
for the 40 px right padding.

### Site values

Option B (decided 2026-10-15): each property has a local **`site-legend`** component. It's a
`map-legend` instance with that site's values typed once and the inner legend exposed, so North, the
toggles, and the scale are set on each sheet. It's published (renamed from `site-legend` on 2026-10-15), because slides build maps from these
pieces too. Every sheet in a property's file uses its `site-legend`, so site values live in one place
per file and stay with that property.

Why not variables: a file that uses the library can't add modes to a library collection (extended
collections, which can, appear to be Enterprise-only). Putting one mode per property in the library
would leave every property's location in the shared file.

Why not text properties: the legend's text sits inside nested `label` instances. Text properties would
mean adding them to `label` and exposing nested properties, and `label` is also used on the maps.

### Scale

`map-scale` becomes a component set:

| Variant | Use | Labels |
|---|---|---|
| `Lot` | every lot drawing | 0 / 20′ / 40′ |
| `Garden detail` | zoomed garden drawing | 0 / 5′ / 10′ (set when the garden detail is drawn) |
| `Regional` | regional maps | text properties for the mid and end labels and the unit, such as 0 / 50 mi / 100 mi |

Regional scales differ on every map, so `Regional` takes text properties rather than one variant per
value. The watershed maps' "100M" becomes "100 mi" (or km), with the unit always written out.

## Key

The `map-key` component's 16 `Map Type` variants hold Lot 86's rows, which won't carry over to
another property. Instead:

- **The library keeps a `map-key` shell:** title, panel, light and dark, and a slot for
  `map-key-row` instances.
- **Each sheet builds its key from `map-key-row` instances** in its own file.
- **Marker rows don't repeat the number in the heading** (2026-11-01). The numbered marker swatch
  already shows it, so the heading is the label alone ("Coop + covered run", not "1 · Coop + covered run").
- **Lot 86's 16 variants stay** as the demo set's keys until each sheet migrates. After that they're
  removed.

**Which keys live in the library** (Andrew, 2026-11-15):
- **Reusable map views** get a library key: a view every lot needs, whatever the design. Examples:
  watershed, hardiness, bioregion, sector compass, water flow, catchment, microclimates, sun
  hours, shadow, vegetation index, terrain, canopy height, roof solar, species status, layer and
  function. Their rows and colors are defined once, with placeholder text where a row names the
  site.
- **Design and concept maps** (`NNb` proposals) may keep local keys. They are site-specific and
  change fast. Local keys are still built from `map-key-row` instances and meet the floor above.

**Phase 1 inventory (2026-11-18).** The reusable list above, plus sun paths, succession, soil
sample, zones (every lot has them; rows differ per site), the regional placeholder set (community
resources, county, state, region, bioregion), lidar terrain, color infrared and historic aerial.
Course keys (water, contour, soil and resilience brainstorms, thematic design) leave the library
once their sheets migrate.
- **Library variants are examples; sheet keys are local** (Andrew, 2026-11-18). Library rows name
  the kind of thing ("Lot boundary / Source and area"), not a site's values. Every Lot 86 sheet's
  key is a detached `key` frame built from `map-key-row` instances, edited on the map. This is the
  approach this section first described; the 16 Lot 86 variants it kept "until each sheet
  migrates" are now examples. Details: `2026-11-15-toolkit-usage-audit.md`, Phase 1 log.
- **Variants renamed or retired:** `Bioregion NA10` → `Bioregion` (the old One Earth outline key
  was retired; sheet 01 keeps a detached copy); `Aerial 1934` → `Historic Aerial` (H1 and H3 both
  use it). `Macro Watershed` and `State Watershed` merge into one `Watershed` key (open: see the
  audit log).
- **Imagery sheets** use `map-site-marker` `Theme=Light` on the map and in the key; drawn maps use
  `Theme=Dark` (black fill).
- **Inline key rows** (2026-11-18): when a key panel would cover the map (24a's 3×3 grid, 26a's
  two panels), the key is one horizontal row of `map-key-row` instances under the map, with fixed
  row widths. Start from the matching library example, detach it, and move its rows into the row.

## The set

The set is what a property owner receives: **polished sheets only**.

- **Course work stays separate.** Brainstorm and practice maps are made to meet the course rubric and
  live in the Figma file's **Course Specific** sections. They use the same components but aren't part
  of the set and don't follow this checklist:
  - Water page: Contour Practice, Midterm Water Brainstorm
  - Zones page: Zones Brainstorm
  - Not yet in a section: Soil Brainstorm, the Resilience Brainstorm page
- **Current and proposed.** Each lot sheet type can have a **current** version (the site as it is) and
  a **proposed** version (the design). Rough iterations in between aren't part of the set.
  - Numbering: `NNa` is current, `NNb` is proposed. For example, `13a Zones – current` and
    `13b Zones – proposed`.
  - The legend title carries the state.
  - Regional and overlay sheets describe what exists, so they have only one version.

Order follows the analysis, from regional to lot scale. Square brackets mark sheets that don't exist
yet. The **Proposed** column is filled in as designs are made.

| # | Sheet | Kind | Mode | Current | Proposed |
|---|---|---|---|---|---|
| 01 | Bioregion | regional | dark | [to make] | — |
| 02 | Hardiness zone | regional | dark | [to make] | — |
| 03 | Macro watershed | regional | dark | Macrowatershed | — |
| 04 | State watershed | regional | dark | State Watershed | — |
| 05 | Sector compass – community | overlay | dark | `129:1020` | — |
| 06 | Sector compass – neighborhood | overlay | dark | `129:1019` | — |
| 07 | Base map | property | light | Base Map North | — |
| 08 | Sector compass – base map | property | light | `169:3793` | |
| 09 | Sun paths | overlay | dark | Frame 38 | — |
| 09.1 | Sun path 3D scene | drawing | light | `scene` (`174:5469`) | — |
| 10 | Site water flow | property | light | Site Water Flow Map | |
| 11 | Catchment area | property | light | Design Site Catchment Area Map | |
| 12 | Zones | property | light | Current Zone Map | |
| 13 | Microclimates | property | light | Microclimates | |
| 14 | Zone circulation | property | light | Zone Circulation | |
| 15 | Soil sample locations | property | light | Soil Sample Site | — |
| 16 | Species – status | property | light | Species – Status | |
| 17 | Species – layer | property | light | Species – Layer | |
| 18 | Species – function | property | light | Species – Function | |
| 19 | Plant inventory (ID → species table) | table | light | [to make] | — |
| 20 | Succession | property | light | Succession | |
| 21 | Thematic design | property | light | — | Thematic Design; `21.1b Thematic area` (2026-11-14, formerly C06) |
| 22 | Garden detail (veg garden & chicken run) | property | light | `22 Garden detail` | `22b Garden detail – proposed` (2026-11-01) |
| 23 | Resilience brainstorm | property | light | Resilience Brainstorm page | — |
| 31 | Animals & wildlife | property | light | — | `31b Animals & wildlife – proposed` (2026-11-01) |
| 32 | Concept plan – integrated | property | light | — | `32b` overview, `32.1b` detail (2026-11-14) |
| 33 | Concept plan – water | property | light | — | `33b`, `33.1b` (2026-11-14) |
| 34 | Concept plan – zones & access | property | light | — | `34b`, `34.1b` (2026-11-14) |
| 35 | Concept plan – vegetation | property | light | — | `35b`, `35.1b` (2026-11-14) |
| 36 | Concept plan – structures & energy | property | light | — | `36b`, `36.1b` (2026-11-14) |
| 37 | Concept plan – soil & animals | property | light | — | `37b`, `37.1b` (2026-11-14) |

Thematic Design is the one existing proposal. The current dark sector duplicates (`155:2782`,
`155:2916`, `169:4139`) fold into their light sheets via the `Sheet` mode.

## Build order

1. **Variables:** the `Sheet` and `Map display`
   collections.
2. **Legend:**
   - `North` variant
   - `site-legend` for Lot 86
   - two-line elevation
   - 48 px field gap
   - `Show elevation`, `Show area`, `Show source`
   - `map-scale` set
3. **Key shell.**
4. **Sheet template:** a frame to duplicate, with the four layers. The components inside it do the
   sharing.
5. Then the base map component spec, then migration in the order the audit set.

Each step is checked by screenshot and by the legend overflow check before the next.

## Built

### Step 1: variables (2026-10-15)

Three new collections in Site Toolkit Design Language. Nothing is bound to them yet; step 2 does that.

**`Sheet`** (`VariableCollectionId:1516:34`), modes `Light` and `Dark`. Every value aliases a `Ramps`
step.

| Variable | Light | Dark | Scopes | Use |
|---|---|---|---|---|
| `canvas` | neutral/White | neutral/Black | frame fill | sheet background |
| `panel/fill` | neutral/White | neutral/Black | frame, shape fill | legend, key, and caption panels |
| `panel/border` | neutral/Black | neutral/White | stroke | panel outlines |
| `text/primary` | neutral/Black | neutral/White | text fill | titles, headings, values |
| `text/secondary` | charcoal/800 | charcoal/200 | text fill | key row body text |
| `mark/primary` | neutral/Black | neutral/White | fill, stroke | scale bar dark segments, north indicator |
| `mark/inverse` | neutral/White | neutral/Black | fill, stroke | scale bar light segments |

The dark panel is pure black, matching the existing `caption` Black style. It can switch to
charcoal/800 if a softer panel reads better over imagery. The decision gets made at the first dark
sheet.

**`Map display`** (`VariableCollectionId:1516:42`), modes `Labels on` and `Labels off`. It has one
boolean, `plant-labels`, which binds to the `Vegetation` label visibility in the base map step.

A third collection, **`Site`**, was created and then deleted the same day, unbound, when Andrew
chose option B (see **Legend → Site values**).

### Step 2: legend (2026-10-15)

On the Keys page:

- **`map-legend` is a component set** (`1517:8947`), with `North=Rotated` (the original `168:1310`, so
  every existing instance stayed linked) and `North=Up` (`1517:8887`).
  - Properties: `North`, `Show location` (default off), `Show elevation`, `Show area`, `Show source`
    (default off).
  - The new `source` field sits before the date.
  - Field gap is 48. Elevation is on two lines.
- **Colors use `Sheet` variables:**
  - 23 paints in the legend (panel fill and border, label text as instance overrides)
  - 36 in `map-scale` and `north-indicator` (scale segments and arrow)
  - The arrow's outer Union fill also needed binding, in the mains and in the legend's nested copies.
    Without that, the arrow disappeared on a dark sheet.
  - The shared `label` component wasn't touched.
  - A temporary dark test frame was checked and deleted.
- **`map-scale` is a component set** (`1517:9841`):
  - `Scale=Lot` (the original `1160:2867`)
  - `Garden detail` (0 / 5′ / 10′)
  - `Regional` (`Mid label` and `End label` text properties, default 50 mi / 100 mi)
  - Label frames no longer clip, so long labels stay centered on their ticks.
  - `Base map 2×` (0 / 10′ / 20′) and `Base map 4⁄3×` (0 / 15′ / 30′), added 2026-11-14 for the
    zoomed views (`2217:13`, `2217:46`). Both are clones of `Base map`, so 231.7 px reads 20 ft or 30 ft.
  - It's exposed in both legend variants.
- **`Lot 86 / site-legend`** (`1517:9914`): wraps a `North=Rotated` legend at 1920 × 140, exposed.
- **All 28 existing instances:**
  - 4 were switched to `North=Up`: the two satellite sector maps and their dark copies. They had shown the
    north-up arrow by hand.
  - Location is still off on all 28.
  - Wrapped dates (fixed-width text) were set back to auto width.

**Still to do in the legend:** the library defaults still hold Lot 86's values. They switch to neutral
placeholders after every Lot 86 sheet uses `site-legend`. Swapping an instance to the wrapper adds a
nesting level, so per-sheet title and date overrides don't carry over and are re-applied during
migration.

### Step 3: key shell (2026-10-15)

- **`map-key-shell`** (`1520:1220`, Keys page, next to the legend):
  - `Title` text property, style `Mono/32/Bold`.
  - One **`Rows` slot** whose preferred contents are `map-key-row`.
  - Each sheet drops its own rows into the slot. There are no per-map variants.
  - The slot wraps horizontally (32 column gap, 16 row gap). At the default 938 width, 421-wide rows
    sit in two columns. Resize the shell to 485 for one column.
  - The panel border is excluded from layout, matching the existing keys. Otherwise two 421 rows didn't fit.
  - Panel fill, border, and title use `Sheet` colors.
- **`map-key-row`** (`480:889`):
  - Heading and body text bound to `Sheet` `text/primary` and `text/secondary`.
  - The white fill on each variant's `text` frame was removed, because it showed as white boxes on a dark
    panel. Nothing changes on light panels.
- The old `map-key` set (16 Lot 86 variants) is untouched. It stays until each sheet migrates.

### Step 4: sheet template (2026-10-15)

- **New page `Map Set – Lot 86`** (`1520:8041`), after Keys. Lot 86's sheets will live here as they
  migrate.
- **`00 Sheet template`** (`1520:8042`): 1920 × 1080, clips, fill bound to `Sheet` `canvas`.
  - Explicit modes: `Sheet: Light` and `Map display: Labels on`.
  - Layers:
    - `content`: empty, 1920 × 1080, clips, stretches
    - `annotations`: empty, same
    - `key`: a `map-key-shell` instance at (40, 40), pinned top left
    - `legend`: a `Lot 86 / site-legend` instance at (0, 940), pinned bottom, stretches
- **Using it:** duplicate the template, rename it `NN Title`, then:
  1. Set the key's Title and drop rows into its slot.
  2. Set the legend title, date, North, scale, and toggles.
  3. Set the frame's `Sheet` mode (Dark over imagery) and `Map display` mode.
  4. Fill `content` with a base map instance or a source image.
  5. Draw in `annotations`.
- Light and Dark were both checked by screenshot with a temporary duplicate, which was deleted.

### Step 5: regional, overlay, and added sheets (2026-10-16)

Andrew asked for every visual in the set, including the resilience brainstorm and the 3D sun scene
(rows 09.1 and 23). All sheets sit on the Map Set page in set order. Lot sheets are recorded in the base
map spec.

| Sheet | Node | Content | Mode |
|---|---|---|---|
| `01 Bioregion` | `1558:7737` | `bioregion.png`, filled to 1920 × 940 | dark |
| `02 Hardiness zone` | `1558:8059` | the regional crop (NY to Cape Cod), filled to 1920 × 940 | dark |
| `03 Macro watershed` | `1558:8264` | image; marker, caption, and the hidden watershed graphic in `annotations` | dark |
| `04 State watershed` | `1558:8516` | same | dark |
| `05 Sector compass – community` | `1558:8769` | satellite image from the `[Dark]` frame; sector diagram in `annotations` | dark |
| `06 Sector compass – neighborhood` | `1558:9417` | same | dark |
| `09 Sun paths` | `1558:9974` | Frame 38's aerial, scaled 1.034× to 1920 × 868 and centered above the legend | dark |
| `09.1 Sun path 3D scene` | `1558:10279` | the vector scene, scaled to 900 px tall | light |
| `23a Resilience brainstorm` | `1558:10655` | base map; `Sector Regions` in `annotations` | light |

**Regional legends** use the library `map-legend` (North = Up), widened to 1920:

- Elevation, area, and location are hidden. Source shows its placeholder until `sources.md` has
  attribution.
- **The scale is hidden until it's measured from the source.** The watersheds had hand-drawn bars
  labeled "100M" and "10M", and the north-up sector maps carried the lot's 1″ = 20′. None of them
  can be trusted. The label body reads "north up / scale to come".
- The 3D scene also hides north; its body reads "3d view / not to scale".
- The hand-built scale bars and north arrows were dropped.

**`map-key` follows the sheet's Light and Dark modes now.** The dark sector sheets showed white key
panels whose row text had turned light. All 17 variants changed:

- panel fill bound to `panel/fill`, border to `panel/border`, title to `text/primary`
- 61 row descriptions carried a raw gray override (`#3A3936`). They're now bound to `text/secondary`.

In Light mode, the panel, border, and title resolve to the same white and black as before. The
descriptions get slightly darker (`charcoal/800`). Frames outside the Map Set page don't set a
`Sheet` mode, so they show Light.

**Keys are all `map-key` instances now** (2026-10-16). The hand-built "Sector Compass Key" frames are
gone from the Map Set page:

- **New variants (Theme = Default):** `Macro Watershed`, `State Watershed`, `Sun Paths`,
  `Hardiness Zone`, `Bioregion`. The watershed and sun path rows, text, and swatch paints were copied
  from the hand-built keys.
  - `Hardiness Zone` lists zones 5a to 7b, the zones on the regional crop. Swatch colors are sampled
    from the map image, and ranges come from the 2023 USDA legend image.
  - `Bioregion` has one row, the red boundary. The bioregion's name waits on the source.
- **Existing variants used:** `Microclimates`, `Zones – Current` (zone circulation), and
  `Resilience Brainstorm`.
  - The `Microclimates` swatches were pale stand-ins that didn't match the map. They now use the map's
    colors.
  - Zone circulation keeps its own zone 05 wording ("least maintained or visited…") as an instance
    override.
  - Microclimates and Resilience are narrowed to 999 on their sheets, the old keys' width.
- **Project-site markers** on 01 and 02 are placed by estimate from Portland's latitude and longitude.
  Andrew checks them.

### Step 6: legend values pinned, Styles page (2026-10-16)

**Lot 86's legend values are now explicit overrides**, so the library defaults can change without
touching the set:

- In `Lot 86 / site-legend` (`1517:9914`): the scale and north statement, location, elevation, area,
  and author.
- On all 24 Map Set legends: title, label body, author, and date.

Nothing changed visually. **The library defaults are still Lot 86's.** Switching them to neutral
placeholders waits on Andrew. Slides build maps from the published `map-legend`, so any slide legend
that leans on a default would change when its file accepts the update.

**The Styles page documents `Sheet` and `Map display`** in a new frame, `Sheet Documentation`
(`1588:18372`, x = 11040; section `701:2` is now 12544 wide). It's cloned from Species Documentation:

- **Sheet:** one row per variable with live Light and Dark swatches, each pinned to its mode. The
  alias captions (`neutral/white / neutral/black`) are static, so update them after any change to the
  collection.
- **Map display:** two live plants in frames set to Labels on and Labels off. A plant's `Show label`
  is bound to `plant-labels` on the instance, not in the Vegetation main, so these demo instances
  carry the binding themselves.

**The library legend defaults are placeholders now** (2026-10-16, Andrew's go-ahead): title
"map title", "SCALE: 1″ = 00′ / NORTH: 0.00°", zeroed location, elevation, and area, "Author name",
"month year". Both `map-legend` variants changed. Every Map Set legend kept Lot 86's values; the
regional sheets show zeros only in their hidden location, elevation, and area fields. Slide legends
that leaned on the old defaults pick up placeholders when their file accepts the update; swap them to
`Lot 86 / site-legend`.

### Step 7: garden detail (2026-10-16)

`22 Garden detail` (`1589:17426`) sits between 21b and 23a (23a moved to x = 50880).

- **Scale.** The lot drawing is 234 px = 40′ (5.85 px/ft). The `Garden detail` scale bar is
  234 px = 10′, so the base map instance is rescaled 4×. The legend reads 1″ = 5′.
- **Crop.** The garden is the hidden `Vegetable Garden` marker in the base map (`1543:747`, 198 × 236
  at 1020, 246), the same area Succession and Zones call "veg garden & chicken run". At 4× it is
  792 × 944, centered in the 1920 × 940 map area. The striped maple P072 shading it is in frame.
- **Annotations:** the Succession area outline and a Thematic caption, "veg garden & chicken run".
- **Legend:** `map-scale` = `Garden detail`; area hidden (it's the lot's area).
- **Rescale scales strokes too**, so the lot boundary and plant outlines are 4× heavier. Thinning
  waits until the sheet has content.
- **Parked (2026-10-18).** The garden's contents aren't course work. The current beds will be
  replaced once Andrew decides where the coop's water collection goes and how much sun the area gets
  after the striped maples are cut back. The rectangle inside the outline is the coop and run, which
  share one roof. The property's in-ground beds are already on the base map.
- **The garden fence is back on the base map** (2026-10-18). The `Vegetable Garden` instance
  (`1543:747`) is the fence. It had been hidden when removing the fence was on the table, which is on
  hold. It's visible again on every lot sheet with its "VG" label hidden and its fill cleared (the
  tan fill came from the color base map). The amber stand-in outline on this sheet was removed; the
  caption stays.
- **The tool sheds are on the base map too** (2026-10-18), so it records the current state.
  `small tool shed` (`1543:749`) sits inside the fence on its west edge; `large tool shed`
  (`1543:748`) sits just east of the fence. Both are `structure` instances restyled to match the
  coop: roof panels gray (0.8) instead of the color map's brown, and the "TS" label hidden. A
  proposed-state map will move things and add a tentative 10′ × 10′ shed (about 58 × 58 px).

## Decisions (2026-10-15)

1. **Brainstorm maps are course-specific.** They stay in Course Specific sections, not the set.
   Customers get polished current and proposed sheets.
2. **Light and dark use a `Sheet` variable mode**, not `[Dark]` duplicate frames.
3. **The sheet template is a frame to duplicate**, not a component. The legend, key, base map, and
   variables already carry the shared parts. A sheet component would need its `content` and
   `annotations` as slots, and Figma supports those only partly.
4. **Source images** stay in the git-ignored `site-plan/maps/sources/` folder in each site repo, with
   iCloud as the backup. They aren't tracked in git:
   - A private repo has no per-GB charge, but every image version stays in history permanently.
   - GitHub blocks files over 100 MB and recommends keeping repos small.
   - Git LFS avoids the history growth, but it has a storage and bandwidth quota that's billed beyond
     the free tier.

### Regions rebuilt from components (2026-10-18)

The Resilience brainstorm (23a) and Microclimates (13a) maps had their keys migrated but still drew
their regions as plain frames with raw hex fills. All 20 regions are now `map-region-sample`
instances, each copying its key swatch's fill and border, so the map and key can't drift.

- **`map-region-sample` stretches now.** Its `fill` and `border` layers were pinned top-left, so a
  resized instance didn't scale. All five variants use Stretch constraints; key swatches (60 × 40)
  are unchanged.
- **Resilience (`Sector Regions`, 10):** key Tint fills, no border. Sage → Wildlife Corridor (seven
  regions, including the top band), teal → Winter Sun Path, gold → Winter Wind, slate → Pollutants,
  coral → Spring → Fall Wind. Fire is key-only; nothing on the map uses it.
- **Microclimates (`Microclimates`, 10):** fills at 50% from the key; borders are each type's 3 px
  Shade (cobalt, coral, gold, magenta) instead of the old 4 px `slate/800`.
- Instances are named after their key row. Old frames were deleted after a screenshot check.

### Regional sheets tidied (2026-10-18)

- **Scale:** 01–04 legends read "north up / not to scale" instead of "scale to come". No regional
  scale bar was verified against the image crops before turn-in.
- **Source:** 03 and 04 credit "USGS Watershed Boundary Dataset; imagery Google Earth". 01 and 02
  still read "Source credit".
- **"Project Site" labels** on 01–04 are `caption` Black, not Shade.
- **The watershed regions are part of the source image**, so they can't be swapped for
  `map-region-sample` instances without tracing. The key swatches were sampled from the image. The
  hidden `Macro Watershed Graphic` frames on 03 and 04 are an older diagram that isn't used.

### Superseded originals marked (2026-10-18)

Every original frame on a topic page that has a Map Set sheet is renamed
`OLD – see Map Set NN – <original name>` (24 frames, including the three `[Dark]` sector
duplicates and the Resilience page's base map and `Sector Regions` overlay). Content is unchanged;
the frames stay until Andrew retires them. Not marked, because no sheet replaces them: the full-color
base map (`155:3976`), the aerial zone map (`189:2268`), the sun-path scene (`174:5469`), Course
Specific brainstorms and practice maps, inspiration boards, and the Elevation page.

### Course maps added to the Map Set (2026-10-18)

**Decision change:** while the course runs, the Map Set holds the course maps too, so every map is
in one place (reverses Decision 1 for now). They sit in their own section, **Course maps – remove
after PDC** (`1613:11299`), below the second row, numbered `C01`–`C04` so the set numbering is
untouched. Delete the section after the course. 23a Resilience brainstorm stays in the set.

| # | Sheet | Built from | Notes |
|---|---|---|---|
| C01 | Zones brainstorm (`1613:11300`) | 12a Zones + the original's five note callouts | Key retitled "Zones Key". The key covers the original top-left notes, so Zone 3's note joins the bottom band and Zone 4's sits at the top of the Zone 04 region. |
| C02 | Contour practice (`1613:14124`) | 07a + original overlays and `Contour Practice` key | The 18 flow and drainage arrows lived inside the old base-map frame; they're in a `flow arrows` frame in `annotations`. |
| C03 | Water brainstorm (`1613:14247`) | 07a + original overlays and `Water Brainstorm` key | |
| C04 | Soil brainstorm (`1613:14461`) | 07a + original overlays and `Soil Brainstorm` key | Sample 1's marker sits half under the key, as in the original. |
| C06 | Thematic area (course) (`4068:15880`) | PDC deck slide 171 (Lesson 8), pasted in | Added 2026-11-01; see "Lesson 8 maps moved in". Now `21.1b` in Property – proposed (2026-11-14). |

All four use the `Lot 86 / base map` instance, the Lot 86 site legend (title and date from the
original), and `Sheet=Light`, `Map display=Labels off` like 12a. Overlays keep their original
positions, so they can sit a few pixels off plants that moved. The originals are marked
`OLD – see Map Set C0N`.

### File reorganized (2026-10-20)

With every map on the Map Set, the per-topic pages no longer held anything unique. The file now
has eight pages; `design-language/README.md` lists them.

1. **Snapshot first.** Andrew saved the Figma version "Before reorganization: style inventory and
   per-map pages". It keeps the Keys page's Inventory section (the style inventory that led to
   the Styles page) and the OLD frames for case-study screenshots.
2. **Documentation components** on Components > Documentation: `doc-header` (`1736:41`, Label and
   Date), `doc-title` (`1736:282`, Title, Body, Show body), `doc-section-label` (`1736:1524`, same
   properties, 320 wide). Sizes and colors copy the Styles docs' raw Inter 13/18/36; the file's
   text styles are slide-sized, so none fit.
3. **Styles:** the `_Status`/`Divider`/`Content` frames and 41 `Description` labels are now
   instances. The single `Styles` section split into one section per doc.
4. **Components** gathers every main component from Keys and Base Map. The Base Map `Legend` frame
   is renamed `base-map-symbols`.
5. **Data Visualizations** keeps one copy of each chart. Dropped as duplicates: the Water page's
   chart frame, Solar Paths' larger sun charts, Sector Analysis' loose 3D scene.
6. **Map Set** sheets are grouped into sections by kind; sheet names and numbers are unchanged.
7. **Deleted pages:** Keys, Base Map, Solar Paths, Elevation, Sector Analysis, Water & Watershed,
   Soil, Species, Site Data Visualizations. None held a main component when deleted.
8. **Section fills are white** (`neutral/White`) on every page, 2026-10-21. Some were #454545 and a
   few nested chart sections were #FCFCFA.
9. **Text checked against the white sections** (2026-10-21):
   - Permaculture Resources' two text blocks were white on white. They're now `neutral/Black` and
     auto-height.
   - The 72 tick labels on the sun path charts and wind roses were raw #898781 (3.59:1 on white).
     They're bound to Chart Neutral `label/muted` (Light: `charcoal/600`, about 6.4:1), per the
     chart-tokens spec.

### Sun path sheets rebuilt (2026-10-22)

Two new Regional & overlay sheets replace the course sun path map, which moves to the course section
as `C05 Sun paths (course)`.

| # | Sheet | Background | Overlay |
|---|---|---|---|
| 09 | Sun paths – top-down (`1831:13120`) | CT State GIS Office 2023 ortho, 3 in, leaf-off, warped into the base map's frame | Polar sun-path diagram centered on the lot |
| 09.2 | Sun paths – tilted (`1831:13289`) | Google Earth Pro capture, leaf-on, looking south at 50° tilt | The same diagram laid on the lidar ground and projected through the capture's camera |

- **One geometry, two views.** Arc distance from the lot follows sun altitude: r = 80 ft × (90 − alt) / 90.
  Direction is true azimuth. A sky dome was tried for the tilted view and dropped: at a 50° tilt, sun
  heights from about 25° to 75° land at nearly the same screen height, so the arcs stack.
- **Three arcs:** winter solstice (`season/winter`), the equinoxes merged (gold `season/fall` under a
  dashed sage `season/spring`), summer solstice (`season/summer`). Hour dots on every clock hour;
  March and September dots are drawn separately because their clocks differ by 15 minutes. Captions
  at 9 AM, noon, and 3 PM. Arcs are `weight/xl` over a white `weight/2xl` casing.
- **Registration.** The base map frame is fitted to its `Lot 86 boundary` vector: 5.79 px/ft, north at
  −65.46° (the north indicator says −65.43°), every corner within 5 px. The Google Earth camera is the
  saved KML LookAt with a 61° field of view and a 2 ft / 8 ft target shift, fitted by aligning all 27 CT
  building outlines at lidar roof height to the capture's edges.
- **Key:** the `Sun Paths` map-key variant now has four rows (three arcs and the lot boundary) with
  `map-line-sample` Bold, no cap, no casing swatches bound to the season tokens. C05 shares the variant,
  so its key changed too. Both sheets' key instances are 640 wide.
- **Legends:** top-down uses `Lot 86 / site-legend` with elevation hidden and source shown; tilted uses
  the plain legend with the north arrow hidden ("looking south, not to scale").
- **Tools:** `site-toolkit/tools/sun_arcs.py` (sun positions, projections, camera); the Lot 86 build is
  `site-plan/data/sun_paths_build.py` in the site repo.

**Open (both resolved 2026-10-22, below):**
- ~~The base map's `Lot 86 boundary` vector is the deep 0.571 ac outline.~~
- ~~The microsite overlay and the Data Visualizations sun charts still use four arcs.~~

### Base map corrected; sun views synced (2026-10-22)

1. **Base map boundary is the 1993 plan outline (0.43 ac).** Both `Lot 86 / base map` variants carried
   the deep outline twice: the `Lot 86 boundary` vector and a `Lot 86` vector inside the `Lot 86` frame.
   Both now draw the plan outline (sides 46, 262, 112, 101, 65.7, 165.15 ft). The traced outline stays
   in each variant as a hidden layer, `Lot 86 boundary – traced 0.571 ac (reference)`, until the
   surveyor's pins are measured. The sun sheets' frame fit still uses the traced corners, which is
   unchanged geometry.
2. **Design overlays now overrun the lot.** Zone 5 on 12a, 14a and C01, succession states 4–5 on 20a,
   Theme 5 on 21b, the goal zones on C04, and flow arrows on 10a/11a reach past the new rear line (the
   two large rear trees, P042 and P043, sit on or past it). Left as drawn: redrawing them is a design
   decision, not a correction.
3. **Microsite `sun-solar.html` follows the three-arc convention.**
   - Sun data for all three views is regenerated from `tools/sun_arcs.py`. The old series was about a
     day off at the equinoxes (noon 47.98° and 49.05°; both are 48.5°) and its sunrise and sunset left
     out refraction (winter 7:20/4:15, almanac 7:14/4:23).
   - Charts: three panels; the equinox panel draws September solid under March dashed.
   - Overlay: the polar sun-path diagram (r = R × (90 − alt) / 90) with a horizon ring, hour dots, and
     captions at 9 AM, noon, and 3 PM, replacing the schematic radii.
   - 3D: solid arcs, hour dots on every clock hour, the same captions; March labels on the inside of
     its arc to clear the winter labels.
   - The equinox swatch (`.swatch-equinox`) alternates sage and gold.
4. **Data Visualizations › Sun matches.**
   - Sun path charts: three panels rebuilt from the same series, bound to the season tokens and
     `Chart Neutral/surface`; the fourth cell holds a note on the merged equinox and the data source.
   - Sun path overlay: north-up crop of the CT 2023 ortho centered on the lot (700 × 660), with the
     sheet 09 diagram and tokens (white casing, `neutral/Black` lot line); legend and copy rewritten.
   - Sun path 3D diagram: arcs, dots and captions replaced, bound to the season tokens.
5. **Sheet 09.1 uses the updated 3D scene.** It held its own copy of the old scene. The copy is
   replaced, scaled to 1200 wide on the right, with the shared `Sun Paths` key bottom-left (its lot
   boundary row hidden, since the 3D scene draws no lot).

### Legend audit (2026-10-22)

1. **Site legend figures follow the plan outline and the 2023 lidar.** In the `Lot 86 / site-legend`
   main component, area is now 18,705 ft² (the plan outline; 18,730 was 0.43 × 43,560) and elevation
   is 103 to 110 ft (CT 2023 lidar bare earth inside the outline; it was 103 to 107). No sheet
   overrode either value.
2. **Placeholders filled where the source is known:** 02 (USDA Plant Hardiness Zone Map, 2023), 09.1
   (massing from the base map, sun from NOAA equations; date October 2026), C05 (Google Earth). 14a's
   title was 12a's; it is now "zone circulation map".
3. **Still placeholder, source unknown:** "Source credit" on 01 Bioregion, 05 and 06 Sector compass;
   "scale to come" on 05, 06 and C05.
4. **Microsite:** the home page area reads 18,705 ft². `water.html` Section A is re-sampled from the
   2023 lidar along the plan outline's centerline (262 ft, 107.5 ft at the street falling to 103.6 ft).
   The old profile ran 546 ft and rose away from the street. The water budget keeps the course
   analysis's 18,730 ft², and the flow schematic is unchanged; see the open item below.

**Open:** the lidar puts the lot's low corner at the back-east (about 104 ft), with the ground falling
east about 4%. The flow schematic and runoff narrative on `water.html` (and sheets 10a/11a) say water
exits at the street-side SE corner (about 102 ft) to the storm drains. That analysis needs review.

**Resolved (2026-10-22):** the owner's on-site account, checked against the lidar:
1. The front yard drains to the street.
2. The house splits the flow.
3. The existing swale along the house's west drip line (the Lot 85 side) carries water back to the pool, where it
   spreads and soaks in.
4. The backyard drains toward the back-east low (about 103 ft).

The lidar agrees on the backyard and the low point. It shows the 18 ft front strip falling east rather
than to the curb, but a short pitch to the curb is below its 2 ft resolution, so the schematic follows
the owner. `water.html` now says only the front yard reaches the storm drains, and the proposed swale
⑥ catches front-yard runoff only. Whether ⑥ stays at the front is a design call for the owner.
Sheets 10a and 11a: flow arrows redrawn to the back-east low (new `lowpoint-back-east` marker on
10a), front-yard arrows to the street, key text to match. The `water.html` schematic now draws the
driveway on the east side, as the base map does, with swale ⑥ across the front yard.

### Shadow study and sun hours (2026-10-22, roadmap step 3)

Three Property – current sheets, built from the CT 2023 lidar with `tools/shade.py`:

| # | Sheet | Shows |
|---|---|---|
| 24a | Shadow study (`1868:12910`) | 3 × 3 panels: Dec 21, Mar 20, Jun 21 at 9 AM, noon, 3 PM clock time |
| 25a | Sun hours – growing season (`1868:12634`) | Average daily hours of direct sun, the 21st of each month April to October |
| 25.1a | Sun hours – by season (`1868:13130`) | Dec 21, Mar 20, Jun 21, with class areas inside the lot |

- **Method.** A cell is in shadow when any lidar surface along the ray toward the sun rises above the
  line of sight. The receptor is bare earth plus 1 ft. The surface comes from a 1,200 ft box
  (`fetch_ct_eco.py --radius-ft 600 --only surface-ft.tif ground-ft.tif`), so trees up to 600 ft
  away cast shade. Steps are 10 minutes for the three days and 20 for the growing-season months.
- **Classes** follow the planting convention: full sun 6+ hours (`gold/100`), part sun 4–6
  (`gold/300`), part shade 2–4 (`slate/400`), shade under 2 (`slate/700`); buildings `neutral/White`.
  Lightness falls with sun, and the hue turns from gold to slate at the sun/shade line.
- **Keys:** new `map-key` variants `Sun Hours` and `Shadow Study` (cloned from Hardiness Zone,
  one column), each ending with the shared lot boundary row. On 25a and 25.1a the key is scaled 0.75,
  matching sheet 09. The 3 × 3 sheet uses an inline key row, since a scaled key would be unreadable.
- **Caveat on every sheet:** the flight is leaf-off, but max-surface returns still trace branches,
  so deciduous canopy shades as if in leaf. Winter sun under deciduous trees is understated.
- **Result:** the lot is heavily shaded. Over the growing season about 690 ft² of open ground gets
  6+ hours and about 11,580 ft² gets under 2, mostly under canopy.

### Color infrared and vegetation index (2026-10-22, roadmap step 4)

| # | Sheet | Shows |
|---|---|---|
| 26a | Color infrared (`1871:13709`) | Spring (2023 ortho, 3 in, leaf-off) and summer (NAIP 2023, 1 ft, leaf-on) side by side, with a how-to-read note |
| 27a | Vegetation index (`1871:13897`) | NDVI for the same two flights in four classes, with areas inside the lot |

- **Tool:** `tools/imagery.py` (`ndvi`, `cir`, `stretch`, `classify`). CT ECO 4-band TIFFs open as RGBA;
  the alpha channel is near-infrared.
- **NDVI is relative, per flight.** The bands are 8-bit and uncalibrated, and the cameras scale
  near-infrared differently (lot median 0.30 in spring, 0.16 in summer), so each flight has its own
  breaks (spring 0.15/0.30/0.45, summer 0.05/0.15/0.25) and the classes read as relative vigor.
- **Classes** run `charcoal/100` (bare, roof, paving, water), `sage/100`, `sage/300`, `sage/600`
  (dense). New `map-key` variant `Vegetation Index`.
- **Registration:** NAIP's ground matches the 3-inch ortho within about 1 ft (phase correlation);
  its roofs lean a few feet, as NAIP is not a true ortho.

### Terrain under canopy and canopy height (2026-10-22, roadmap step 5)

| # | Sheet | Shows |
|---|---|---|
| 28a | Terrain under canopy (`1873:13946`) | Bare-earth hillshade (3× exaggeration, lit from the NW) with 1 ft contours, 5 ft index lines labeled |
| 29a | Canopy height (`1873:14163`) | Lidar surface minus bare earth, classed by the Species `layer/*` tokens |

- **Tool:** `tools/terrain.py` (`hillshade`, `contour_segments` by marching squares, `stitch`,
  `simplify` by Douglas–Peucker, `canopy_height`). Contours are drawn as Figma vectors, one per level,
  `slate/400` at `weight/sm` and index lines `slate/600` at `weight/md`, from bare earth smoothed
  twice with a 3 × 3 mean.
- **Canopy classes:** canopy 40+ ft, sub-canopy 15–40, shrub 3–15 (`layer/canopy`, `layer/sub-canopy`,
  `layer/shrub`). Classed on the native 2 ft grid; shrub-height cells within 4 ft of a taller crown
  take that crown's class, since they are its sloping edge. Under 3 ft shows the photo.
- **Limit:** the rasters record the top surface only, so a shrub under a tree is invisible. Stacked
  layers need the 2023 point cloud (LAZ); not fetched yet.
- **Finding:** a linear berm or ridge runs along the north lot line, hidden under canopy in the photos.
- New `map-key` variants `Terrain` and `Canopy Height`.

### Garden solar analysis and roof solar access (2026-10-22, roadmap step 6)

- **Data Visualizations › Sun › Garden solar analysis** (`1879:72`), three charts at the vegetable
  garden (centre of the base map's garden symbol, 3 ft up):
  - *Garden horizon:* the lidar skyline (`land/ground`) with the three sun paths; filled hour dots
    have direct sun, hollow ones are blocked. The first 12 ft are skipped, since lidar records the
    garden's own fence as solid.
  - *Solar section:* bare earth and lidar surface (`layer/sub-canopy`) on a 400 ft south–north line,
    with noon rays at the same vertical exaggeration.
  - *Day length and direct sun:* daylight through 2026 against direct sun reaching the garden
    (`emphasis`, `emphasis/fill`).
- **Map Set 30a Roof solar access** (`1882:13850`, 1″ = 5′): TSRF on the house roof, classed like sun
  hours (`gold/100`, `gold/300`, `slate/400`, `slate/700`), outer 2 ft not analysed (`charcoal/100`).
  New `map-key` variant `Roof Solar`. TSRF = unshaded, orientation-weighted clear-sky direct sun
  on the roof plane ÷ that of an unshaded panel at 35°, facing south. A relative measure for siting;
  yield in kWh needs a weather-based model such as PVWatts.
- **Tools:** `shade.horizon_profile` (with `min_dist_ft`), `plane_factor`, `clear_sky_dni` (Meinel),
  `solar_access`; `terrain.slope_aspect`.
- **Findings:**
  - The garden gets about 386 of 4,451 daylight hours of direct sun a year, all between April and
    September. Noon sun in winter and at the equinoxes is blocked 14–16 ft south by a 17–28 ft crown.
    That tree is the main factor. The lidar is leaf-off, so if it is deciduous, spring and fall sun
    is better than shown.
  - House roof: median TSRF 58%; about 200 ft² at 75% and up, on the south-facing plane.

### Cleanup pass (2026-10-23)

1. **Sun Paths key:** its `key-grid` is now a vertical stack, so a hidden row (09.1 hides
   "Lot boundary") no longer leaves an empty track.
2. **`water.html` schematic:** driveway on the east side, matching the base map; swale ⑥ across the
   front yard; meter marker inside the house.
3. **Overlays past the plan lot line:** listed for the owner, not changed. Zones and paths are design
   calls. Catchment, sector and wind arrows on 11a and 23a reach past the line by design.
4. **Microsite:** `sun-solar.html` gains a Garden Solar Analysis section (horizon, solar section, day
   length, roof TSRF summary), drawn from `solar.json`. The aerial-based views (24a–30a) stay in Figma:
   the public repo carries no real site imagery.

### Owner decisions (2026-10-23)

1. **Overlays clipped to the lot line.** Shapes are intersected with the plan outline (12a and 14a
   zones, 13a's top-right Type 01 area, 20a states 4 and 5); originals stay hidden beside them as
   "… (before lot clip)". Zone 05 pills turn vertical inside the remaining strip. 15a's soil overlay frame
   is empty, so nothing changed there. On 18a, plants outside the line keep their symbols but get no
   function badges (`species_maps_apply.py` now checks; 17 plants).
2. **Swale ⑥ stays at the front** and catches front-yard runoff only.
3. **Native status is three-way:** 34 native, 38 introduced, 2 not rated (the Allegheny blackberry section and
   the ornamental allium subgenus, identified above species level). Figma Data Viz and
   `species-inventory.html` match; the microsite catalog is regenerated from current iNaturalist data
   (taxa above genus, such as "Dicots", are left out).
4. **Garden pruning modeled** (`site-plan/data/garden_pruning_build.py` in the Lot 86 repo). The garden
   sits behind a continuous canopy, not one tree. Clearing on-lot canopy in the sun's sector
   (azimuth 100–260°) raises April 15 – October 15 direct sun from 2.1 h a day to 3.2 h (within 30 ft,
   about 800 ft²), 4.2 h (40 ft, about 1,300 ft²) or 5.3 h (60 ft, about 2,400 ft²). Six hours a day
   needs neighbors' trees cut too. A crown reduction to 15 ft matches removal out to 30 ft.

### Lesson 8 maps moved in (2026-11-01)

The three Lesson 8 maps were built straight in the PDC deck on 2026-10-23, before the site file
existed. They now live in the site file, which is the source; the deck slides become instances of
these sheets after Lesson 8 is graded.

| Deck slide | Sheet | Section | Node |
|---|---|---|---|
| 171 Thematic area · existing elements | `C06 Thematic area (course)` (frame) | Course maps – remove after PDC | `4068:15880` |
| 173 Netted Garden & Orchard · detail | `22b Garden detail – proposed` (component) | Property – proposed | `4083:709` |
| 181 Animals: domestic & wildlife | `31b Animals & wildlife – proposed` (component) | Property – proposed | `4083:2341` |

1. **How they came over.** Plugin calls on the PDC deck drop the MCP connection, so Andrew pasted
   each slide's layers into the site file and the frames were converted in place. Positions, key
   text and markers are the slide's, unchanged.
2. **Classification (Andrew):** 171 is a rubric exercise, so it's a course map. 181 is a new sheet
   type, numbered 31 (next free number). 173 is the planned 22 proposed sheet.
3. **22b keeps the slide's 1″ = 12′ scale** (5/3 × the lot drawing), not 22's 1″ = 5′. The design
   spans the whole netted enclosure and the fruit row, which don't fit at 1″ = 5′. Widening 22 to
   match is a later option.
4. **22b and 31b use `state=proposed`; C06 uses `state=current`.** All three now point at the site
   file's own base map and `Lot 86 / site-legend`. The pasted instances pointed at an older
   published version, from before the 2026-10-22 boundary correction and legend audit, so the
   legends now read 103–110 ft and 18,705 ft². The woodland (Theme 5) ellipses on 31b and C06 run
   past the corrected rear line, like Theme 5 on 21b; left as drawn.
5. **Proposed base map: the new shed moved** to the NE end of the fruit row, outside the netting
   (base map 1238, 548), following the Lesson 8 brief §4.2: the 10 × 10 shed replaces the 10 × 8
   plastic shed. 22b's hand-drawn shed was deleted; the base map draws it now.
6. **Keys** are `map-key-shell` instances holding the slides' original `map-key-row` instances in
   the Rows slot: 421 px rows (two columns) on 22b and 31b, 874 px (one column) on C06. The slot's
   wrap gap is 8 on 22b and C06 so the key clears the legend and the tow-lane label.
7. **Plants on 22b are `Vegetation` (Grayscale) instances** with their fills bound to the same
   `layer/*` variables, as on 17a: trees as Deciduous Tree, shrubs as Shrub, herb rings as
   Perennial, bramble rows as Hedgerow. They stay on 22b until the design settles and the plants
   get P### IDs; then they move into the proposed base map.
8. **Colors bound to the library:** enclosures `coral/Shade` stroke with the `coral/Tint/25` fill
   style; kennel door `coral/Shade`; woodland `sage/Tint/25`; stone wall `charcoal/Base`; tunnel
   `Black`; nursery bed `land/ground`.

**No library match (for Andrew's toolkit review after the lesson).** These stay as shapes local to
the sheets, bound to library colors:

| Element | Sheets | Drawn as | Notes |
|---|---|---|---|
| Netted enclosure / exclusion line | 22b, 31b, C06 | dashed rectangle, `coral` | Boundary-outline component with netting, temporary-fence, exclusion variants? |
| Gates (front, back) and kennel door | 22b | filled bars | Gate component with width and orientation? |
| Netting posts + work lights | 22b | 12 px squares + 10 px circles | Post component with a light toggle? Could serve the bat pole. |
| Rotation tunnel, walkway | 22b, 31b | dashed vectors, `Black` | Movable/temporary line style. |
| Swale | 22b | 6 px vector, `cobalt/Shade` | Water line style next to the flow arrows. |
| Rain barrel | 22b | circle, `cobalt/Shade` | Water storage point. |
| Nursery bed | 22b | rectangle, `land/ground` | `structure` instance, or a bed component? |
| Old stone wall | 31b | dashed 10 px vector, `charcoal/Base` | Wall line style. |
| Groundcover patch | 22b | rectangle, `layer/groundcover` | `Vegetation` has no groundcover type. |
| Groundnut, maypop | 22b | `Vegetation` Perennial, `layer/vine` | `Vegetation` has no vine type (grapes use Perennial too). |
| Songbird / woodland habitat areas | 31b | ellipses, `sage` | Same drawing as 21b's theme areas; a shared area overlay? |

Still to do: publish the site file, then add 22b and 31b to the Lot 86 Map Set deck (duplicate a
slide, swap its instance). After Lesson 8 is graded, swap PDC deck slides 171, 173 and 181 to
instances of C06, 22b and 31b.

### Lesson 9 concept plan sheets (2026-11-14)

Thirteen sheets in Map Set › Property – proposed, all on `state=proposed`:

| Sheets | What they show |
|---|---|
| `32b`–`37b` | Concept plan overviews: integrated, water, zones & access, vegetation, structures & energy, soil & animals |
| `32.1b`–`37.1b` | Detail views of the same six, in the same order. They place the crop views C, D and E (base map views spec) |
| `21.1b` | Thematic area, formerly `C06` (Lesson 8) |

1. **Layers come from the base map.** Each sheet turns on one of the concept plan groups in
   `Lot 86 / base map` through its boolean properties. See the base map views spec, "Frame and
   keys", item 4. Recording the properties here waits until the sheets settle.
2. **Keys are local frames** built from library `map-key-row` instances, as the **Key** section
   asks. Converting them to the library key shell is a logged cleanup.
3. **Zones are 1 and 2 only.** Lot 86 dropped Zones 3–5 on 2026-11-14; the five Lesson 7 themes
   are now called regions. The library's `Zones – Current` key variant still lists Zones 1–5, a
   known follow-up.

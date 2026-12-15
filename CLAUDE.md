# ccgarden

Renders local Claude Code session history as an animated SVG garden.
Zero runtime dependencies — stdlib + sqlite3 only. Python >= 3.12, `uv`.

## Pipeline

`~/.claude/projects/**/*.jsonl` → `claude_stats.py` → `~/.claude/ccstats.db`
→ `data.py` → `render.py` → `~/.claude/ccgarden.svg`

Three modules, each a stage; keep them in that order of dependency
(`render` never touches sqlite, `data` never parses JSONL).

- `src/ccgarden/claude_stats.py` — parses transcripts, prints the terminal
  report, and writes daily snapshots into sqlite. Entry point `ccstats`.
- `src/ccgarden/data.py` — reads the db back out into `GardenData` (single
  frame) and `GardenTimeline` (per-day cumulative frames). Pure dataclasses.
- `src/ccgarden/render.py` — turns those dataclasses into SVG strings.
  `render_svg` for a static garden, `render_timeline_svg` for the animated
  timelapse (the CLI's `--tree`).
- `src/ccgarden/plot_species.py` — the plot's plant catalog (one
  top-down drawing per species) and `assign_species`, which maps each
  model/effort combo to a plant from its family's pool.
- `src/ccgarden/render_plot.py` — the default renderer: a top-down
  kitchen garden from the same dataclasses. `render_plot_svg` (static)
  and `render_plot_timeline_svg` (replay + scrubber, `--poster`).
  Shared SVG/animation helpers live in `render_utils.py`.
- `src/ccgarden/__init__.py` — the `ccgarden` CLI: record → load → render →
  write → open in browser (WSL-aware via `explorer.exe`).

## Data model

sqlite tables are all day-keyed and idempotent per day (`INSERT OR REPLACE`
on a `day` primary key), so re-running any day is safe and backfills via
`ccstats --record --since ... --until ...` are re-runnable:
`daily_totals`, `daily_repo_usage`, `daily_model_usage`,
`daily_model_effort_usage`, `daily_tool_usage`, `daily_effort_usage`,
`daily_hour_usage`.

`data.py` loads raw per-day rows then runs a `_cumulative_*` pass — for
every *shape*, the renderer receives cumulative values, since the garden
only ever grows. Adding a new shape means: new daily table → `_load_*` +
`_load_*_days` + `_cumulative_*_days` → new field on
`GardenData`/`GardenTimeline` → a `_render_*` and `_render_timeline_*`
pair → legend icon + entry.

Two channels are deliberately **not** cumulative, because they describe
the day rather than the total: `daily_nightness` (share of that day's
prompts typed after 21:00, which drives the sky) and `daily_vitality`
(decays with days since you last worked, which drives both the season and
the rain — `_rain_intensity` inverts vitality back into days away, so the
thresholds are in days rather than in a raw vitality number). Vitality
is the only value in the whole pipeline that can fall. Because the db only
holds days you actually worked, `_with_dormant_days` inserts all-zero
frames across every gap ≥ 4 days so a lapse has somewhere to be visible —
one per missed day up to `DORMANT_FRAMES_MAX`, then sampled across the
span, so a sabbatical costs no more frames than a fortnight but still walks
the calendar. Those frames carry no rows in any other table, so every
cumulative shape correctly holds its value there instead of growing. The
renderer then holds each of them `DORMANT_FRAME_DWELL`× longer than a
working day, and the day you come back on `RECOVERY_FRAME_DWELL`× longer
(`_weighted_key_times`, and `_timeline_duration` takes that total weight
rather than a day count so the dwell adds runtime instead of stealing it)
— frames are the timelapse's unit of time, so that's what gives a lapse
and its rain weight on screen, and going away and coming back have to
take comparable time or the recovery reads as a glitch.

Fruit is the one shape that does not walk the timeline. Skill counts are
cumulative like everything else, but `_render_timeline_fruit` reuses the
static `_render_fruit_on_branches` wholesale and fades the entire crop in
over the last `FRUIT_RIPEN_FRACTION` of the replay — fruit reads as the
harvest a finished garden is carrying, and ripening it day by day put
full-grown fruit over a tree still rising out of the soil. Placement goes
through `_fruit_position`, which samples the *same* area-weighted foliage
blobs as `_leaf_placement` at an inset radius, so no fruit can land in
bare sky past a branch tip.

Skill usage (the tree's fruit) comes from two places in a transcript and
both are needed: `Skill` tool calls, and `/name` prompts. The second is
only distinguishable from a built-in like `/clear` by tag *order* —
skill- and plugin-backed commands emit `<command-message>` before
`<command-name>`, the CLI's own built-ins emit the name first
(`slash_command_skill`). Counting only the tool call misses ~70% of them.

New tables must be tolerated when absent — `daily_hour_usage` postdates the
first released schema, so its loaders check `_table_exists` and degrade to
"no opinion" rather than raising on an older db.

Seasonal colour is applied through **shared paints**, not per-element
fills: leaves reference `url(#leafPaint{n})` and the canopy uses
`canopyGradient`, so ten `stop-color` animations in `<defs>` recolour a
canopy of thousands of leaves. Never give a leaf its own colour animation.
Motion follows the same rule: in the timeline, leaves hang off one
`foliage-anchor` per canopy blob (translate along the growing limb) with a
`foliage-spread` scale inside it (the canopy radius), so a leaf is static
markup: a `<use>` of one of the `leafShape{n}` drawings in `<defs>`, one
per colour. A per-leaf `animateTransform` was 6k+ SMIL timelines and
made the tree replay crawl in the browser.

## Rendering conventions

- SVG is built by string concatenation, not a DOM library. All user-derived
  text must go through `_escape_xml` / `_title`.
- Every visual dimension is driven by a module-level saturation constant
  (`*_SATURATION`) plus a min/max pair, so growth curves flatten instead of
  running off-canvas. Tune the constant, don't special-case the data.
- Animation is declarative SMIL (`_animate_tag`, `_animate_transform_tag`)
  over `_key_times` — no JS timers. The scrubber and tap-tooltip are the
  only inline-script parts. Pass `smooth=True` only for channels that sit
  still for days and then swing (rain, season, sky): those get eased
  `calcMode="spline"` segments, while geometry stays linear, since easing
  every day of steady growth turns it into a pulse.
- Idle motion (wind) is **CSS keyframes, never SMIL** — same compositor
  reason as the birds' drift. `_wind_style` emits every keyframe once and
  `_wind_group` opens a phase-shifted group per element; each one must
  carry `transform-origin` (with `transform-box: view-box`) so a limb
  hinges at the trunk and a sunflower at the soil. Never put a wind class
  on an element that already has a `transform` attribute or an
  `animateTransform` — CSS transform wins over both — always nest a new
  group. Wind runs on its own clock, so a finished, paused or scrubbed
  replay is still alive. The legend is the one exception: its icons are
  the garden's own renderers, so `_wind_style` cancels every animation
  under `.legend` — a key is a table, not a scene.
- A lapse freezes every cumulative shape *by definition*, so it is the
  one stretch that has to be carried entirely by non-cumulative channels.
  Four do it: the sun keeps crossing the sky (both `x` and `y` in
  `_sun_day_values` are keyed to the *replay's* elapsed fraction — the
  `key_times` themselves — not to any statistic, which is the only reason
  anything in the sky still moves when the totals are frozen), the sun
  dims behind the weather (`_sun_storm_opacity`), the rain falls, and
  `_render_storm` blows — gusts, tumbling leaves, scud and lightning, on
  `_storm_opacity` (the rain intensity square-rooted, so a short gap's
  faint drizzle still gets visible wind). Idle wind alone can't cover it:
  its periods are tens of seconds and a lapse is a few.
- Tokens set where the sun *ends up* (`_sun_position`) and how big it is,
  never the pace along the path — and `_sun_sweep_x` clamps the path's two
  endpoints against the final radius rather than clamping each frame, so
  the sun does not crawl through whichever end its halo overhangs. Speed
  must come out constant in px per second of replay, not per frame: frame
  times are deliberately uneven.
- Sun and moon are one body: `_render_sky_body` draws both at the same
  point and cross-fades them on nightness (`_sky_body_opacities`), so the
  sweep is continuous across a night. Both are dimmed by the same storm
  factor — cloud thick enough to swallow a sun swallows a moon too.
- Frame pacing is not uniform, and weather is why: `_frame_weights` adds
  `WEATHER_SWING_DWELL` × the change in `_weather_load` (sky + rain +
  smothered sun) to any frame, so a day that repaints the whole canvas
  gets the seconds that change needs instead of slamming through in one
  ordinary day's slot. Never damp the data to smooth a transition — give
  the frame more time.
- The timeline starts on a synthetic empty day (`_with_seed_day`) and every
  shape is sized through `_grown_size`, which is zero — not the min — before
  a shape's first day of data, so the timelapse grows out of bare ground.
  Values animated as `d` must stay interpolable (a degenerate path, never an
  empty one) or SMIL falls back to discrete step-per-day snapping.
- Layout is deterministic given the data: positions come from seeded/derived
  jitter helpers, never `random` at render time, so the same db renders the
  same garden.
- Anything drawn *inside* the trunk has to grow with it, not just appear
  in it. The day rings are laid out at the trunk's final width and the
  whole group is scaled horizontally about `TRUNK_CENTER_X` per day
  (`_render_timeline_rings`) — `_half_width_at` is linear in the base
  width, so one shared scale fits every ring, where an animated `d` per
  ring would be O(days²) of path data.
- The tree's *height* is not in any path. Trunk, rings, branches and
  leaves all sit inside one group scaled uniformly about
  (`TRUNK_CENTER_X`, `GROUND_Y`) per day (`_render_tree_growth` /
  `_tree_growth_scales`), so the whole tree rises out of the soil for
  O(days) of animation values instead of every path being re-emitted at a
  new height. It composes with the trunk's width curve — that curve is a
  full-grown trunk's width, the scale is what makes early days a sapling.
  The scale is uniform, not vertical-only: stretching y alone gives a
  stubby full-width stump hung with elliptical leaves.
- Shapes stay off each other: clouds honor the tree keepout, birds check
  `_clear_of_sun`, bushes use `_bush_footprints`. Preserve those checks when
  moving things.
- The tree's skeleton is **limbs, not repos**. `_plan_limbs` apportions at
  least `MIN_LIMBS` limbs across the repos and keeps splitting the busiest
  past that until no limb carries more than `LIMB_MAX_SHARE` of the tree,
  and `_limb_share_of` cuts each repo's totals on cumulative boundaries so
  its limbs sum back to the repo exactly — leaf counts still equal
  `sessions * LEAVES_PER_SESSION`. Both renderers derive limbs from the
  *final* totals so the timelapse ends on the static tree. A repo that
  isn't split keeps `key == repo`, so a wide garden is unchanged. Anything
  seeded per-branch (placement, bow, collar, foliage) must seed off
  `limb.key`; anything user-facing (titles, `data-repo`) off the repo.

## Plot conventions (`render_plot.py`)

- One light source, top-left: every cast shadow goes through the
  `softShadow` filter, whose `feOffset` is the sun. Don't offset a
  shadow by hand — the timeline animates that `feOffset` so every
  shadow swings at once.
- Beds are a squarified treemap. Minimum sizes go in *before* the
  layout (`_floored_metrics`); growing a bed afterwards pushes it past
  the fence. Everything above the fence is listed in `_feature_boxes`.
- Plants are planted in blocks, not as a carpet: `_plant_layout` cuts
  a bed along its long side into one strip per busy species (plus one
  shared strip for species with under a row of plants), a
  `PATCH_GAP` of bare soil between strips. `PLANT_OVERLAP` < 1 on
  purpose — soil must show between plants, or it reads as wallpaper.
  Plant size is garden-wide (`PLANT_BASE_SIZE` × effort × the
  species' own `SpeciesArt.scale`, e.g. corn stands taller), never per
  bed: a quiet bed spaces its plants out instead of growing them big.
  Spacing is per strip (`BedPlanting.spacings`), floored by the
  strip's biggest plant, so high-effort blocks keep soil between
  plants without thinning their neighbours.
- Name tags come from `_bed_tag` (one source for text, font, place,
  turn); a name that fits neither way is cut with `…` — the tooltip
  keeps the full name.
- In the timeline, plants and flowers *grow* (`_grow_about`: scale
  about their own centre), never fade in: plant *i* sprouts at its
  share of the bed's sessions and fills out over `SPROUT_SPAN`.
  Bench tools lengthen too (`ToolGrowth` → `_tool_growth`: handle
  `y2` plus a head riding the tip), ranked by final totals so the
  slots never reshuffle mid-replay.
  Weeds are the lapse's crop: `_bed_weeds` seeds `WEED_MAX` spots per
  bed, the static render draws the first `_weed_count(vitality)`, and
  the replay grows weed *k* on days that count passes *k* and pulls
  it when you're back.
- Sprinklers are the weeds' opposite: per bed, not garden-wide, and
  they mark *recent* work. `RepoBranch.idle_days` (static, days to
  today) and `GardenTimeline.branch_idle_days` (per frame, on the
  calendar -- a sampled lapse still counts every day) feed
  `_sprinkler_strength`, which fades linearly to off at
  `SPRINKLER_DAYS`, times how *much* you worked it: sessions in that
  window (`recent_sessions` / `branch_recent_sessions`) through a
  saturating curve on `SPRINKLER_SATURATION`. So a one-session poke
  gets a small spray and damp soil, a busy week a soaked bed. Recency reads mainly through the soil: a
  `bed-wet` overlay under the plants, darkest the day you work the
  bed and drying out across the window. `_sprinkler_grid` puts one
  head per cell (capped at `SPRINKLER_MAX_HEADS` by widening cells),
  stood in the bare soil nearest the cell's centre (`_bare_spot`, off
  the bed's `_plant_layout`), each reaching its cell's corners so the
  whole bed is covered, and
  the spray is clipped to the soil. The replay grows each head via
  `_grow_about` (zero only when off); the jet's turn is CSS
  (`ccp-spin`, `fill-box` pinned to the head by an invisible
  full-reach circle), so it keeps turning when the replay is paused.
- Plant rows run along each strip's long side (`_hex_rows`), and
  `_bed_furrows` lays one drill under every row from the same
  `_bed_planting`, so a plant always sits in a furrow. `lines_added`
  sets how *deep* the furrows read (`_furrow_depth`), not how many.
- Bed dressing is seeded, never random: `_bed_wood` gives each bed
  its own weathering off the repo name; stepping stones are laid down
  the gutter centre lines (`_gutters` → `_stepping_stones`); a
  seed-packet stake (`_row_markers`) heads each single-species block,
  and only for real combos. In the timeline a stone appears with the
  first of the two beds its path joins (`Stone.repos`), so no path
  leads between beds that aren't dug yet.
- Static and timeline share every drawing function
  (`_render_bed_body`, `_plant_layout`, `_render_flower`,
  `_signboard`) and lay out from final totals, so the replay ends on
  the static render.
- Plant sway is a CSS animation *inside* the plant `<symbol>`s, so it
  moves every `<use>` at once; three copies on different clocks
  (`SWAY_VARIANTS`) stop a bed moving in step, and `-still` copies
  serve the legend (a `.legend` selector can't reach into a `<use>`).
- One plant species per model/effort combo, from a per-family pool
  (`FAMILY_POOLS`: Opus fruits and veggies, Sonnet leafy greens, Haiku
  herbs). Each pool is in the owner's order of preference: the
  family's busiest combo, by *final* totals, gets the first plant, the
  next busiest the second. Reorder the pool to change favourites. A
  replay never swaps plants mid-way; a later render can, if usage
  ranks change. Assignment is garden-wide (`_garden_species`), so a
  combo is the same plant in every bed and the legend. Only species in
  use get symbols.
- Tooltips are `<title>` text, one item per line (`\n`); the tap
  tooltip script splits them. A bed's `data-plants` lists species +
  tint for its last lines, so the tooltip draws each plant's `-still`
  icon. Every plant `<use>` carries `data-species`: hovering a
  `.legend-plant` dims the rest via CSS `:has` (no script). No `$`
  anywhere — cost is notional.
- Tests parse the output as XML and check every `url(#…)` /
  `href="#…"` resolves — keep both passing when adding defs.

`cartoon` is an optional external binary. Every failure mode (missing,
non-zero exit, timeout, unparseable) must degrade to "no birds", never
an exception.

## Working here

```sh
uv sync
uv run pytest
uv run pytest --cov            # line coverage; CI fails below fail_under in pyproject.toml
uv run ruff check .
uv run ruff format .
uv run ccgarden --no-open     # regenerate without launching a browser
```

Pre-commit runs ruff-check, ruff-format, and pytest (via the `git-a-grip`
hook repo) plus gitleaks — commits fail on any of them, so run them first.

Style: ruff with a broad select set, line length 79, single quotes,
annotations required on non-test code (`ANN`). Tests relax `ANN`/`PLR2004`.
Private helpers are `_`-prefixed; the public surface is `main`,
`load_garden_*`, `render_*svg`, and `print_report`.

Tests mirror the modules (`tests/test_{claude_stats,data,render,cli}.py`)
and are pure-unit — they build dataclasses directly and assert on geometry
and on substrings of the emitted SVG. Follow that: no filesystem or db
fixtures beyond `tmp_path`, no golden-image comparison.

To eyeball a change, render to the scratchpad and screenshot it headless
(`google-chrome --headless --screenshot ... file://...`) rather than
diffing SVG text by hand. `--virtual-time-budget` **hangs** on this
document — infinite CSS animations mean virtual time never idles. To see
a chosen moment, inline the SVG into a scratch HTML file and, in a
script, `pauseAnimations()` + `setCurrentTime(t)` for SMIL and
`document.getAnimations().forEach(a => {a.pause(); a.currentTime = p})`
for the CSS wind. Two shots a quarter-second apart, pixel-diffed, are
the only reliable way to answer "does anything actually move here" —
that is how the dead frame in the middle of a lapse was found.

## Release

Bump `version` in `pyproject.toml`, tag `v*`, push the tag — the
`Publish to PyPI` workflow builds with `uv build` and publishes via
trusted publishing.

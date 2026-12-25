# Line Chart

**Best for:** continuous trends over time or a sequential index — signups over weeks, revenue by month, latency over releases. Use when the direction and rate of change between points is the primary message.

Four variants share this file's colour, labelling and verification rules and have their own detail files (see Detail Files). Read the variant's detail file before drawing it:

- **Slopegraph:** change between exactly two comparable states across 4–10 series; direction, steepness, crossings and rank change, with both endpoint values printed.
- **Ridgeline:** one distribution per series, 3–12 ridges stacked at a fixed pitch with deliberate overlap; the silhouette is the story.
- **Streamgraph:** a total and its composition across 3–24 periods in 2–6 layers, centred on a symmetric baseline so the envelope height is the total.
- **Bump chart:** rank movement across 3–6 ordered snapshots for 4–8 series; position only, magnitude deliberately traded away.

## Layout conventions

- **Plot area margins:** left 80px, bottom 60px, top 40px, right 40px — inside `0 0 1000 500` viewBox.
- **Points:** 4–12 data points. Fewer → consider a summary stat; more → aggregate into periods.
- **X-axis:** evenly spaced time/index labels below the plot. Use Geist Mono 8px, centered on each point x.
- **Y-axis gridlines:** 4–6 horizontals at regular intervals. Same faint treatment as bar chart.
- **Lines:** `<polyline>` with `fill="none"`. Focal series `stroke-width="1.8"`, others `"1.2"`.
- **Vertex dots:** only on the focal series (`r=4`, filled). Other series: line only.
- **Area fill (optional):** `<polygon>` closing back to `y=420` (x-axis baseline) at 0.08 opacity. Use for the focal series only when the area meaning is important.
- **Multi-series:** up to 5 series. Focal = `accent`. Others = `series-1`, `series-2`, `series-3`, `series-4` from style-guide.md. Apply series palette in order — don't skip. (The four variants do *not* use this palette; see Shared variant rules.)
- **Legend:** horizontal strip at the bottom, one entry per series. Key = a 24px line plus its dot, so the key shows stroke weight — this is what `example-line.html` ships.

### Polyline pattern

```svg
<!-- Focal series -->
<polyline points="x0,y0 x1,y1 x2,y2 ..."
          fill="none" stroke="#eb6c36" stroke-width="1.8" stroke-linejoin="round"/>
<!-- Dots at each point (focal only) -->
<circle cx="x0" cy="y0" r="4" fill="#eb6c36"/>

<!-- Non-focal series -->
<polyline points="x0,y0 x1,y1 ..."
          fill="none" stroke="#7c8f6f" stroke-width="1.2" stroke-linejoin="round"/>
```

## Anti-patterns

- More than 5 series (visual mush — reduce or split).
- Lines that don't start at a shared zero baseline unless explicitly annotated.
- Smoothed/spline curves when the underlying data is sampled — polyline is honest.
- Dots on every series when there are 4+ series (only focal gets dots).
- Y-axis that doesn't include zero when the absolute magnitude matters.
- Connecting discontinuous data segments without a visual gap.

## Shared variant rules

Slopegraph, ridgeline, streamgraph and bump chart depart from the parent in the same ways. Each variant's detail file gives its layout, honest-data rule, declaring-the-values code, checker coverage and anti-patterns; the rules here hold for all four unless that file says otherwise (streamgraph's ramp and legend keys differ).

### Colour

- **One accent, and an `ink` opacity ramp for everything else** — not the series palette. In the parent chart hue is the only way to follow a series across eight x-positions, so `series-1`…`series-4` earn their place. In the variants every series is named at its ends or in the legend, so hue would be a second encoding of something the labels already carry, and it would spend the one-accent rule for nothing.
- **The ramp runs 0.80 → 0.62** for data strokes, ordered as each detail file states; streamgraph area fills run lighter (see its file). The hard floor for a data stroke is **0.53** — that is where an `ink` stroke crosses 3:1 against light paper (0.53 measures 3.03:1, 0.52 measures 2.95:1). The shipped ramp bottoms out at 0.62 (3.84:1) rather than hugging the floor, because a ramp whose lightest member is only just legible has no room left to add a series.
- **The ramp separates the ends of the range, not adjacent members** — 0.80 and 0.74 are not distinguishable at 1.2px in the line variants. It helps trace one line through a crossing; it must never be the only way to tell two series apart. That is the labels' job.
- **The accent marks the editorially focal series, not the best, biggest or winning one** — each detail file gives its shipped example.
- **Focus is carried by stroke weight, not tone** — 2.4px focal against 1.2px in slopegraph, ridgeline and bump chart (streamgraph layers are fills bounded by the 1px `paper` hairline). Check the token you actually ship: `accent` measures **2.86:1 on light paper** and 5.21:1 on dark, so on light paper the focal line has *less* contrast than the ink ramp it is meant to dominate, and weight is the only cue that survives both skins and greyscale.
- **Be honest about what that leaves.** 2.86:1 is below WCAG 1.4.11's 3:1 floor for a graphical object, and a heavier stroke does not raise a contrast ratio — it only makes the mark easier to find. The focal line clears the bar on redundancy rather than on contrast: its position and its labels (`ink` at 11.8:1, `muted` at 6.1:1) carry the data, and its accent adds only *which series is focal*, which the legend states in words and the stroke weight repeats. Nothing rests on the accent alone. This is a property of the skin's accent token on light paper, not of any variant — the focal bar, the focal line and the focal treemap cell inherit it too, so fixing it properly means changing `accent` in style-guide.md.
- **Labels stay `ink` (names) and `muted` (values, ranges, totals) wherever they are printed, including for the focal series.** Accent text at 9–11px misses AA on light paper at that same 2.86:1; a focal value label in accent is the most common way to fail contrast while looking deliberate. No text in `soft` either (3.48:1 on paper).
- **Legend wording must be skin-neutral: "strongest tone", never "darkest" or "darker".** The ramp is ink-at-opacity, so the top of it is the darkest line on light paper and the *lightest* on dark. A legend that says "darker is higher" ships false in one of the two skins — and it renders perfectly in both, so only reading the dark file catches it.

### Honest geometry and binding

- **Never move data to fix legibility.** Do not nudge an endpoint, baseline, vertex or rank row to open label room, tame smoothing overshoot or separate coincident series. Crowded labels are data: they crowd because the values are close. Each detail file states the variant's version of this rule and what to do instead (drop and say so, merge, increase pitch, state the domain).
- **State the calibration in the source line** — domain bounds (slopegraph), amplitude and that height is share not volume (ridgeline), zero-sum baseline, scale and bucket size (streamgraph), ranking key and tie-break (bump chart).
- **Every visible string that carries meaning is bound to an attribute stating the same thing**, and the drawn geometry declares its values in data attributes (`data-from`/`data-to`, `data-bins`, `data-values`, `data-ranks`). An unbound string is a place the figure can lie while every geometric check stays green; a series whose label goes missing must stay in the verified set, with the missing label itself reported. Each variant takes its own attribute vocabulary so no checker claims another variant's file. The detail files give the exact bindings and what omitting each one costs.
- **No `transform` on verified geometry, bound labels, an ancestor `<g>`, or in CSS.** The checkers (`scripts/verify-slopegraph.py`, `verify-ridgeline.py`, `verify-streamgraph.py`, `verify-bump.py`) read raw coordinates, so a transform moves the rendered mark away from the number that was verified. Transforms are rejected rather than resolved; bake offsets into the coordinates. A rotated axis caption is fine — it is neither verified geometry nor a bound label.
- **No gridlines in any variant.** Endpoint values, baselines, the envelope or the dots already carry the reading; each detail file gives its reason.
- **4px grid** applies to designed constants — axis positions, gutter edges, caption baselines, legend rows. Data-scaled `y` values are exempt; snapping them would move the data. Bump-chart vertices are the exception: rank is ordinal, so every vertex lands exactly on the grid. The house legend rhythm (rule at `y=462`, `LEGEND`/source baseline at `478`, key text at `496`) is off-grid and stays that way, because every chart type shares it — matching the rhythm beats matching the grid.

## Examples

Each type has three named examples — minimal light, minimal dark, full editorial: `assets/example-line.html`, `assets/example-line-dark.html`, `assets/example-line-full.html`, `assets/example-slopegraph.html`, `assets/example-slopegraph-dark.html`, `assets/example-slopegraph-full.html`, `assets/example-ridgeline.html`, `assets/example-ridgeline-dark.html`, `assets/example-ridgeline-full.html`, `assets/example-streamgraph.html`, `assets/example-streamgraph-dark.html`, `assets/example-streamgraph-full.html`, `assets/example-bump.html`, `assets/example-bump-dark.html`, `assets/example-bump-full.html`. In this install (checked 2026-12-15) `assets/` holds only templates, icons and index, and there is no `scripts/` directory, so treat the example and checker names as the spec to build to, not as files on disk.

## Detail Files

- `references/type-line-slopegraph.md` — slopegraph layout (axes, gutters, domain), same-scale/same-origin honest-data rule, declaring-values code and binding table, anti-patterns. Open with `muse.read` when drawing or checking a two-state slopegraph.
- `references/type-line-ridgeline.md` — ridgeline layout (pitch, bins, gutters), one-amplitude and baseline rules, fills, declaring-values code, anti-patterns. Open with `muse.read` when drawing or checking stacked distributions.
- `references/type-line-streamgraph.md` — streamgraph layout (symmetric baseline, stack order, smoothing), zero-sum/scale/bucket rules, its lighter ramp and rect legend keys, declaring-values code, anti-patterns. Open with `muse.read` when drawing or checking a total-and-composition stream.
- `references/type-line-bump.md` — bump layout (rank grid, gutters, label placement), ranking-key/tie-break and gap rules, declaring-values code, anti-patterns. Open with `muse.read` when drawing or checking rank movement across snapshots.

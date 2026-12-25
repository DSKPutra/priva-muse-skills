# Textures — implementation detail (original recipe)

The procedural recipe as written in the study: painter parameters, `world.ts`/`build.ts`
changes with water and sky shaders, and the prototype check. It has since been installed
in `../../templates/bridge/` and tuned there (deck fills, stone palettes, `cobbleHD` at
2048, 5-stop sky, iron material, cloud palettes from the look presets), so **current
values live in that code, not here**. Line numbers in the detail files are the study-time
files. Targets and acceptance checks: `textures.md`.

## Stack and install

three.js 0.175, Lambert materials, CanvasTexture via `ctex`. All painters use
`ctex(key, w, h, (g, r) => ...)` and `rng` exactly as `paint.ts` does, need no images, and
passed `tsc --strict`. Original install: paste the helpers (`U`, `wrapX`, `wrap2`, `rr`,
`blotch`, `grain`, `nail`) and the painters into `paint.ts` with the local `ctex`/`rng`
import. All painters tile seamlessly in x, and scattered marks also wrap in y.

## Painters at a glance (original values)

Exact colours and stroke counts are in the recipe detail file; the full code is in the
paint-recipe detail file. Where the installed code differs, the code wins.

| Painter | Canvas | Covers | Design |
|---|---|---|---|
| `planksHD()` | 2048² | 2 m × 2 m, 8 boards of 0.25 m | Board fills L* 75–82 (use the lighter set under Shot-level rules with today's pipeline); 5 drift blotches and 10 grain strokes per board; knot on 35% of boards; sunlit/shaded lips; 1 butt joint per board with nails, joist nails every 1 m; 8 px gaps, about 4% of the pitch |
| `beamHD()` | 1024×512 | 3 m × 1 m | 7 timbers (0.143 m), mid-brown fills, 6 grain strokes, top lip, bottom shade, seams, one joint per timber with 2 bolts |
| `stoneHD(key, cols, mortar)` | 1024² | 2 m tile, 0.25 m courses | Running bond, blocks 200–360 px, joint 7 px (5.5%), bevels, 16 speckles per block, cracks on 15%, per-block ±7% tone. Tower/wall/cope/church palettes differ — see detail file; installed palettes have since been tuned |
| `cobbleHD()` | 1024² originally, **2048 installed** | 4 m, 24 courses of 0.167 m | Setts 48–72 px, sand joints, light top-left / dark bottom-right gradient, no rim |
| `roofHD(col, slate)` | 1024² | 4 m, 0.25 m courses | Tiles 77 px (slate 52), ±10% tone, pan gradient, thin joint, lip light, course shadow, **no INKL outline** |
| `grassHD()` | 1024² | 4 m | Base #73b23d, 16 soft patches, 1400 V-tufts, 12 flowers |
| `facadeHD(key, wm, hm, o)` | 96 px/m, cap 2048 | Same options as `facade()` | Plaster blotches, hairline cracks, 0.45 m plinth; timber #6e4a30, 0.18 m, with posts; windows 0.85×1.25 m with white trim, blue-violet glass, 2 diagonal glints, curtains on 35%, louvred shutters; brick at true size 0.25×0.085 m |
| `waterNear()` / `waterFar()` | 1024² data texture (R crest, G trough, B glint) | 8 m and 40 m tiles | Short deep arcs (18–44 px, random rotation), trough under crest; near 28 arcs/5 glints, far 220 arcs/30 glints. Set `colorSpace = THREE.NoColorSpace` |
| `cloudHD(seed, pal)` | 1024×512 | One sprite | 6–9 lobes biggest in the middle plus a crown; 3 blurred layers (underside, mid, lit shifted up-left); flat soft bottom. Original `CLOUD_DAY`/`CLOUD_GOLD` palettes in the detail file; installed palettes come from the look presets |
| `chainHD()` | 256×1024 | 4 faces × 2 m | Face-on rings with highlight arc and glint, edge-on links with stripe, on #262c3e |
| `SKY` | — | — | Original 4 stops by elevation (day and golden) in the detail file; **installed sky is 5-stop** |

## Wiring into `world.ts` and `build.ts`

Full original shader code and palettes are in the recipe detail file. The load-bearing
points:

- **Deck top:** uv `ZS.flatMap((z) => [0, z / 2, 2.5, z / 2])`, material
  `lam("planksHD", () => ({ map: planksHD() }))`, then `map.anisotropy = 16` (WebGL clamps it).
- **Deck side:** its own `lam("deckSide", () => ({ map: beamHD() }))`. Do not swap `M.wood`:
  posts, ribs, rails and the sign use box UVs and the 7-timber layout would be wrong there.
  Lift `M.wood` itself in `beam()`: base `#6b4428` → `#a8743f`, strokes
  `rgba(40,22,12,.45) lw 2` → `rgba(85,48,20,.16) lw 2-3`. This keeps any wood above L* 25 in shade.
- **Materials:** `M.grass` = `grassHD()`, `M.cobble` = `cobbleHD()`, `M.wall`/`M.cope`/`M.tower`
  = `stoneHD(...)` with their palettes (detail file); `chainM` map is `rep(chainHD(), 1, 1)`.
  Original iron lift was `#2c2f36` → `#4b5468`; the installed iron material has since changed
  again — read `world.ts`.
- **Water:** Lambert material (transparent, opacity 0.9) patched in `onBeforeCompile`. The
  fragment shader mixes near/mid/far colours by the view ray's depression angle (1 at the
  horizon, 0 at 24° down, so the gradient spreads over the whole frame), samples the near
  marks at 8 m tiles and far marks at 40 m tiles blended over 25–90 m distance, drifts
  0.35 m/s along +x, and mixes trough ×0.6, crest ×0.7, glint ×(0.3 + 0.5f). Both mark
  textures get `NoColorSpace` and anisotropy 16. Per frame set `wTime` and the six colours
  from the light preset (original day/golden table in the detail file; those values were
  checked in the prototype preview).
- **Sky:** stops by elevation in place of `mix(hor, top, pow(h, .55))` (original 4-stop
  shader in the detail file; installed is 5-stop). Keep `L.fog` for fog, its colour near
  the horizon stop of the active preset (originally day #d8ecf7, golden #ffd08a).
- **Clouds:** build a set per light, swap the map per light, drop the `#ffd6b8` multiply
  tint (a tint cannot make the cool belly). Sprite aspect stays 2:1.
- **Buildings:** `facade(...)` → `facadeHD(...)` with the same options; `roof(col)` →
  `roofHD(col, slate)` and lift the roof palette towards the reference (original lifts and
  reference measures in the detail file; note the installed slate test uses the lifted
  slate hex, not the original `#5b6470`); church tower uses `stoneHD` with its own palette.

## Shot-level rules (for whoever tunes lights)

- **Sunlit deck:** L* 72–80 on screen.
  - Today's albedo-to-screen transfer, measured on the deck, is about **−8 L\* and +7 C\***:
    fills #c68a52 / #b97c46 / #d39a5f / #bf8550 (L* 62 mean) land at #b77a37 / #a46826 /
    #c28844 / #ac6d29 (L* about 54) in b_100 and b_380.
  - So unless the lighting or grade reports lift exposure, use the lighter fills
    `["#fdd3a0", "#f7ca96", "#ffdaa8", "#f2c48e", "#fad09b"]` (L* 82–89, C* 30–35). These
    should land at L* 74–81, C* about 40.
  - The default fills in the original `paint_recipe.ts` (L* 75–82) assume a neutral pipeline.
  - If the deck is still short, raise the albedo before the sun.
- **Shade:** timber at L* 27–35, deck shade at L* about 45, iron no lower than L* 19. Only
  ink and gap cores may go darker.
- **Painted lines:** 3–5 px at 1080, and at most half the ink outline's contrast.

## Acceptance checks after the first render

Re-run `scripts/measure_patches.py` / `water.py` / `sky.py` on the new stills.

| Check | Target |
|---|---|
| Deck sunlit board median | L* 72–80, C* 35–55, hue 70–78° |
| Deck gaps | FWHM 3.5–5 px near, ΔL* 40–48, ≤ 5% of the pitch |
| Water | Gradient spread over the whole water area (≥ 10 L* drop top to bottom); crest area far 1.5–5%, mid ≤ 1.6%, near ≤ 0.9%; marks aspect 3–6 |
| Sky, day | Top-of-frame C* ≥ 45 |
| Sky, golden | C* ≥ 40 on every stop, no grey midband |
| Clouds | 3 tones: underside L* 79–86, lavender hue 250–280°; edge ramp 8–20 px |
| Iron and chains | Darkest 10% at L* ≥ 18; bright band present |
| Mortar and tile joints | FWHM ≤ 4 px |

## Prototype check (CPU preview, `proto/views_inline.html`, 540×960, 4×4 supersampled)

**River**, camera 6 m above the water, pitch 8°, vfov 36°: day gradient top to bottom
#2e9dc8, #2591be, #1575a9, #0d5c8e, #0c5a8c; crest area far/mid/near 1.6/1.0/0.8% both
along and across the flow; 1.75 marks per 100² along, 1.64 across; width 10 px (p90
28–30), height 4 px, aspect 3–4; crest ΔL* +12.3 along, +12.6 across, golden +16.4
(before the crest was lowered to #d9a088). All inside the reference ranges in section 3.11
of `textures-measurements.md`. Mark width is at the low end, so widen the arcs by about
20% if they look small.

**Deck** from the 0.36 m lens: boards L* 74–76, gaps 2–4% of the pitch, gap depth 52 L*.
The gap core was then lightened to #66300f, which should bring the depth to about 45
(reference 40–48). At 0.5–0.9 m the gap FWHM is about 24 px, 3.2% of the pitch.

## Detail Files

- `~/workspace/custom-skills/cartoon-3d-short/references/reports/textures-implementation-recipe.md`
  — exact original painter parameters (colours, stroke counts, palettes), the original
  `world.ts` water and 4-stop sky shader code, the water colour table, and the original
  `build.ts` roof/stone palette lifts. Open with `muse.read` when you need an exact
  original value or shader, remembering the installed code in `../../templates/bridge/`
  has since been tuned.
- `~/workspace/custom-skills/cartoon-3d-short/references/reports/textures-implementation-paint-recipe.md`
  — part 1 of the original type-checked `paint_recipe.ts`: helpers and the deck, beam,
  stone, cobble, roof and grass painters, with reference-measurement comments. Open with
  `muse.read` only to recover that original code; for current values read
  `../../templates/bridge/paint.ts`.
- `~/workspace/custom-skills/cartoon-3d-short/references/reports/textures-implementation-paint-recipe-2.md`
  — part 2: the facade, water, cloud, chain and sky painters. Open with `muse.read` only
  to recover that original code.

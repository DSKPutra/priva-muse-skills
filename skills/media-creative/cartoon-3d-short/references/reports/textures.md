# Textures: reference surface painting vs ours, and how to paint ours procedurally

Measured study: 91 reference frames from 14 videos (99 crops; 79 + 14 surface patches, 40 line
profiles, 11 water regions, 17 sky spans, 11 cloud crops) against 61 of our bridge stills
(540x960 previews). Every pixel number is at 1080x1920 (reference scaled x1.5, ours x2; our edge
widths carry ~2 px of upscale blur). Hex is sRGB; L*/C* are CIE Lab (D65). Full method and
per-surface tables: measurements detail file (see Detail Files). Private study only; nothing
here was uploaded.

Status: the recipe this study produced is implemented in `../../templates/bridge/` —
HD painters in `paint.ts`, wired in `world.ts`/`build.ts` — and has been tuned there since
(deck fills, stone palettes, `cobbleHD` at 2048, 5-stop sky, iron material, cloud palettes
from the look presets). That code is the authority for current values. "Ours" below is the
pre-fix render measured in the study: the failure modes to recognise if they regress. The
original recipe, shaders and full painter code are in the implementation detail file.

## Bottom line

The reference paints every surface as a few flat colour fields. Painted lines (board gaps,
mortar, tile joints) are thin, about 3-5 px at 1080p. Sun and shade sit in a narrow, bright,
saturated range, and only big shapes vary in tone. There is no photographic grain (fine noise
hf 0.5-0.8; keep it clean). Pre-fix ours missed in five ways:

1. **Too dark.** Deck rendered at L* 50 against a sunlit target of L* 72-80 (measured
   reference medians 61-74). Iron and side beams at L* 3-7, where the reference never goes
   below L* 19.
2. **Too dull.** Sky C* 22-29 where the reference has 40-89. Golden sky a grey-mauve at C* 16-19.
3. **Lines too heavy and blurry.** Gaps and mortar 1.5-2.5x wider, 10-90 % edge ramps 4-6 px.
4. **Water texture wrong.** Ripple marks spread evenly at 4-12 % area, forming vertical
   streaks, no depth gradient.
5. **Flat clouds.** One flat tone; the reference uses three tones with a lavender underside.

## Ranked changes (what the recipe does, by visual impact)

Values below are the study recipe; where the template has since been tuned (sky stops,
palettes, fills), the template code wins.

1. **Sky gradient** (elevation stops, not a horizon/top mix). Sky covers 20-35 % of wide
   frames; ours was at half the reference chroma and golden was grey-mauve. Day stops
   #d8ecf7 (0°) / #8ccbf8 (3°) / #4aa3f2 (12°) / #2a7fe6 (30°+); golden #ffd08a / #ffad7e /
   #e9849a / #8c78c4, turning hue through coral and lilac instead of mixing blue to orange
   through grey. Fog colour sits near the horizon stop (day #d8ecf7, golden #ffd08a).
   Why ours was pale: `mix(hor, top, pow(h, 0.55))` with a level vfov-36° camera only sees
   elevations 0-18°, so the frame top was a 52 % mix and the saturated top never showed.
2. **River water** (depression-angle gradient shader + `waterNear`/`waterFar` mark textures).
   Water covers 20-40 % of river shots. Deep near, light cyan at the horizon; sparse
   horizontal crest/trough marks thinning toward camera (1.6 / 1.0 / 0.8 % far/mid/near in
   the prototype, not 4-12 %); no vertical streaks. Golden water saturated violet-blue, not
   dull navy #213b4e. Preset colours and shader: implementation detail.
3. **Deck planks** (`planksHD`, 2048 px / 2 m = 1024 texels/m, anisotropy 16). Sunlit boards
   L* 72-80 on screen (was 50); gaps half as wide and twice as dark, ~4 % of pitch; lit and
   shaded lips; grain never reads as a gap.
4. **Stone** (`stoneHD` towers/cope/quay, `cobbleHD`). Neutral lighter blocks (C* ~10,
   L* ~75 in sun); mortar a third thinner and much lighter (ΔL* ~18, not a #503f26 trench);
   polka-dot cobbles replaced with staggered setts, no rim.
5. **Iron and timber out of black** (`chainHD`, `beamHD`, lighter `beam()`, iron lifted from
   #2c2f36). Chains, anchorages and deck side beams rendered L* 3-7; reference floor is
   L* 19 outside ink lines. Painted highlight bands make reference iron read as metal.
6. `facadeHD` at 96 px/m: mid-tone glass, white trim, no heavy ink.
7. `roofHD`: no ink on each tile, lighter palette.
8. `cloudHD`: three tones, lavender underside, flat soft bottom, no outline.
9. `grassHD`: broad patches, sparse tufts and flowers (hue/level already matched).

## Painted lines vs geometry ink (1080p)

| Line | Reference FWHM / edge / ΔL* | Pre-fix ours |
|---|---|---|
| Plank gaps, near | 3.6-4.8 / 2.5-3.3 / 25-48 | 5.0-6.6 / 3.6-4.9 / 16-21 |
| Mortar | 2.8-4.5 / 2.1-2.9 / 14-21 | 5.4-9.4 / 4.0-5.7 / 13-22 |
| Tile joints | 3.3 / 2.7 / 10 | 9.4 / 5.7 / 15 |
| Clapboard | 3.0-4.1 / 2.2-4.0 / 15-19 | (none) |
| Geometry ink (for scale) | 4.1-5.8 / 2.7-3.8 / 23-55, #32221f / #4c3234 | (outlines report) |

Rule: painted texture lines are thinner and lighter than the ink outline — about 0.7-0.9x the
ink width and half its contrast — so surfaces never compete with silhouettes. Target 3-5 px
at 1080, at most half the ink contrast.

## Surface targets

- **Deck planks.** Sunlit reference #f8bb60 / #dea04b, #e28c29, #ffab49 (muted ship deck
  #cd9a66); median L* 61-74, C* 35-68. Shade bands #7d4e1c / #875c27; porch L* 45; golden
  dock L* 51, deck L* 35 (ours L* 20, 15-30 too dark). Board-to-board L* std 1.2-4.2 (ours
  5-6, a staircase of 4 fills); within-board grain std 1.3-2.6, broad and soft — dark bezier
  strokes at alpha 0.35 read as extra gaps. Gap core ~3.3 % of pitch, FWHM 4.6-5.5 %;
  FWHM 3.6-4.8 px near, 3.3-3.5 mid/far (gaps fade rather than thin), 7.7 extreme close.
  Gap colour #571e00-#6b2903, ΔL* 40-48 in sun (ours 16-21, half the contrast). Dock boards
  have a sunlit lip +4..+7 L* one side, shaded lip -3..-6 the other. Small dark nails, rare
  knot rings, butt joints; not 2 fixed nails per board.
- **Wood walls, hulls, beams.** Clapboard aqua #a0c5c5, lines #72a0aa / #57797a, FWHM
  3.0-3.1 px every 23-28 px, ΔL* 15-19; purple #7a3c70. Hull planks #d33414 / #b82e10,
  C* 77, almost no lines. Timber in shade/lamp #692c1a / #883b1c (L* 30), #642717 (L* 27).
  Our side beam #231001 (L* 6.7) was a flat black band, 20-25 L* darker than any reference
  timber, with no plank structure. `beamHD`: 7 timbers over 3x1 m, fills #a8743f family.
  Do not swap `M.wood` for `beamHD` (posts/ribs/rails/sign use box UVs); lift `beam()` itself
  (base #6b4428 → #a8743f, strokes to rgba(85,48,20,.16)) so wood stays above L* 25 in shade.
- **Stone, brick, cobbles.** Blocks #c2b2a5 / #9a8c7f + #f4e2c6 highlights, castle #cdbdb0,
  flagstones #c4b6b3, plaza #eadabc; C* 5-16, L* 60-73 (ours L* 52, C* 18.5: 10-20 darker,
  yellower). Mortar #87796c / #6c5b52 / #807270, FWHM 2.8-4.5 px, depth 14-21 (ours
  #503f26, 5.4-9.4 px). Light top bevel ~+5 L*, dark bottom ~-3; speckles 2-4 px, hairline
  cracks, chipped corners. Brick #cf5e30 / #dca55f on light mortar #f6d9b1, L* 67, true
  size 0.25x0.085 m (ours 1.2 m bricks). Reference has no cobbles (flat slabs or dirt with
  pebble dabs); our ellipse grid with dark rims (L* std 20) read as polka dots.
- **Facades, windows.** Cream plaster #f3e6d2, salmon #e58e6e, red #df585d, timber #804937;
  aqua clapboard #a3cdc7 with trim #fceed5, L* 81 (ours L* 40 with 17 % near-black). Trim
  white/cream, thin dark outline. Glass mid-tone blue-violet #7b7ea0 / #6670b0, reflections
  #a9c2d2, two diagonal glints — never near-black in shade (recipe glass #8d9cdb → #5761a8).
  Louvred violet-blue shutters #816e89 / #5a5f9a; pink curtains #f0d5df in some windows
  (recipe: 35 %). Crisp trim ~3 px at 1080 needs 96 px/m (was 48, soft at 15-30 m).
- **Roofs.** Terracotta #dc8872 / #c87563 / #ec9c87, L* 64, joints 3.3 px, ΔL* 10, no
  per-tile outline (ours L* ~40, joints 9.4 px, ink on every tile). Slate #bdbfc6 / #dbe0e9,
  L* 74. Thatch #d49934 / #f0bd59, #80593d streaks. Palette lifts: #b5503c → #d27a62,
  #8a4a3a → #b8644f, #a35a3a → #c9775a, #6b5a7a → #8e7aa0, slate #5b6470 → #8f97a8.
- **Grass.** Sun #71b038 / #7dbf3f / #588646, L* 66, C* 64 — our hue and level matched
  (#70b13b, L* 64). Difference is variation scale: reference broad (low-frequency variance
  5.7-10, autocorrelation 16-40 px), ours fine/uniform (1.6, 6 px). Shadow teal #305c54.
  Sparse white/yellow/orange flowers, short tuft strokes. Recipe: base #73b23d, 16 broad
  patches, 1400 V-tufts, 12 flowers per 4 m tile.
- **Sand and dirt.** Flat, very low noise: western sand #b0937f (L* 63), town road #c58b43,
  castle road #b99260, golden road #e3b46b. Ground shadows turn blue-violet #4b3c5a or warm
  mauve #806154. Only detail: sparse cream pebble dabs. Our flat #e2c992 approach was fine,
  just too dark at golden (rendered L* 36).
- **Rocks.** Two flat planes, warm lit face + cool shade face, almost no lines (fraction
  0-0.04): sea cliffs #caae98 / #60737c, pillars #ddc0a6 / #868784, sunset mountain
  #feb682 / #a67f99, pebbles #bf9d7f / #745a55. No rocks in the bridge scene, no recipe.
- **Metal and iron.** Painted like a matcap: blue-grey mids #8790a6 / #586076, broad bright
  band #e8e7df on 25-30 % of area, darkest #282f41 (L* 19). Riveted hull #596474, rivets
  #2d3442 with #f1ddb2 highlight. Our chains/anchorage rendered #040d16 (L* 3), 16 L* below
  the reference's darkest iron. `chainHD` paints face-on rings with highlight arc and glint
  plus edge-on links; background #262c3e.
- **Water.** Flat saturated vertical gradient, lighter/more cyan at horizon, darker/deeper
  near camera; top-to-bottom drop 10-35 L* (teal sea #1194b6 → #035077; azure #81acf1 →
  #27a4ff; harbour #1e70bb → #0d4e97; dusk #262246 → #040a2d). Marks sparse, horizontal on
  screen, aspect 2-7, angle within ±9°, thinning toward camera: crest area 1.5-5 % far,
  0-1.6 % mid, 0-0.9 % near. Crest +8..+13 L* with trough -8..-9 L* right under it; a few
  glint lines 1-3 x 30-100 px. No mirrored reflections (sunset lake: sky colour + warm
  blobs). Ours had no gradient, marks 2-10x too dense near camera, vertical streaks in side
  views (aspect 0.7, from 30-100 px strokes along u), golden dull navy C* 14 vs reference
  saturated #4482b3 / #262246. Recipe marks are short deep randomly-turned arcs in a data
  texture (R crest, G trough, B glint; `NoColorSpace`), so foreshortening makes horizontal
  dashes from any heading; near band 28 arcs/8 m tile, far 220 arcs/40 m tile.
- **Sky.** Day reference stops C* 35-89 (#59abff → #66baff; #0b6ced → #1881fd; #0a4ce6 →
  #4991fc; thin haze #d7e0e6 possible at horizon). Golden: coral #d27472 → #ffca83, lilac
  #c18dde → #feb0c6, magenta #312384 → #ec5080 (C* 63-67). Dusk/night #1849b4 → #1857c8
  (C* 66-69). Ours day C* 22-29 and 5-10 L* paler; golden C* 16-19 dusty mauve.
- **Clouds.** Chain of round lobes, biggest in middle, cauliflower crown, flat bottom,
  100-640 px wide at 1080; 9 of 11 have no outline (small far crisp clouds sometimes get a
  -13 L* ink rim). Three tones: lit crown #f1f6fc-#fbfafd (L* 97; warm #faedd7), mid
  #e5edf9 / #dadae9, lavender-blue underside #b6c1f2 / #c7cedf / #d1d4e1 mostly in the
  bottom third; edge ramp 8-20 px (small crisp 1.9-2.1). Sunset #f99a84 / #ea827c / #cf727c.
  Ours: one tone #f0f0f0 (83 % of cloud), ramp 4.3-4.8 px. Recipe palettes: day
  #fbf8f1 / #e1e5f3 / #c3cbe9, golden #ffd2a8 / #f2a08f / #a98fc4 — use a golden palette,
  not a multiply tint (a tint cannot make the cool belly).

## Texel density

Screen density at vfov 36°, 1080x1920, surface facing camera: px/m = 2954 / D (D in metres;
along a grazing surface multiply by sin(grazing angle)). Reference textures are magnified
2-6 px per texel, never more. **Target: M ≤ 6 at the closest lens, M ≤ 3 at working
distances**; required texels/m = px/m / M.

| Surface | Was | Typical D | Recipe |
|---|---|---|---|
| Deck top | 128/m | 0.5-3 m | `planksHD` 2048/2 m = 1024/m (M 5.8 at 0.5 m, 2.9 at 1 m), anisotropy 16 |
| Deck side beam | 85/m | 1-5 m | `beamHD` 1024/3 m = 341/m along, 512/m vertical |
| Tower blocks | 256/m | 3-60 m | `stoneHD` 1024/2 m = 512/m |
| Quay wall | 128/m | 5-40 m | `stoneHD` on 4 m tile = 256/m (0.5 m blocks) |
| Cobbles / grass / roofs | 128/m | 3-200 m | 1024/4 m = 256/m (`cobbleHD` since raised to 2048) |
| Facades | 48 px/m | 15-100 m | `facadeHD` 96 px/m, cap 2048/side (72 px/m if house count makes it heavy) |
| Chain | 256/m | 1-10 m | `chainHD` 1024/2 m = 512/m |
| Water | 64/m | 6-500 m | two bands: 1024/8 m near, 1024/40 m far; marks keep constant screen size |
| Clouds | 600x300 sprite | 620-740 m | `cloudHD` 1024x512, ~1 texel/px |

Memory (RGBA + mips): `planksHD` 22 MB; each 1024² texture 5.6 MB (~75 MB for stone/cobble/
grass/5 roofs/2 water); beam + chain + 8 cloud sprites ~25 MB; facades ~4 MB per 10x10 m front.

## Shot-level rules

- **Sunlit deck L* 72-80 on screen.** Study pipeline transfer was about -8 L* and +7 C*
  (fills L* 62 mean landed ~L* 54), so with that pipeline the lighter fills
  `["#fdd3a0", "#f7ca96", "#ffdaa8", "#f2c48e", "#fad09b"]` (L* 82-89) should land L* 74-81;
  the recipe's default fills (L* 75-82) assume a neutral pipeline. If the deck is still
  short, raise the albedo before the sun. (Template fills have since been re-tuned; check
  `paint.ts` and the screen, not these numbers.)
- **Shade floors:** timber L* 27-35, deck shade ~L* 45, iron no lower than L* 19. Only ink
  and gap cores may go darker.
- Screen colours combine albedo, lights and grade (recipe albedos were tuned to the study
  day light, under which a flat deck got about x0.93-1.03 per channel, linear). Keep the
  on-screen targets and re-tune albedos if lighting/grade exposure changes. The sky recipe
  put the day frame top at #3d95ee.

## Acceptance checks (re-measure on new stills)

| Check | Target |
|---|---|
| Deck sunlit board median | L* 72-80, C* 35-55, hue 70-78° |
| Deck gaps | FWHM 3.5-5 px near, ΔL* 40-48, ≤ 5 % of pitch |
| Water | gradient over whole water area (≥ 10 L* drop top to bottom); crest area far 1.5-5 %, mid ≤ 1.6 %, near ≤ 0.9 %; mark aspect 3-6 |
| Sky, day | top-of-frame C* ≥ 45 |
| Sky, golden | C* ≥ 40 on every stop, no grey midband |
| Clouds | 3 tones, underside L* 79-86, lavender hue 250-280°; edge ramp 8-20 px |
| Iron and chains | darkest 10 % at L* ≥ 18; bright band present |
| Mortar and tile joints | FWHM ≤ 4 px |

Prototype CPU check (no mips/lighting) put river crest area at 1.6 / 1.0 / 0.8 %, aspect
3-4, crest ΔL* +12.3-12.6 — inside reference ranges; mark width at the low end, widen arcs
~20 % if they look small. Deck from the 0.36 m lens: boards L* 74-76, gaps 2-4 % of pitch.
Re-measure on real renders; the reference has no cobbles or suspension chains, so those
recipes follow its general rules, not a measured counterpart.

## Detail Files

- `~/workspace/custom-skills/cartoon-3d-short/references/reports/textures-measurements.md` —
  full method (frames, crops, caption masking, scripts, study-asset paths), every per-surface
  measured table (deck, timber, stone, facade, roof, grass, sand, rock, metal, lines, the
  11 water regions, sky stops, clouds), and texel-density maths with memory estimates.
  Open with `muse.read` when a target above needs its sample values or frame references.
- `~/workspace/custom-skills/cartoon-3d-short/references/reports/textures-implementation.md` —
  original recipe: painter parameter table, `world.ts`/`build.ts` changes with water/sky
  shader code and per-preset colours, prototype check tables, and the full type-checked
  `paint_recipe.ts`. Open with `muse.read` when reimplementing a painter or shader; for
  current values read `../../templates/bridge/paint.ts` and `world.ts` instead.

# Lighting: reference targets and our shading contract

Measured from 67 reference study frames (20 videos, 720x1280, captions masked), 539 frames every 2 s for
grade stats, and 36 of our pre-fix stills (540x960; pixel widths quoted as 720-wide equivalents). Per-frame
and per-surface numbers are in the detail files at the end.

The recipe this study produced is implemented and tuned in `templates/bridge/` — `lights.ts` (presets),
`shade.ts` (world two-tone), `cardshade.ts` (character cards), `world.ts` (sun rig), `build.ts`, `cast.ts`.
Those files hold the current values; do not copy numbers from the original recipe in the detail file, which
render tuning superseded (e.g. golden is now az 6 / el 7, not 15 / 9). This document holds the targets the
values must hit and the contract that makes them reachable. "Ours" below is the pre-fix render: the failure
modes to recognise if they regress.

## What carries the look, ranked

1. **Two-tone shadow colours** (`shade.ts` `twoTone()` on every world material, `lit`/`shade` in
   `lights.ts`). Day shadows go from grey-muddy to warm at ~0.5× lit with saturation kept; golden shadows
   become violet-blue (blue ≈3× the lit blue). Fixes every frame.
2. **Golden as backlight**: camera-relative low sun ahead of the lens, plus depth.md's sunset sky and sun
   disc. Long shadows toward the camera, lit ground V ≥ .75, violet shade, sun glow at the frame edge —
   instead of dim orange front light.
3. **Card shading** (`cardshade.ts`): no emissive, scene tint, bright floor in shadow, side gradient
   toward the sun, lavender far side. Heads stop going grey or orange-dark.
4. **Day key from the side, frozen per shot** (az 75 / el 48): deck and rail shadows run across the frame,
   facades get a lit and a shade side, instead of flat front light.
5. **Character ground shadows**: soft offset multiply blobs (Y ~.6) under standing cards; cards cast only
   at golden, not by day. Replaces hard rifle-and-leg silhouettes.

Sky and fog (depth.md 6.5) rank next to #4 and are specified there. Metal highlights are small.

## Shadow colour on the same surface

Ratios are shade/lit per channel, in linear light, lit and shade taken on one material.

- **Day: shadow ≈ 0.5 × lit, keeping the surface's own hue with a little more saturation** (sat +.02-.13;
  warm on wood, green on grass, bluish only on grey metal). On wood Y is 0.49-0.52 (0.37-0.65 overall),
  per channel R .54-.56, G .46-.50, B .47-.50 — slightly redder than lit. Pre-fix ours was Y 0.25-0.38
  (~2× too dark), deck blue ratio .11-.18 (muddy orange), paving greyed (sat .17 → .07, hue 40° → 176°).
- **Sunset: shadow is a violet-blue replacement colour**, Y 0.15-0.27, R .08-.15, G .16-.30, **B 1.35-3.04**
  — orange sand #db9044 shades to #5b5173. Additive light cannot do this; it is stylised. Pre-fix golden
  ground was V .30-.47, sat .74-.95 dark olive/brown everywhere with no light/shadow pattern at all.
- **Interiors: light patches are colour replacements too** (a yellow patch on a green wall, blue ratio
  ×4.85 shade/lit). A warm-neutral interior shadow can still be plain ~0.5× (Y .51).

Ratios like these need a shader that mixes a lit colour and a shadow colour. Light intensities alone
cannot produce them — that is the whole reason for the two-tone shader.

Why the pre-fix render failed, if it ever looks like that again: shade was hemisphere + fill only,
physically (0.28, 0.36, 0.50) of lit; the PBR-Neutral toe then subtracts `x − 6.25x²` from every channel
whose minimum is below 0.08, crushing the small blue channel of warm shadows and greying stone. At golden
the low sun adds little to horizontal ground, so the ground sat at shade level everywhere.

## Key direction

Az is measured from the view axis: 0° = sun straight ahead (backlight), 90° = side, 180° = behind the
camera. Estimates from cast shadows and lit/dark sides, ±15°.

- **Day:** 6/20 frames side-back from screen right (az ~50-70°, el ~40-55°), 7 frontal-soft (facade shots,
  az ~150-170°), 2 near-top (el ~65°). So side-back is the default; front light is the facade exception,
  taken per shot (`sunAz`/`sunEl` override, e.g. town wide az 120), not as the preset.
- **Sunset:** 10/15 backlit — sun ahead (az 0-40°, el ~3-15°), long shadows toward the camera, bloom and
  haze around silhouettes rather than rim lines.
- Pre-fix ours had 29 of 41 camera keys front-lit (sun 116-163° from the view axis), 9 side, 3 back, and
  every golden key at 114-156°: no backlight anywhere.

The sun is placed **relative to each shot's camera and frozen for the whole shot** (`world.ts` averages the
shot's forward axis and caches it; per-shot overrides win over the preset). A world-fixed sun makes the
key direction drift with the camera and loses the reference's per-shot composition.

## Edges, contact, ground shadows

- **In-focus shadow edges are crisp: 3-12 px @720** (0.4-1.7 % of frame width), and pre-fix ours already measured
  3-10 px. The reference's very soft shadows (16-124 px) all sit in DOF-blurred foreground; a dusty
  sun-shaft edge measured 48 px. Keep a crisp shadow map — softness comes from depth.md's lens blur, not
  from a big light, PCSS, or large blur radii.
- **No SSAO look.** Contact is the ink line plus cast or blob shadows. Only small props get a short ramp
  (bowl 25 % darker, gone in 8 px; 8-11 px at most), and that is their cast shadow. Do not add SSAO: in
  postprocessing 6.37 it needs a NormalPass — a second full render that ignores the alpha-tested cards —
  and adds grime the reference does not have.
- **Character ground shadow, day:** a soft elliptical **blob offset away from the sun**, Y ratio .52-.74,
  edge 3-12 px. **Sunset:** long soft figure silhouettes, DOF-softened. **Interiors:** often no shadow.
  Cards therefore do not cast by day (at az 75 the sun is only ~15° off the card plane, so the cast shadow
  is a thin sliver) and do cast at golden, plus a light contact blob. This refines characters.md's "keep
  the cast shadow + blob".

## Character cards under scene light

Heads (white albedo in the reference, so they read as the light colour): **V .97 median (.86-1.0) in every
light** — never below .86. Saturation follows the scene: .03 day → .23 sunset → .21 night. A soft side
gradient toward the key, |grad_lr| .14 median (.05-.36), top brighter (grad_tb −.11), **no rim**
(rim ratio 1.03). Cards receive shadows and light patterns (a window stripe crosses a face in i08) but dim
only a little. characters.md adds a soft crescent on the shadow side (0.88-0.89×, lavender
×(0.92, 0.90, 0.96)) and a stronger torso gradient (1.0 → 0.55-0.66 at the far edge).

Pre-fix ours: V .82 median, flat (gradient .008), grey in shade (#ae9786, V .68), over-orange and dark at
golden (#bd7c48 / #a46d41, sat .61-.62, V .64-.74). The pasted-on look came from emissive 0.36.

Card contract (`cardshade.ts`): no emissive; `charTint` is the measured light colour for **white** heads,
applied scaled so peach skin (#f7d6b6) stays clean — unscaled, golden head saturation would be .46 instead
of ≤ .37. Shadow dims only to the bright floor (`charShade` .86 day / .88 golden). The head/torso split
in UV assumes the 600x1000 card with the head in the top third; adjust it if characters.md changes the
proportions. The current shader also adds a thin inner warm rim at golden on head skin and thick torso
only — the reference itself has no rim line, so keep it inner and subtle, never an offset outer copy.

## Glow, specular, haze, sky

- **Glow:** our film needs only the golden sun. Its glow should be r50 ≈ 13-26 % of frame width at the
  frame edge (reference setting sun: core 90 px, r50 188 px @720; low sun r50 94 px). Bloom settings are
  depth.md 6.4. Local sources in the reference (lamps, lanterns, moon, candles) are measured in the detail
  file if a night or interior shot ever needs them.
- **Specular:** only metal, as one soft broad highlight (copper pot, cannon, armour, iron ball). Wood,
  ground and characters have none. Iron/steel are therefore Phong through `twoTone()` (specular kept,
  masked by shadow); everything else Lambert.
- **Haze:** day distance is blue (hills #94cefe, cliffs lavender #a7a3af); sunset distance pink and peach
  (castle #db9594, palace #d1a57c); night fog violet #877aea. Exact sky and fog numbers are depth.md
  2.2/6.5 and now `LOOK` in `lights.ts`. Reference day sky top is saturated (#238bf4 / #0a6beb / #377ff1 /
  #5ca3e0, sat .59-.96) over a pale horizon (#b5d9fb-#f1e3d4); pre-fix ours was washed out
  (#8bb5e6 / #9abfe9, sat .34-.40, no gradient).

## Grade consequences

Day reference: L* p2 15.5, p98 95.3, vivid (C*>40) .28, dark band hue 39° C 12 (warm darks). Pre-fix ours:
p2 1.2, p98 79.6, vivid .05, dark C 4 (crushed, grey darks, dull highlights). Sunset reference dark band is
magenta-red (hue 8°, C 15) with split_b +26 (warm brights over violet darks); pre-fix golden darks were
orange (hue 57°) with split_b only +4.2. The two-tone shadow colours fix the dark-band hue and chroma —
warm by day, violet at sunset. Exposure and highlights belong to the grade report.

## Implementation contract

Stack: three 0.175, postprocessing 6.37.2, PBR-Neutral tone map then sRGB.

- **World:** every material from `lam()` / `toLambert()` — including water, so the bridge shadow on the
  river takes the shade colour — goes through `twoTone()`: `albedo × mix(shadeCol, litCol, sunTerm)`,
  where `sunTerm` = real shadow-map visibility × a soft N·L terminator, with some cosine modelling kept
  (`lambert`) and up-facing surfaces a bit brighter (`sideK`). Hemisphere/fill no longer feed patched
  materials (`fill.intensity = 0`); the three lights remain for unpatched materials and specular.
- **Shadow visibility is captured inside three's own light loop** (`LFB` in `shade.ts`, directional light
  0 = the only shadow caster, which three sorts first), so nothing is computed twice. `LFB` throws if
  three's `lights_fragment_begin` chunk changes — that failure is deliberate; re-derive the patch, don't
  silence it.
- **Cards** replace outgoing light entirely (`cardShade()`), receive shadows so `sunVis` dims them to the
  bright floor only, `alphaTest 0.5`, `alphaToCoverage`, drawn after the contact blobs (renderOrder 1 vs
  0.5). The `customDepthMaterial` (RGBADepthPacking, alphaTest 0.5) stays; it also works with VSM.
- **Blobs** multiply the ground already drawn (custom blending, no depth write), offset away from the sun,
  skipped for water/swing shots. Original geometry: ellipse 0.7 × 1.1 m offset 0.25 m, soft rim the outer
  28 % of the radius (~0.1 m, ~10-14 px @720 in a medium shot); day multiply Y ≈ .59 against the reference
  .52-.74. Current `cast.ts` draws contact + sun-direction tail instead — either must hit those ratios.
- **Shadow map:** keep PCFSoft, 4096, focus-fitted frustum `Rr = clamp(dist·1.15 + 7, 12, 95)`
  (texel 2Rr/4096: 6 mm close-up, 4.6 cm wide). Bias: day `bias −0.00025`, golden `−0.0006`, both
  `normalBias` scaled by `Rr/12` (0.015 day, 0.03 golden) against acne on grazing ground — with two-tone
  colours acne shows as violet speckles, so check the swing shot first. At golden elevation a 2 m card
  throws a ~13-16 m shadow, so the frustum needs a golden floor (`world.ts` uses `max(Rr, 30)`). Only if
  edges still look too crisp after DOF: variance shadows, radius 3, blurSamples 12 — it costs a blur pass;
  light bleed is fine at these ratios.

## Calibration targets

After changing presets or shaders, re-render the test stills and check against these (still list and
measurement scripts in the implementation detail file — the scripts are not in this skill folder; re-pick
measurement boxes if framing moved):

| Measure | Target |
|---|---|
| Day deck/paving shade/lit Y | **.45-.55**; per-channel R ≥ G ≈ B; saturation not lower than lit |
| Golden ground lit | V ≥ .75, hue 25-35° |
| Golden shade | B ratio ≥ 1.3 (aim 2-3), hue 240-260° |
| Heads | V ≥ .86 everywhere, \|grad_lr\| .10-.17, grad_tb −.05 to −.13 |
| Day dark-band chroma | C ≥ 10, hue 20-60° |
| Sunset split_b | ≥ +15 |

If a shade ratio misses, scale that channel of `shade` by target/measured and repeat. The Neutral toe
makes it slightly non-linear, so two rounds are usually enough.

## Detail Files

- `lighting-measurements.md` (same folder) — method and every per-frame/per-surface table; open with `muse.read` when re-measuring, checking a specific frame or surface, or adding a night/interior light.
- `lighting-implementation.md` (same folder) — the original full recipe code, values superseded by `templates/bridge/`; open with `muse.read` only to reimplement the shading in a fresh stack.

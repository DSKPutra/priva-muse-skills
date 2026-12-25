# Characters: how the reference builds its 2D cast vs. our bridge cast

Measured construction rules for the flat 2D cast, and the drawing spec for our own cast. Only
general rules were taken from the reference; none of its characters is copied. Reference frames
and crops are private study material and stay out of the shipped skill.

Coverage: 96 frames / 20 videos; 38 head fits / 19 videos (23 front + 8 three-quarter usable);
15 body crops / 9 videos; 3 pre-v2 stills of ours (riflemen, officer, crowd). Units: `W` = head
width, `HH` = head height, canvas angles (0 = right, 90° = down); reference 720×1280, ours
540×960. Samples, spreads and method: measurements detail file (see Detail Files).

Status: construction v2 from this report is implemented in `../../templates/bridge/toon.ts` and
`cast.ts`, and has evolved there since — that code is the authority for current behaviour (for
example the face entry point is `faceFront`). "Old ours" below is the pre-v2 cast measured: 2.7 HH
adults, tall-ellipse heads, tube limbs, skin ball hands, oval boots, blush and catchlights —
the "chibi sticker" look that prompted the study.

## The five changes that matter, ranked

1. **Body build and limbs.** Adults 3.5 HH (head 1 : torso 1.1 : legs 1.4), kid 2.85 HH. Legs are
   single 0.058 W strokes, arms 0.052 W strokes, hands 0.055 W ink dots, feet short 0.16 W strokes,
   replacing 0.25–0.28 W tubes, skin ball hands and boot ovals. Torso is a bean (round bottom,
   wider low), not a rounded box. Biggest silhouette change; this was the "poor body structure".
2. **Head contour.** Superellipse bean: H/W 0.94, egg −0.12, crown exponent 1.75 / jaw 2.3, 8%
   bulge to the facing side, tilt ±4°, per-character seed variation and 0.8% soft noise, instead
   of a symmetric 1.17 ellipse. The fix is *not* "less round" — reference heads are rounder than
   old ours (H/W 0.93 vs 1.17). It is taper plus asymmetry plus tilt.
3. **Thick-thin plum outline.** `INK #241726`, width 5% W, thickness `1 + 0.45·cos(θ − θthick)`,
   thick side away from the light and toward the ground. Inner details 0.4–0.9×. Lift on-screen
   ink from the old crushed #0a0014 toward #2a1b28.
4. **Face library.** Eyes 0.26 W apart on the centre line; lidded deadpan default; shock eyes
   0.22 W and almost touching. No blush, no catchlights; thicker tapered brows at −0.20 W; small
   mouths at +0.20 W; features slide 0.07–0.08 W toward the facing side.
5. **Value and shading.** Faces render light: luma ≥0.85, against 0.62 measured pre-v2. Soft
   crescent on heads (×0.89, lavender or warm tint), broad gradient on torsos (→ ×0.6) with an
   optional rim on the shadow edge. Grain off, or ≤2%.

## Measured reference rules

### Heads

Front-view medians: H/W **0.93**, egg **−0.125** (narrower at the chin), crown exponent
`n_top` **1.70** (<2 = slightly pointed), jaw exponent `n_bot` **2.26** (>2 = fuller), asymmetry
**+0.10** (one side wider), tilt a few degrees per character, contour wobble RMS **1.0% W** — so
smooth curves are fine; only shape variety is needed. Three-quarter heads are taller (H/W 1.04)
and tilt more (median +19° in the fit). The silhouette bulges on the side the face is turned to
(jaw/cheek), and the eyes and mouth shift to that same side: mean eye-pair shift **+0.08 W**
(range +0.03 to +0.13); old ours was 0.

### Outline (ink)

Median width **5.0% W** (reliable heads; 5.9% across all 23). Thick/thin around one head
(p90/p10) is **2.9–3.5**: thinnest top-right (0.65× median), thickest bottom-right (1.11×), the
thickest point clustering at **50–90°**, median **64°**, moving left-bottom when light comes from
the right. Ink core dark plum **#201628 … #2f1d28**, warm (#5d2c19…#6e3e30) under orange light.
Inner lines ≈0.6–0.9× the outline; seams/pockets ≈0.4×.

### Face colour and shading

Fills near-white (#fef9f6, #e7edf5–#fffcfc) or cream/skin (#ffe0b4, #f6b988, #e9c8ae), median
luma **0.93**. Shading is a **soft crescent** away from the light: flat to r≈0.6R, falling over
0.6→0.8R to **0.88–0.89×** lit, FWHM ≈150° around the shadow direction (45–105°); not a hard cel
edge. Shadow tint: white ×(0.92, 0.90, **0.96**) lavender (#fffcfc→#f1e6f0), skin ×(0.96, 0.86,
0.84); it follows scene light. No measurable grain. **Blush 0/~40 faces** (one has freckle/stubble
dots); **catchlights 0/~40.**

### Features (÷ W; y from head centre, + = down)

- Eye spacing centre to centre **0.26** (0.19–0.28); old ours 0.38, 45% too far apart. Eye height
  **0.00** (−0.06…+0.03).
- Default eye is a **lidded half-disc**: lid line 0.18 wide plus a dark half-disc below it
  (0.18×0.10–0.12), giving a deadpan look. Also flat dashes 0.16–0.18×0.03–0.05, and dot eyes as
  vertical ovals ≈0.09×0.13.
- Shock eyes: white sclera circles **0.21–0.24 diameter**, almost touching (gap ≈0.02), small
  pupil dots ≈0.06.
- Brows **0.17–0.18 long × 0.045–0.055 thick**, tapered, at **y −0.20** (0.18–0.24 above the
  eyes). Often one brow higher (skeptical).
- Mouth at **y +0.19** (0.17–0.31), x shifted to the facing side. Neutral mouth is a short dash
  **0.09–0.14 × 0.04–0.06**, often tilted (smirk). Grin/open 0.22–0.42 × 0.10–0.17 with a white
  **teeth box** and ink dividers; O-mouth 0.19–0.21 × 0.24–0.29. Mouth interior #54212a / #5c222b.
- No nose or ears in front view. Three-quarter view: a small nose tick on the facing side; hair
  wraps the back of the head. No skin-coloured bump nose in side view.

### Bodies

Adult medians (read by eye from gridded crops, ±3% HH, to the head top under any hat): total
**3.5 HH** (3.3–3.7), chin→torso bottom **1.1 HH**, torso bottom→sole **1.4 HH**, torso width
**0.80 W**. Kids are **2.7–3.0 HH** with near-adult-sized heads; only the body is shorter. Old ours
was 2.7 HH for every adult — kid proportions, legs at 61% and torso at 75% of reference lengths.

- **Legs:** one ink stroke **0.05–0.08 W (median 0.055)**, no knees, slight curve, A-stance (feet
  ≈0.45 W apart, hips ≈0.3 W); close-ups sometimes show a thin outlined tube of the same total
  width. Old ours 0.28 W — 5× too thick. **Arms:** ink stroke **≈0.05 W** from inside the torso
  sides, no shoulders or elbows (old 0.25 W). **Hands:** **filled ink dots 0.08–0.15 W** (median
  ≈0.11), no fingers, props held by the dot (old skin balls 0.23 W). **Feet:** round-capped strokes
  **0.15–0.25 W × ≈0.07 W**, outward (front) or forward (side) (old boot ovals 0.39 × 0.26 W).
  **Neck:** none; the head overlaps the torso top.
- **Torso:** a vertical **bean/capsule** — top narrower and hidden under the head, widest at
  60–70% of its height, bottom fully round (radius ≈ half the width), same thick-thin outline as
  the head. Shading is much stronger than on faces: lit side to shadow side **1.0 → 0.55–0.66**
  as a smooth gradient, and about half the torsos have a **light rim** (0.8–0.97) just inside the
  shadow-side edge.
- **Clothing:** at most about 5 elements per torso (buttons ≈0.04–0.06 W, pocket, belt, tie,
  collar, stripes), flat fills with thin inner lines ≈0.4× the outline. Our detail level (cross
  belts, 4 buttons) was already right.
- **Hats** sit **low**, covering the top 25–40% of the head; the base edge follows the skull as a
  shallow "smile" curve (sag ≈0.05 W); they tilt with the head, carry the same outline, and the
  brim sticks out on the facing side. Props are held by dot hands on thin arms, outlined at
  ≈0.6–1.0× weight.
- **Poses:** torso lean 3–8°, head tilt typically ±5° (three-quarter up to 19°), one arm usually
  doing something (pointing, holding, raised) while the other hangs, feet turned outward, bodies
  rarely perfectly symmetric.
- **Ground shadows:** real 3D cast shadows of the cards plus soft dark contact blobs under the
  feet. Keep our cast shadow and add a contact blob of 0.5 W × 0.06 W, alpha 0.3, blurred.
- **Side and three-quarter views:** features slide 0.1–0.15 W toward the facing side, small nose
  tick, hair or hats wrap the back, torso narrows to a ≈0.6 W bean, legs stay two thin strokes
  with the far one darker.

## Drawing spec for our cast (600×1000 design units, soles at y=975)

### Builds

`W = 2a` is the head's path width; `HH = 2b`. A `build` flag selects the row (it replaced the old
`head: 1.15`).

| build | used for | head a / b (W × HH) | chin→torso bottom | legs (torso bottom→sole) | total | torso width |
|---|---|---|---|---|---|---|
| **adult** | riflemen, parent, townsfolk | 118 / 111 (236 × 222) | 1.10 HH = 244 | 1.40 HH = 311 | **3.5 HH**; crown at y≈198 | 0.80 W = 189 |
| **stout** | officer | 118 / 111 | 1.15 HH = 255 | 1.32 HH = 293 | 3.47 HH | 0.92 W = 217, rounder belly |
| **kid** | kid | 112 / 108 (224 × 216) | 0.85 HH = 184 | 1.00 HH = 216 | **2.85 HH**; crown at y≈359 | 0.72 W = 161 |

### Head contour (`blobPts` / `headBlob`)

Base values, plus per-character variation from a seed (derived from `who.i` in `cast.ts`):

| param | front base | per-character spread | side view | 3/4 view |
|---|---|---|---|---|
| b/a | 0.94 | ±0.04 | 0.94 | 1.02 |
| egg | −0.12 | ±0.03 | −0.10 | 0 |
| nTop | 1.75 | ±0.15 | 1.8 | 2.2 |
| nBot | 2.30 | ±0.15 | 2.3 | 1.9 |
| asym | +0.08 × facing (random sign when facing = 0) | 0.06–0.10 | **+0.12** (jaw toward the front) | +0.08 |
| rot | ±4° random | — | +3° | ±12° toward the facing side |
| noise | 0.8% radius, harmonics 2–4, seeded phases | — | same | same |

### Line weights (u = 1% of W ≈ 2.36 units for adults)

- Head and torso outline **w0 = 5u ≈ 11.8**, `w(θ) = w0·(1 + 0.45·cos(θ − θthick))` (thin 6.5,
  thick 17.1). `θthick = atan2(−sin(light) + 0.8, −cos(light))`, which is 65° for upper-left
  light, matching the measured 64°.
- Hats and props 0.85 × w0, uniform with round joins. Legs 5.8u ≈ 13.7 in
  `mix(pants, INK, 0.55)`, no tube or rim, slight bow. Feet 7.5u ≈ 17.7 thick, 16u ≈ 38 long,
  outward in front view and forward in side view. Arms 5.2u ≈ 12.3 in `mix(jacket, INK, 0.5)`,
  drawn behind the torso unless the hand is in front. Hands are ink dots r = 5.5u ≈ 13.
- Brows tapered 5u inner → 2.5u outer, 17u long. Eye lid / dash / arcs 3.8u. Mouth line 4u.
  Clothing internal lines (belt rims, pockets) 1.5–1.8u.
- Minimum width: at texture tier k=0.4, keep every line ≥ 1.5 / k design units (≈4) so lines
  survive mip-mapping.

### Colours

- INK **#241726**. Skins **#ffe2c2, #f5c9a0, #ecd0b6, #c99067**, must land at luma ≥0.85 on screen;
  skin shadow `mul(skin, [0.96, 0.86, 0.84])` (#ffe2c2 → #f5c2a3), soft crescent only. Optional
  pale "townsfolk white" head #fbf8f4, shadow `mul(…, [0.92, 0.90, 0.96])` = #e7dfea.
- Rifle-green coatee **#357650** (lifted from #2f6a43 so it still reads after the render; shadow
  `mul(…, SH_CLOTH)` = #234e3b). Cross belts **#f1efe6** with INK rim 1.8u. Buttons #d9dde0 pewter
  (rifleman), #e8c45a brass (officer). Trousers #3d4440 → leg stroke #2f2b32. Boots/feet INK;
  kid shoes #f4f1ea with ink rim.
- Shako body **#3a3d47**, shadow #24262d, peak #16171b, badge #c9ccd2, tuft #2b7a4b, officer band
  #e8c45a — lighter than black so the plum outline reads. Officer sash #c0353a, moustache #4a3020.
  Kid jacket #f08a2c, pants #3b5b9a, cap #e2453c (brim ×0.8). Parent coat #7b5ac9, hair and shoes
  #5a3b2a. Mouth #5a1e28, tongue #e86e78, sclera #ffffff, sweat #9fd4ff. Blush #f3aa98 is dropped.

### Face library

Layout: eyes at x = cx + 7u·facing ± 13u (shock: ±12u), y = cy; brows at y = cy − 20u; mouth at
x = cx + 8u·facing, y = cy + 20u. Brow numbers are `[inner, outer]` offsets in u, + = down.
Across all expressions: no blush, no catchlights. Optional per-character quirk: the facing-side
brow sits 2u higher (skeptical).

| expr | eyes | brows | mouth |
|---|---|---|---|
| neutral | **lidded** half-disc (rx 7u, ry 6u under an 18u lid line) | [0, −1] | dash 11u, tilted 0.8u (smirk) |
| stern | lidded | **[+3, −2]** (V) | frown arc 13×3.5u |
| grin | happy ∩ arcs 16×6u | [−3, −3] | D 24×8u + white teeth band 3u |
| laugh | squeeze > < | [−4, −4] | open D 32×11u + tongue |
| whistle | closed dashes | [−2, −4] | small "o" 7×8u, shifted +4u |
| nervous | small ovals 6×9u | **[−3, +2]** (worried) | wave 18u, amplitude 1.5u; sweat drop |
| shock | **white circles 22u almost touching**, pupils r3u | raised arcs −7u | tall O 18×22u |
| relief | happy ∩ | [−2, +1] | wide smile arc 22×6u |
| relief_open | happy ∩ | [−2, +1] | D 24×8u |
| dazed | spirals r≈8u | [−3, +2] | small wave |
| pained | squeeze (back eye) + lidded (front eye) | [−3, +2] | teeth box 24×8u, 3 dividers |
| smile | dot ovals 7.6×11u | [0, −1] | smirk arc 14×4u |
| smile_closed | happy ∩ | [0, −1] | smile arc 16×4.5u |
| lick | dot ovals, look sideways | [0, −1] | smile + tongue 7×9u at the corner |

### Body construction, front view

Draw order: 1. legs and feet; 2. both arms and dot hands, coming out from behind the bean (draw an
arm after the torso only when the hand is in front of the body, holding a prop); 3. torso — shaded
fill → clothing clipped to the torso → ink ring; 4. head — shaded fill → ink ring; 5. hat;
6. face last, so brows can overlap a brim.

Placement: hips at torsoBot − 0.12 HH, x ±15u; feet at x ±22u. Arms hang **outside** the bean, as
in the reference: shoulder at (±0.85·Ta, chin + 0.12 HH), elbow at ±(1.12·Ta + 4u),
y + 0.48 HH, hand 3u further out at chin + 1.04 HH. (The first preview put the arms inside the
torso; they vanished behind it.) Torso blob: `a = (tw/2)·W/1.06`,
`b = (torsoBot − (chin − 0.25 HH))/2, nTop 2.2, nBot 2.6, egg +0.12, asym 0.04·facing`. Body
lean: rotate everything above the hips 3–6° (marchers alternate ±2° with the step). Sit, fall
and dress poses reuse the same parts with the old poses rescaled.

### Side view (`bodySide`)

Head is the same blob with asym +0.12 and rot +3°. Face: one eye at hx + 27u, y = hy (lidded or
dot); brow taper from [ex−7u, ey−20u] to [ex+8u, ey−21u]; mouth dash from [hx+26u, hy+21u] to
[hx+36u, hy+20u]; optional nose tick [hx+44u, hy+4u] → [hx+47u, hy+9u] → [hx+43u, hy+10u] at 3u.
**No skin bump nose and no ear.** Torso bean a = 0.31 W, egg +0.10, asym +0.06 (belly forward),
lean +4° when marching. Legs thigh = shin = 0.72 HH (160), stroke 5.8u; far leg
`mix(pants, INK, 0.75)`, near leg 0.55; feet 16u strokes pointing forward; march kinematics stay,
only lengths and widths change. Arm is one 5.2u stroke of length 0.95 HH swinging ±30°, ending in
a dot hand. Shako is a trapezoid with the peak as a forward wedge (16u long) and the tuft at the
front-top.

### Shading layer

Head: flat fill, then a soft crescent — shape in shadow colour, then a copy shifted toward the
light by 0.30R in base colour with `blur(0.09R)`, clipped; full shadow only in the outer ~30% on
the far side, fading by ±75–110°. Multipliers SH_SKIN [0.96, 0.86, 0.84] or SH_WHITE [0.92, 0.90, 0.96]. Torso: same method but broader —
shift 0.55R, blur 0.18R, SH_CLOTH [0.64, 0.66, 0.74]; optional rim light as a 2u sliver along the
shadow-side edge in `mix(jacket, #ffffff, 0.45)` at 55% alpha. Light direction: `light` is the
canvas angle the key light comes from, worked out per shot in `cast.ts` and quantised to 45°; the
outline's thick side follows `thickAngle(light)`. Grain is not measurable in the reference; if
wanted, at most 2% multiply noise clipped to the shapes, default **off**. Never a hard cel step:
the measured edge is soft.

### Fitting the cast into the rules

**Riflemen (1831).** Adult build; coatee bean #357650, white cross belts as two 5.5u bands from
shoulder top (±0.75·Ta at chin − 0.05 HH) to opposite hip (±0.8·Ta at torsoBot − 0.1 HH), clipped
to wrap the bean (optional 7u pewter plate at the cross); 4 pewter buttons r 2.2u spaced 0.2 HH,
shifted 2u to the facing side; dark trouser leg strokes, ink feet. Shako: base **0.25 HH below
the crown**, half-width 46u, base sag 3u; bell top 52u, height 0.56 HH (≈124); #3a3d47 with
crescent shadow; peak half-ellipse 34u × 0.045 HH #16171b; 6u bugle-ring badge #c9ccd2; green
tuft r 7u; tilts with head ±2° extra. Under a brimmed hat brows drop to −17u (reference police
cap `10_018`: brows at −0.15 W); face drawn after
hat. Rifle: wood band 5u (#7a4b2a, rim 1.5u) from (300+30u, torsoBot − 0.05 HH) to 0.35 HH past
the crown, steel band 2.4u (#8d949c) over the top 40%, front dot-hand on the stock at 45% height.
Moustaches (skins 1, 3): tapered commas 9u, 4u→1.5u, #4a3426 / #2a201a, total ≈0.36 W.

**Officer.** Stout build, same face rules. `shako_tall`: height 0.66 HH, gold band 0.06 HH at
0.07 HH below the top, brass badge. Crimson sash: a 0.13 HH band at torsoBot − 0.32 HH, clipped to
the bean, knot hanging on the facing side. Sword: a 3u silver band (rim 1.2u) from the back hip,
angled 25°. Handlebar moustache: two tapers of 10u each, 5u→1.5u, #4a3020. Stern default: lidded
eyes with a V brow.

**Kid.** Kid build (2.85 HH); orange bean torso 0.72 W, blue trouser strokes, white shoe strokes
with a 1.5u ink rim. Cap: dome is the head's own crown above 0.30 HH pushed out by 3%, in
#e2453c; front peak a half-ellipse 32u × 0.06 HH, ×0.8 shade, shifted 4u toward the facing side.
(A side wedge brim covered one eye in the preview, so it was dropped.) The seated/swing kid's hip
sits at y ≈ 975 − 1.0·216 − 0.12·216 ≈ 733 in design units; `swingKid` in the template seats the
torso bottom on the plank from that hip height — check the code rather than the original offset
formula, which the implementation superseded.

**Parent.** Adult build, purple coat bean, brown shoes. Hair: the head's crown above 0.42 HH
pushed out by 3%, #5a3b2a, with 3 scallops on the lower edge and 1–2 ink strands at 1.2u; the part
sits on the facing side.

**Townsfolk.** Adult build; coats as before, skins from the SKINS list above. Top hat: base
0.31 W half-width, seated 0.22 HH below the crown, 0.8 HH tall with a slight flare, brim ellipse
0.45 W × 0.05 HH, band = coat ×0.9. Bonnet: a blob 1.15× the head drawn behind it, a 7u brim band
arc over the forehead, a 2u ribbon under the chin. Dress: a bell bean (`egg +0.35`, nBot 3) from
chin − 0.2 HH down to 0.35 HH above the soles, with two short ink ankle strokes below.

## Implementation pointers

The spec lives in `../../templates/bridge/toon.ts` (INK/SKINS, `build` on outfits, `Pen` methods
`clip`/`shadedFill`/`inkRing`/`band`/`rimLight`, helpers `mix`/`mul`/`rnd`/`blobPts`/`headBlob`/
`thickAngle`/`taper`, face/hat/body builders) and `cast.ts` (`person()` passes seed, facing — sign
of walk direction · `cam.right` for diagonal walkers, else 0 — and `light` from `light2D`; they
enter the texture key through `fkey()`). The original code proposal is in the implementation
detail file; diff against the template before reusing any of it.

Cautions. Face value: pre-v2 faces rendered at luma 0.62–0.81 against the ≥0.85 lit / ≈0.75
shade target; the material has since moved to `cardShade` (`cast.ts`/`cardshade.ts`) — check the
current result against the target and coordinate with the lighting/grade reports before changing
it. Cost: `ctx.filter = "blur()"` works in Chromium (Remotion's renderer) and textures are cached
per key in `cast.ts`, so blur is paid once per pose/light/expression. `p.rot` rotates the light
shift with the tilt — negligible under 8°. Visual check after construction changes: one still each
of rifleman, officer, kid at equal head height with HH guides, against the proportions above.

## Detail Files

- `~/workspace/custom-skills/cartoon-3d-short/references/reports/characters-measurements.md` —
  full tables with samples/IQRs, per-figure body rows, head-fit method, pre-v2 gap, and the study
  file inventory (`references/characters/` is not in the current skill tree). Open with `muse.read`
  when a number above needs its evidence or spread.
- `~/workspace/custom-skills/cartoon-3d-short/references/reports/characters-implementation.md` —
  original TypeScript recipe and code snippets. Open with `muse.read` only when reimplementing
  from scratch; `../../templates/bridge/` supersedes it where they differ.

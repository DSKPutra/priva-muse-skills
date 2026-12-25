---
name: figma-plugin-api-rules/layout-clipping-strokes-shadows
description: Read when shadows, strokes, rings or corner radii are clipped or seamed, or binding effect styles — full detail for layout-and-geometry.md §8.
---

# layout-clipping-strokes-shadows — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### drop-shadow-directional-protrusion

**Principle:** A DROP_SHADOW on an element protruding from its container must be offset along the protrusion axis (down y:+, up y:-, right x:+, left x:-) — the default downward shadow `{x:0, y:4}` on an element protruding sideways/upwards falls onto the parent panel and creates a dark blot at the seam.
**Symptom:** a "cutting" dark shadow blot at the seam between the protruding element and the panel.
**Pattern:** shadow direction outranks the DS rule "all shadows point down"; removing the shadow entirely is worse (visibility is lost).
```js
// Arrow points down (Placement=top, Panel above Arrow):
{ offset: { x: 0,  y:  4 } }  // shadow down — continues the Arrow ↓
// Arrow points up (Placement=bottom, Panel below Arrow):
{ offset: { x: 0,  y: -4 } }  // shadow up
// Arrow points right (Placement=left, Panel left of Arrow):
{ offset: { x: 4,  y:  0 } }  // shadow right
// Arrow points left (Placement=right, Panel right of Arrow):
{ offset: { x: -4, y:  0 } }  // shadow left
```

### inside-stroke-seam-one-px-overlap

**Principle:** A component's INSIDE stroke shows as a thin line at a flat-to-flat seam with an adjacent element — fix: shift the adjacent element 1 px inward so its fill covers the stroke in the overlap zone.
**Symptom:** a thin "cap" line at the boundary of butted components, especially visible with identical fills.
**Pattern:** conditions: the adjacent element is on top in z-order (`parent.appendChild` makes it last), has no stroke of its own, and its fill matches the parent's.
```js
// PopoverContent (Panel) with a 1 px INSIDE stroke; Arrow butts against it
// Placement=top: Arrow below Panel, panel.height=148
arrow.y = panel.height - 1; // 147, 1 px overlap → Panel stroke hidden
// Placement=bottom: Arrow above Panel (Panel shifted by paddingTop=8)
arrow.y = 1; // overlap into the Panel zone 8..9 → stroke hidden
```

### clipscontent-clips-ring-outside-stroke

**Principle:** `clipsContent=true` on a small circle frame clips a drop-shadow ring (`spread>0`, emulating `box-shadow 0 0 0 Npx`) to the frame's rectangle and cuts off the outer half of a border with `strokeAlign='OUTSIDE'`/`'CENTER'` — for dots/markers set `clipsContent=false` and `strokeAlign='INSIDE'` (the equivalent of `box-sizing: border-box`).
**Symptom:** instead of a round halo a "grey square backing"; the circle outline looks "flattened"; invisible at small zoom, caught only by a large screenshot of the node.
```js
// ✅ for circular dots with a ring/border
marker.clipsContent = false;
dot.clipsContent = false;            // halo and edge render in full
if (dot.strokes?.length) dot.strokeAlign = 'INSIDE';  // border inside the 16 px (box-sizing: border-box in CSS)
```

### clipscontent-off-pushes-corner-radius-down-to-header-and-footer

**Principle:** A modal/card that needs `clipsContent=false` on its root (to let a child absolutely-positioned element — an open dropdown, a popover — escape its own bounds without being cut off) loses its visual corner rounding as a whole: `cornerRadius` on the root keeps existing as a value, but without the clip it "rounds" nothing (the root usually has no fill of its own — the white background is drawn by the children). Working trick: the rounding moves one level down — the TOP element (the header / the modal header) gets `topLeftRadius` / `topRightRadius` = the target radius (24), `bottomLeftRadius` / `bottomRightRadius` = 0; the BOTTOM element (the footer / the button dock) — the reverse, `bottomLeftRadius` / `bottomRightRadius` = the radius, top ones = 0. The middle content (the content layout) stays fully square (0 on all sides) — it needn't be rounded, being sandwiched between already-rounded neighbours. The opening overlay (dropdown menu) is a separate node with its OWN `cornerRadius` (usually smaller, 12) and its own `DROP_SHADOW`, added as a DIRECT child of the root (not nested in the content layout) with `layoutPositioning='ABSOLUTE'`, so it falls under the same (removed) root clip and isn't cut off by its own content layout if that has `clipsContent=true`.
**Symptom:** the naive attempt (remove the clip from the root and stop) gives a modal with square corners — visually a "square box" instead of a card, although `cornerRadius` on the root still holds the right value; the confusion is that the property value exists but has no effect, because the clip is what actually "cuts" the rounded shape out of the rectangular node.
**Pattern:**
```js
root.clipsContent = false; // let the dropdown escape the bounds
header.topLeftRadius = 24; header.topRightRadius = 24; header.bottomLeftRadius = 0; header.bottomRightRadius = 0;
footer.topLeftRadius = 0; footer.topRightRadius = 0; footer.bottomLeftRadius = 24; footer.bottomRightRadius = 24;
// content layout — leave cornerRadius alone, stays 0 on all sides

const dropdown = donorDropdown.clone();
root.appendChild(dropdown); // a DIRECT child of the root, not content layout — otherwise its own clipsContent may cut it
dropdown.layoutPositioning = 'ABSOLUTE';
dropdown.x = selectRelX; dropdown.y = selectRelY + selectHeight + 8; // right under the field; coordinates relative to the root
```

### shadow-extent-vs-clipping-ancestors-scan

**Principle:** A shadow is clipped by the *first* ancestor whose `clipsContent` is `true` and whose box is smaller than the child's box plus the shadow's reach — `|offset| + radius + spread` on each side. Reading the shadowed node, or the screen root, shows nothing wrong; the cut is decided by an intermediate wrapper. So before hand-off compute the reach for every node carrying a `DROP_SHADOW` and compare it with every clipping ancestor up to the top-level frame.
**Symptom:** shadows that end in straight lines at invisible edges; a "phantom" rectangle around a card; identical cards clipped differently depending on which row they sit in.
**Pattern:** walk the subtree, collect shadowed nodes, walk each one's parent chain with `absoluteBoundingBox`, and report every clipping ancestor that cuts the reach, not only the first. A first-only scan hides the next level: lift the clip on the cells and the rows start cutting, lift the rows and the blocks do, so one fix takes as many runs as there are wrapper levels. Exclude the screen root when the clip at the device edge is intended. After lifting clips, rerun the overflow check: a wrapper that clipped may also have hidden a child wider than itself.
```js
const CONT = new Set(['FRAME','COMPONENT','INSTANCE','GROUP','SECTION','BOOLEAN_OPERATION']);
const reach = n => (n.effects || []).filter(e => e.type === 'DROP_SHADOW' && e.visible !== false)
  .reduce((m, e) => Math.max(m, Math.abs(e.offset.x) + e.radius + (e.spread || 0), Math.abs(e.offset.y) + e.radius + (e.spread || 0)), 0);
const findings = [];
const walk = (n, rootId) => {
  const r = 'effects' in n ? reach(n) : 0;
  if (r > 0 && n.absoluteBoundingBox) {
    const b = n.absoluteBoundingBox;
    for (let p = n.parent; p && p.type !== 'PAGE'; p = p.parent) {
      if (p.id === rootId) break;                       // clip at the device edge is intended — drop this line to include the root
      if (!('clipsContent' in p) || !p.clipsContent || !p.absoluteBoundingBox) continue;
      const pb = p.absoluteBoundingBox;
      const cut = b.x - r < pb.x || b.y - r < pb.y || b.x + b.width + r > pb.x + pb.width || b.y + b.height + r > pb.y + pb.height;
      if (cut) findings.push({ node: n.id, name: n.name, reach: r, clippedBy: p.id, clipper: p.name }); // no break: every level that cuts
    }
  }
  if (CONT.has(n.type)) for (const c of n.children) walk(c, rootId);
};
const root = await figma.getNodeByIdAsync('SCREEN_ROOT_ID'); walk(root, root.id);
return findings; // [] means hand-off; otherwise set clipsContent=false on every `clippedBy` in one pass, or shrink the shadow
```

### strokeweight-setter-overwrites-per-side-weights


**Principle:** `node.strokeWeight = N` is a setter for ALL four sides. On a node whose stroke was set on one side only (`strokeTopWeight/RightWeight/BottomWeight/LeftWeight` — the typical technique for an underline divider under a heading or a section's top border), assigning the general `strokeWeight` silently turns the underline into a full frame. No error, no warning; `strokes` still looks correct because the colour and paint didn't change — only the distribution of weights across sides did.
**Symptom:** after a "cosmetic" colour/token edit of a divider, a rectangular frame appears around the block. Invisible in a structural read: `strokes[0]` is the same, `strokeWeight` returns `1` and looks normal — you have to specifically read the four per-side properties. Caught only by render.
**Pattern:** before any stroke edit read `strokeTopWeight/strokeRightWeight/strokeBottomWeight/strokeLeftWeight`; if they are not all equal — don't touch the general `strokeWeight`; set the needed side specifically. If the general setter has already been applied, recovery is zeroing the extra sides explicitly.
```js
// ❌ WRONG — the underline becomes a frame
head.strokeWeight = 1;

// ✅ RIGHT — read first, then set per side
const sides = { t: head.strokeTopWeight, r: head.strokeRightWeight, b: head.strokeBottomWeight, l: head.strokeLeftWeight };
if (new Set(Object.values(sides)).size > 1) {
  head.strokeTopWeight = 0; head.strokeRightWeight = 0; head.strokeLeftWeight = 0;
  head.strokeBottomWeight = 1;
} else {
  head.strokeWeight = 1;
}
```

### effect-style-named-for-a-role-may-not-carry-the-code-value


**Principle:** Binding an effect to a style named for the same role (`setEffectStyleIdAsync`) silently REPLACES the shadow value with the style's value — and a matching role name guarantees nothing. In one design system the style `Button Shadow` = `0 1px 3px rgba(0,0,0,.2)`, while the CSS class `.shadow` that covers BOTH round buttons AND cards in code = `0 3px 6px rgba(0,0,0,.4)`. So the DS style diverges from the code almost twofold in radius and in alpha, yet "bind the card to Button Shadow" looks like an obvious improvement.
**Symptom:** after tokenisation the card/button becomes noticeably lighter or darker than the donor; a structural read shows a correct `effectStyleId`, and the swap can be noticed only by comparing `node.effects` BEFORE and AFTER the call (or by eye on a screenshot, where a 0.2 alpha difference on a 6 px radius is almost invisible).
**Pattern:** before `setEffectStyleIdAsync` read `(await figma.getStyleByIdAsync(id)).effects` and compare with the target value from the CSS. No match — keep the raw effect and record the DS↔code divergence as a finding rather than "fixing" the mockup to the style. The same technique as `token-name-vs-actual-value` for colours, but for effects it's more dangerous: a colour divergence is visible, a shadow's isn't.
```js
const before = JSON.stringify(node.effects);
await node.setEffectStyleIdAsync(styleId);
if (JSON.stringify(node.effects) !== before) {
  // the style brought a DIFFERENT value — decide deliberately, not after the fact
}
```

### tests-frame-needs-own-bg-fill-bound-to-semantic-for-dark-mode-visibility

**Principle:** A Tests block (light/dark) must have ITS OWN fill bound to `fill/bg/primary` (or an equivalent mode-dependent bg token) — if the frame is left transparent/white and relies only on child text/icons flipping colour by mode, `setExplicitVariableModeForCollection(..., darkModeId)` on the frame itself creates no visible dark background, and the light-themed text nodes (switched to a light colour by the dark mode) render almost invisible on Figma's default white canvas.
**Symptom:** the Tests Dark screenshot shows barely visible grey text on a white/light background instead of the expected light text on a dark background — while the component itself inside (not the Tests wrapper) switches correctly.
**Pattern:** before pinning the mode — `frame.fills = [boundToVariable(bgPrimaryVar)]` on the Tests CONTAINER itself, not only on child nodes. Check a neighbouring component's reference (`await figma.getNodeByIdAsync(knownGoodTestsId)`) — `fills[0].boundVariables` almost certainly points at `fill/bg/primary`.

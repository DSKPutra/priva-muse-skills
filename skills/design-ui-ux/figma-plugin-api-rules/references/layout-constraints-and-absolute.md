---
name: figma-plugin-api-rules/layout-constraints-and-absolute
description: Read when placing ABSOLUTE overlays, pinning with constraints, or resizing a parent with pinned children — full detail for layout-and-geometry.md §4.
---

# layout-constraints-and-absolute — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### absolute-negative-coords-invisible

**Principle:** An ABSOLUTE-positioned child with negative x/y relative to its auto-layout parent may not render even with `parent.clipsContent = false` — the node is in the tree with the right coordinates but visually invisible.
**Symptom:** a protruding element (popover arrow, tooltip pointer, badge anchor) is present in the tree but not visible on the canvas.
**Pattern:** add padding to the parent on the protrusion side and keep the ABSOLUTE child's coordinates in the positive zone; padding shifts the auto-layout children but does NOT affect ABSOLUTE children's positions.
```js
// ❌ DOESN'T WORK — Arrow doesn't render
variant.paddingTop = 0;
arrow.x = 92; arrow.y = -7; // negative y → invisible

// ✅ WORKS — Arrow in the positive zone of the enlarged parent
variant.paddingTop = 8;  // makes the variant 8 px taller
panelChild.y = 8;        // Panel shifts down
arrow.x = 92; arrow.y = 0; // Arrow in the 0..8 zone, before Panel
```

### absolute-child-constraint-min-detaches-from-bottom-when-autolayout-parent-grows

**Principle:** A child with `layoutPositioning='ABSOLUTE'` inside an auto-layout parent is positioned by `constraints`, not by the flow. If it has `constraints.vertical='MIN'` (pinned to the top) and a hard-set `y`, then when the parent GROWS in height (e.g. a HUG frame grew because the text inside wrapped to a second line) the overlay stays at the old `y` and "detaches" from the bottom edge — visually driving into the content. While the parent's height doesn't change the defect sleeps: on the donor and on clones with short text everything looks right.
**Symptom:** you cloned a card/toast, changed the text to a longer one — the container grew, and the bottom decorative element (progress bar, underline, accent stripe) ended up in the middle of the text, striking through the last line. The structural check is clean: `children.length`, names, variable bindings, the overlay's own size — all match the donor; the discrepancy is visible ONLY on the render.
**Pattern:** any ABSOLUTE overlay that is semantically pinned to the bottom/right edge (the CSS equivalent of `position:absolute; bottom:0`) gets the matching constraint at once, not just a coordinate. The check is arithmetic, cheap, and catches the defect without eyes: `parent.height - (child.y + child.height)` must equal the expected gap for ALL instances of the same kind.
```js
bar.constraints = { horizontal: 'MIN', vertical: 'MAX' };  // ← pin to the bottom, not just y
bar.y = toast.height - bar.height;

// check across all clones at once — a gapToBottom mismatch exposes the "detached" overlay
for (const t of toasts) {
  const b = t.findOne(n => n.type === 'RECTANGLE' && n.layoutPositioning === 'ABSOLUTE');
  if (t.height - (b.y + b.height) !== 0) throw new Error('overlay detached from the bottom: ' + t.name);
}
```

### stretch-constrained-child-drifts-y-when-hugged-inside-a-plain-frame


**Principle:** For a child of a `layoutMode:'NONE'` frame (plain, not auto-layout) with `constraints.vertical: 'STRETCH'`, itself switched to auto-layout `primaryAxisSizingMode = 'AUTO'` (hug), Figma **also shifts its own `y`** when recomputing the height, trying to keep the node's centre in place rather than leaving it top-pinned. This is not the behaviour of auto-layout itself (hug on an auto-layout frame doesn't touch `y` by itself) — it's the STRETCH constraint reacting to the node's size change inside its NONE parent; the same mechanism that normally moves STRETCH children when the parent itself resizes, only here the trigger is the CHILD's resize, not the parent's.
**Symptom:** after `child.primaryAxisSizingMode = 'AUTO'` the node's new height is right but `child.y` isn't: the shift is roughly half the height gain (`Δy ≈ −Δheight/2`), and any subsequent computation of NEIGHBOURING nodes' positions (e.g. "re-pin the bottom fixed chat under the new bottom edge") based on the OLD read `child.y` is wrong by yet another step — the error accumulates across calls if `y` isn't re-read at the very last moment.
**Pattern:** (1) first read `child.constraints.vertical` — if `STRETCH` (not `MIN`), account for the fact that both the node's own resize and a subsequent parent resize will move its `y`; (2) resize the PARENT (if it grows too) BEFORE forcing positions; (3) set all final `x`/`y` (including the STRETCH node and its MAX-pinned neighbours) explicitly as the LAST step of the script, after all resize operations — so that no later resize can move them.
```js
// ❌ WRONG — child.y used right after its own resize, before the parent's final resize
child.primaryAxisSizingMode = 'AUTO';
const belowY = child.y + child.height; // child.y already shifted by the STRETCH constraint, but the parent isn't resized yet
sibling.y = belowY; // on the parent's next resize child.y shifts AGAIN — sibling.y goes stale

// ✅ RIGHT — parent resize first, then forced x/y on all involved nodes as the last step
parent.resize(parent.width, targetHeight);
child.x = 0; child.y = knownGoodY;
sibling.x = 0; sibling.y = knownGoodY + child.height;
```

### bottom-pinned-constraint-follows-parent-resize

**Principle:** A child node with `constraints.vertical: 'MAX'` (pinned to the parent's bottom in the Figma UI — "pin to bottom") AUTOMATICALLY recomputes its `y` on a programmatic `parentFrame.resize(width, newHeight)` to stay at the new bottom (`y = newHeight - childHeight`), without an explicit manual move. This is expected, useful behaviour (not a bug) — but if new content is planned to go "into the space that appears" next to that pin, there may be no space left after the resize: the pin simply travelled with the new bottom rather than staying at its old position and freeing a gap.
**Symptom:** after increasing a frame's height (e.g. to remove clipping — see `clipscontent-true-with-stale-height-hides-content-from-canvas-and-export` in `mcp-and-environment.md`) the planned "gap at the bottom for a new row" turns out to be almost zero: the element that was supposed to stay put moved to the new edge together with the rest of the bottom.
**Pattern:** before computing the gap for new content, read `constraints.vertical` on all children that may be pinned to the bottom/top/centre — factor their final position AFTER the resize into the space calculation, not before. The cheap way — do the resize, then re-read the pinned node's position, and compute how much free space really remains from that.
```js
const before = pinnedNode.y; // before resize — useless for the space calculation
parentFrame.resize(parentFrame.width, newHeight);
const after = pinnedNode.y;  // after resize — this is the real boundary
// place new content strictly above `after`, with the needed margin
```

**Compounding variant (double shift), when the pinned node's position is set BY HAND BEFORE the parent's resize, already computed "with" the future growth:** `pinnedChild.y = newBottomEdge; parentFrame.resize(w, newHeight);` yields NOT `newBottomEdge` but `newBottomEdge + (newHeight - oldHeight)` — the resize itself adds another identical shift ON TOP of the manually set one, because the constraint recomputation is applied to the current (already manually shifted) `y` as if it were the old value. The symptom is distinguishable from "just a small gap" by the final position being ENTIRELY outside the parent (e.g. `child.y > parentFrame.height`; the node leaves past the bottom edge). Fix — the order already in the example above: parent resize FIRST, final `x`/`y` of pinned children as the LAST step of the script, never before. Confirmed twice on one mobile chat file — first a message composer (bottom-pinned) in an open chat moved from the expected `y:1256` to an actual `y:1724` (the delta `468` duplicated), then the same mechanism recurred on a disabled composer in a closed chat (`y:872` expected → `y:928` actual, delta `56` duplicated) — both times because the position was set by hand BEFORE, not after, `chatFrame.resize`.

**The same repin fires on a SELF-RESIZE of the pinned node too, without a single `parentFrame.resize` in the script.** If the pinned (`constraints.vertical: 'MAX'`, `layoutPositioning: 'ABSOLUTE'`) child's own `height` shrank (e.g. an inner TEXT was removed and its auto-layout hug parent recomputed the height), Figma moves `y` so that the bottom edge (`y + height`) stays in place — even if nothing was explicitly resized at the OUTER parent's level. The symptom is the reverse of the main section: not "detached from the bottom" but "pulled itself to the bottom without a single line of code for it" — easy to take for a bug / an unapplied edit on a quick before/after check of `y`, if you don't account for the fact that `.remove()` of a child node also triggers the constraint-pin recomputation. Verified on a mobile chat app file — a bottom sheet docked to the bottom of an 800-high viewport frame lost a caption line (`content.primaryAxisSizingMode:'AUTO'` recomputed the sheet height 504→460), and `y` recomputed itself from `296` to `340` (`340+460=800`, the same bottom edge) without an explicit `parentFrame.resize` — a manual pass-through fix (`sheet.y = 800 - sheet.height`) turned out to be a no-op; the value was already right.

**Also:** the double shift applies to `MAX`/`CENTER`/`SCALE` constraints generally, not only bottom pins — read `child.constraints` before assuming a manual `y` will stay final. Make the final correction after the resize by anchoring to an untouched `MIN`/`MIN` neighbour (e.g. `composer.y = banner.y + banner.height`), not by delta arithmetic on the pinned node's own pre-resize `y`.

### absolute-positioned-child-cannot-fill-use-constraints-for-pinned-overlay


**Principle:** An element that should visually "float" over/inside an auto-layout parent outside the normal flow (an alert banner pressed to the bottom of a scrollable area while the message list above grows independently) is placed via `layoutPositioning: 'ABSOLUTE'`. But `layoutSizingHorizontal: 'FILL'` is **incompatible** with `ABSOLUTE` (see the official API error: `"FILL cannot be set on absolute positioned auto-layout children"`, documented in the `figma-use` skill's error table) — stretching an ABSOLUTE child to the parent's width must be done through **legacy `constraints`** (`{horizontal: 'STRETCH', vertical: 'MAX'}` etc.), which for ABSOLUTE children of an auto-layout parent remain a working, non-deprecated mechanism (unlike ordinary flow children, where constraints are ignored in favour of `layoutSizingHorizontal/Vertical`).
**Symptom:** `element.layoutPositioning = 'ABSOLUTE'; element.layoutSizingHorizontal = 'FILL';` — throws on the second line. Alternative trap: if instead of `constraints` you leave `layoutSizingHorizontal` undefined/`FIXED` — the element won't stretch in width when the parent resizes (the very bug that usually leads to needing this pattern — "the banner doesn't stretch like everything around it").
**Pattern:** `element.layoutPositioning = 'ABSOLUTE'` → `element.constraints = { horizontal: 'STRETCH', vertical: 'MAX' }` (or the needed combination) → set `x`/`y` by hand (constraints don't override the initial position, only the behaviour on parent resize — see `bottom-pinned-constraint-follows-parent-resize` above).
```js
alert.layoutPositioning = 'ABSOLUTE';
alert.constraints = { horizontal: 'STRETCH', vertical: 'MAX' }; // NOT layoutSizingHorizontal='FILL' — it throws
alert.x = 16;                              // left inset, mirrors the parent's padding
alert.y = body.height - alert.height;      // press to the bottom
```

### absolute-overlay-zorder-and-stale-geometry-after-resize

**Principle:** An absolutely positioned overlay sibling (`layoutPositioning: 'ABSOLUTE'`) inside an auto-layout container renders in z-order according to its position in `children` — if it comes AFTER label/value in the children list and carries an opaque fill, it is drawn OVER them, fully covering the text, rather than serving as a background under them. Separately, its own `x`/`y`/`width`/`height` are static numbers pinned to the container's specific geometry at creation time; a later change of the container's size (a cell orientation change, a row height reduction) doesn't recompute them.
**Symptom:** an overlay intended as a background backing (hover tint) kills the text's visibility at `visible=true`; the same or a neighbouring overlay instance (a button icon) sticks out of the container or runs onto neighbouring content after the parent's size changes, although nobody touched it directly.
**Pattern:** for a background overlay — keep it FIRST in children (`parent.insertChild(0, overlay)`), don't add via `appendChild` (puts it last). After any size change of a container carrying absolute overlays — explicitly recompute/re-set their `x`/`y`/`width`/`height` relative to the new geometry; don't rely on them "adapting by themselves".
```js
// the background — first, so it doesn't cover the content
container.insertChild(0, hoverTint);
hoverTint.resize(container.width, container.height); // recompute to the current size; don't leave the old value
```

### manual-fixed-gap-row-reflow-after-resizing-one-item

**Principle:** When several nodes form a "row" through MANUAL positioning (same Y, each next X = previous X + width + a fixed gap) — NOT auto-layout — changing the width of ONE element doesn't move the neighbours automatically (unlike auto-layout, where itemSpacing keeps the gap by itself). An explicit reflow of all elements AFTER the changed one is needed.
**Symptom:** after `resize` of one frame in the row it overlaps the next neighbour (or forms an uneven gap), although the resize itself ran without errors; the collision is caught only by an explicit bbox check, not by eye on a single-frame screenshot.
**Pattern:** sort all row elements by current `x` (with a common parent raw `.x` is directly comparable — no `absoluteTransform` needed), walk left to right, recompute `x = runningX; runningX += width + GAP`. Then check whether the last element crossed the containing SECTION/FRAME's edge — `resizeWithoutConstraints` the container to the new `maxRight` if needed.
```js
const GAP = 100;
const items = [...container.children].sort((a, b) => a.x - b.x);
let runningX = items[0].x;
for (const item of items) {
  item.x = runningX;
  runningX += item.width + GAP;
}
```

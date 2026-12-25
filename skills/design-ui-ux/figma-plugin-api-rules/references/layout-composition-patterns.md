---
name: figma-plugin-api-rules/layout-composition-patterns
description: Read when converting absolute/html layouts to auto-layout or composing rows with mixed alignment — full detail for layout-and-geometry.md §9.
---

# layout-composition-patterns — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### axis-spread-heuristic-misclassifies-2d-grid-as-single-row-explodes-width

**Principle:** The heuristic "compare the children's X spread and Y spread, pick HORIZONTAL/VERTICAL by the larger" is correct only for true 1D rows/columns. On a true 2D grid (N rows × M columns, e.g. a Compare Features block — 16 feature cards 3 per row, 6 partial rows) BOTH X and Y vary across all children — the heuristic still picks ONE axis (whichever spread is larger) and lays ALL N×M children out in a single row/column. Result: the container's width/height explodes to the sum of all cells along that axis (16 cards × ~334 px ≈ 5087 px instead of the original 980 px), and HUG parents further up the tree (VERTICAL, `counterAxisSizingMode:'AUTO'`) inherit the bloated size and shift the whole section (in the observed case to x=-1758; the content visually vanished beyond the frame's viewport).
**Symptom:** after a batch auto-layout conversion the frame screenshot shows content up to a certain section and EMPTINESS after it — not broken elements but absence: the content physically moved outside the clipped frame because of a bloated HUG ancestor. Diagnosis: walk the `Page content`-like chain of parents and compare `child.width` with the expected (980 for the neighbours, 5087+ for the culprit) — the culprit is ONE node an order of magnitude wider than its siblings at the same level.
**Pattern:** before converting — if a frame has MANY children (>6–8) and they don't sort cleanly by one coordinate (i.e. both X and Y vary meaningfully, neither is "almost constant") — it's a grid candidate, not a row/column; skip-and-report rather than forcing an axis. If already broken — restore the EXACT original x/y of every child from the PRE-conversion snapshot (the pre-conversion diagnostics must save the original coordinates precisely for this rollback) and return `layoutMode='NONE'`; do NOT try to guess `layoutWrap:'WRAP'` blindly from residual data. Cross-check signal: if a sibling file (same pattern library, same component) already went through the same cleanup earlier — check how that section looks THERE before inventing grid auto-layout anew: the reference file (a profile-detail paywall screen) turned out to keep the identical 16-card Compare table as a PLAIN `layoutMode:'NONE'` with absolute x/y — the same deliberate choice to "leave it a flat grid", not an auto-layout hack.
```js
// Grid-candidate detector (run BEFORE conversion, not after):
function looksLikeGrid(node) {
  const kids = node.children;
  if (kids.length < 6) return false;
  const xs = new Set(kids.map(k => Math.round(k.x)));
  const ys = new Set(kids.map(k => Math.round(k.y)));
  return xs.size >= 3 && ys.size >= 3; // several unique X AND several unique Y → grid, not row/column
}
// Rollback of an already-broken node — restore from the saved pre-conversion snapshot, don't recompute:
table.layoutMode = 'NONE';
table.resize(980, 665); // original values
for (const [id, pos] of Object.entries(originalPositions)) { const c = await figma.getNodeByIdAsync(id); c.x = pos.x; c.y = pos.y; }
```

### html-to-figma-frames-keep-paint-order-sort-by-y-before-autolayout


**Principle:** In a frame that arrived from html-to-figma with `layoutMode: 'NONE'`, the children lie in paint order (z-order), NOT in visual top-to-bottom order: absolute coordinates keep the picture right, so the discrepancy is invisible until the frame becomes auto-layout. At the moment of `node.layoutMode = 'VERTICAL'` the coordinates stop applying, and the block silently reassembles in the order of the `children` array.
**Symptom:** after enabling auto-layout the content swaps places (in the case — the "Seeking: …" line moved into the name's place), with no error, correct sizes, and without looking at a screenshot it passes as a correct conversion.
**Pattern:** capture the `y` (or `absoluteTransform[1][2]`) of all children BEFORE changing `layoutMode`, enable auto-layout, then lay them out with `insertChild(i, child)` in ascending order of the captured `y`. Relying on names (`div.mx1-5:margin` occurs three times per block) is useless — sort by geometry or by recognised text content.
```js
const order = frame.children.map(c => ({ c, y: c.y })).sort((a, b) => a.y - b.y).map(o => o.c);
frame.layoutMode = 'VERTICAL';
order.forEach((c, i) => frame.insertChild(i, c));
```

### overlapping-siblings-are-not-expressible-in-auto-layout-move-the-fill-onto-the-frame

**Principle:** A "backing + icon on top" pair as two siblings (ELLIPSE + INSTANCE in one frame) can't be expressed in auto-layout — auto-layout lays children out edge to edge, not layered. The right form: the fill, radius and shadow move onto the FRAME itself, the frame gets padding, and one child remains inside — the icon. This is both closer to the CSS original (`.circle` + `.icon-padding`) and removes a redundant node.
**Symptom:** the button remains the only `layoutMode: 'NONE'` frame in the subtree after everything else is converted; trying to enable auto-layout on it lines up the ellipse and the icon in a row.
**Pattern:** before removing the backing, check where the effect/shadow style really hangs — on the frame or on the ellipse (`effectStyleId` can be on either); if needed move it onto the frame BEFORE `.remove()`, otherwise the shadow disappears silently.
```js
const el = btn.findOne(n => n.type === 'ELLIPSE');
if (el && el.effectStyleId) await btn.setEffectStyleIdAsync(el.effectStyleId);
btn.layoutMode = 'HORIZONTAL';
btn.paddingTop = btn.paddingRight = btn.paddingBottom = btn.paddingLeft = 12;
btn.fills = [circleFill]; btn.cornerRadius = 27;
if (el) el.remove();
btn.layoutSizingHorizontal = 'HUG'; btn.layoutSizingVertical = 'HUG';
```

### spacing-merge-additive-padding-not-validated-against-childs-own-sizing

**Principle:** Collapsing a single-child "spacing" wrapper — adding the wrapper's padding to the child's own padding and dropping the wrapper — typically reports only "transferred" as its success signal and does NOT check the result against the child's actual geometry/sizing mode. If the child stays `layoutSizingHorizontal/Vertical = 'FIXED'` (not HUG) — the summed padding is applied to a box whose size does NOT change, and may yield structurally contradictory values (the padding along one axis in total LARGER than the box's size along that axis). If the child is `FILL` in the context of the ORIGINAL (narrower) parent — once the wrapper is removed and the child occupies its slot in a WIDER grandparent, `FILL` makes it stretch to the new (wider) width, losing the intended side margins the wrapper used to provide.
**Symptom (FIXED child):** `paddingTop + paddingBottom` (or left+right) after the merge doesn't visibly break the render if alignment = `CENTER`/`CENTER` (padding is ignored for positioning under exact alignment), but the data is internally contradictory — noticeable only by reading properties (`padding.t + padding.b > node.height`), not on a screenshot.
**Symptom (FILL child):** the element stretches to the full width/height of the NEW parent, losing the side margins the removed wrapper used to give — visible on a screenshot as "missing margins" (e.g. a search input flush with the screen edges instead of indented like the neighbouring rows).
**Pattern:** after such a merge — don't trust the "transferred" flag; check explicitly: (1) `paddingTop+paddingBottom <= child.height` AND `paddingLeft+paddingRight <= child.width` — if exceeded, decide deliberately: either `FIXED` + `CENTER` alignment makes the padding decorative (can be zeroed), or a different distribution is really needed (`SPACE_BETWEEN` instead of a large `itemSpacing`, etc.); (2) if the child's `layoutSizingHorizontal/Vertical` is `FILL`, compare with the SIBLINGS in the new parent: if they THEMSELVES use `FILL` + their own padding (the shared convention) — keep `FILL` but roll the padding back to the original (NOT doubled) values, rather than switching to `FIXED` with a smaller width.
```js
// after the merge — contradiction check
const c = await figma.getNodeByIdAsync(replacementId);
if ((c.paddingTop||0) + (c.paddingBottom||0) > c.height || (c.paddingLeft||0) + (c.paddingRight||0) > c.width) {
  // padding exceeds the box itself — decide: zero it (if alignment makes it decorative) or recompute the layout
}
// if the child is FILL — compare with siblings in the NEW parent for the shared convention (all FILL+padding, or all FIXED+width)
```

### autolayout-per-item-alignment-needs-row-wrapper-not-layoutalign


**Principle:** `layoutAlign` (`MIN`/`CENTER`/`MAX`) is a deprecated per-child counter-axis alignment override; the modern API requires **all** children of one auto-layout parent to have THE SAME counter-axis alignment, set on the parent via `counterAxisAlignItems` (see the `plugin-api-standalone.d.ts` comment on `layoutAlign`: "Counter axis alignment is now set on the auto-layout frame itself... this means all layers in an auto-layout frame must now have the same counter axis alignment"). A list of messages/cards where each item aligns ITS OWN way (left for one, right for another — the typical chat-bubble pattern) can't be expressed through one VERTICAL auto-layout with a shared `counterAxisAlignItems` — it's a SHARED property across all children at once.
**Symptom:** an attempt to give different children of one VERTICAL auto-layout list different `layoutAlign` either has no visible effect (deprecated values are silently ignored in favour of the parent's `counterAxisAlignItems`), or (if setting `counterAxisAlignItems` on the parent) all items collapse to ONE alignment, losing the left/right alternation.
**Pattern:** wrap each item in its own HORIZONTAL row wrapper (`itemSpacing: 0`, zero padding, `layoutSizingHorizontal: 'FILL'` relative to the list), and set **`primaryAxisAlignItems`** ON THAT ROW (`'MIN'` for left, `'MAX'` for right, `'CENTER'` if needed) — since each row wrapper is a SEPARATE auto-layout frame with its own independent `primaryAxisAlignItems`, per-item alignment is restored without breaking the "one counterAxisAlignItems per parent" rule (the rule applies to the counter axis of ONE parent, not across independent sibling row wrappers).
```js
const row = figma.createAutoLayout('HORIZONTAL', {
  itemSpacing: 0, paddingTop: 0, paddingRight: 0, paddingBottom: 0, paddingLeft: 0,
  primaryAxisAlignItems: isOwnMessage ? 'MAX' : 'MIN', // per row, not per child on the shared parent
});
row.fills = [];
list.appendChild(row);
row.appendChild(bubble);
bubble.layoutSizingHorizontal = 'HUG';
row.layoutSizingHorizontal = 'FILL'; // the row itself stretches to the list's full width
```

### align-icon-to-multiline-text-sibling-top-via-fill-height-padding-wrapper

**Principle:** In a HORIZONTAL auto-layout, [a multi-line text block with its own `paddingTop`] sits next to [a fixed-size icon] — the icon must sit "on the grid", its top edge level with the FIRST line of text, not centred on the whole block (which "floats" below the title's baseline with two-line text). No need to compute the offset by hand as a number. Solution: wrap the icon in a HORIZONTAL frame with `layoutSizingVertical='FILL'` (stretches to the parent's full height, automatically adapting to the neighbouring text block's HUG height) and **the very same `paddingTop` token** as the text block — the padding shifts the icon down by exactly as much as the first line of text is already shifted by the block's internal paddingTop; both top edges coincide automatically without magic numbers and stay in sync if the padding token ever changes.
**Pattern:**
```js
const wrapper = figma.createAutoLayout('HORIZONTAL', { name: 'Close wrapper — top align' });
wrapper.primaryAxisAlignItems = 'MAX';   // pin the icon to its right edge inside the wrapper (HUG width)
wrapper.counterAxisAlignItems = 'MIN';   // semantically "to the top"; with FILL height on both children it often has no visible effect any more, but doesn't hurt
wrapper.paddingTop = wrapper.paddingBottom = 12;
wrapper.setBoundVariable('paddingTop', mToken);   // THE SAME token as paddingTop on the neighbouring text block
wrapper.setBoundVariable('paddingBottom', mToken);
wrapper.appendChild(closeIconInstance);
headerRow.insertChild(iconIndex, wrapper);        // the wrapper takes the place where the bare icon was
wrapper.layoutSizingHorizontal = 'HUG';           // width — snug to the icon (24 px)
wrapper.layoutSizingVertical = 'FILL';            // height — stretches with the text block
headerRow.counterAxisAlignItems = 'MIN';
```
**Why not just `counterAxisAlignItems='CENTER'` on the parent:** centring places the icon at the centre of the WHOLE text block (title + subtitle); fine for a single-line title without a caption, but doesn't read as "aligned to the grid" with multi-line text.

### inserting-siblings-into-fill-anchored-row-breaks-implicit-spacer


**Principle:** A row of two children where the first is `layoutSizingHorizontal: 'FILL'` (e.g. a title) and the second `HUG` (e.g. a button group) is a common way to press the second child to the right edge WITHOUT an explicit `primaryAxisAlignItems: 'SPACE_BETWEEN'`: the first child eats all free space; the second simply ends up after it. This works only while the row holds EXACTLY those two children. Inserting new siblings BETWEEN the FILL element and the one it was pushing (e.g. a badge and a toggle between the title and the button group) doesn't break the script — the FILL element is still the only one eating free space — but visually creates an empty gap BETWEEN the FILL element's real content (e.g. the title text) and the next sibling, because FILL considers itself the owner of all unoccupied width of the row, not just the space up to the nearest neighbour.
**Symptom:** after inserting new siblings between the historical FILL element and what used to be its only neighbour — a visible gap where there was none before (with two children); the FILL element and its immediate neighbour still look "butted" structurally (`appendChild`/`insertChild` ran without errors; `x`/`width` read correctly); the bug is purely visual and not caught by a structural check (`get_metadata` shows a valid row without collisions).
**Pattern:** before inserting a new sibling into an EXISTING auto-layout row — check which of the current children has `layoutSizingHorizontal: 'FILL'`, and ask why: if it's an implicit spacer (FILL is used not because the content needs the full width but to push the next neighbour to the edge) — on insertion between them that role must either move onto a new dedicated spacer node, or the whole row must be rebuilt as a pair of groups (`[title-group]` HUG + `[actions-group]` HUG) with `primaryAxisAlignItems: 'SPACE_BETWEEN'` on the parent — which is usually the more faithful analogue of the real markup anyway (see `screen-from-code.md`). Don't leave the historical FILL as is just because the script throws no error.
```js
// ❌ there were 2 children (title FILL + actions HUG) — worked as an implicit spacer
// now 4 (title FILL + badge + toggle + actions) — title still eats the extra space,
// but now BEFORE badge, not before actions — a visible gap between the title text and badge
row.insertChild(1, badge);   // between the FILL title and the HUG actions
row.insertChild(2, toggle);

// ✅ title switches to HUG (+ max-width/truncation if the code sets it),
// title+badge+toggle are grouped into a separate HUG sub-row, actions stays separate,
// SPACE_BETWEEN — on the parent row, not FILL — on title
title.layoutSizingHorizontal = 'HUG';
const leftGroup = figma.createAutoLayout('HORIZONTAL', { itemSpacing: 12 });
[title, badge, toggle].forEach(n => leftGroup.appendChild(n));
row.appendChild(leftGroup); row.appendChild(actionsGroup);
row.primaryAxisAlignItems = 'SPACE_BETWEEN';
```

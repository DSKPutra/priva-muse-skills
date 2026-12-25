---
name: figma-plugin-api-rules/layout-positioning
description: Read when positioning or reordering children of an auto-layout frame, or content is centred/shifted unexpectedly — full detail for layout-and-geometry.md §3.
---

# layout-positioning — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### autolayout-child-x-assignment-orphans-node

**Principle:** Manually assigning `.x`/`.y` to a child of an auto-layout frame (layoutMode HORIZONTAL/VERTICAL) does not position the node — with no error the node is silently reparented to the page as a top-level orphan, visible only in the NEXT call; change children's order and positions only via `insertChild` / `appendChild`.
**Symptom:** the script "succeeds" and the return shows the new `.x`, but on the next read `node.parent === page` and the siblings snapped back to their old positions.
**Pattern:** diagnosis: `parent.layoutMode !== 'NONE'` + `child.layoutSizingHorizontal === 'FIXED'` → x is effectively read-only; move via `parent.insertChild(targetIdx, node)`.
```js
// ❌ WRONG — clone an auto-layout child + manual x → the node escapes to the page
const clone = srcHeader.clone();       // the clone lands correctly in headerRow next to the source
clone.x = 2236;                        // ⚠️ "succeeds" in this call, but on the NEXT read — clone.parent === page!

// ✅ RIGHT — don't touch .x at all, move via insertChild (order → automatic position recalculation)
const clone = srcHeader.clone();                                   // lands next to the source
const targetIdx = headerRow.children.findIndex(c => c.id === balanceHeaderId);
headerRow.insertChild(targetIdx, clone);                           // auto-layout recomputed x of every column itself
```

**Conflicting report:** `autolayout-manual-xy-silently-ignored-order-controls-position` below reports manual coordinates on an in-flow child as silently ignored, with the node staying in place — not orphaned. Both outcomes are on record; either way, never assign manual coordinates to in-flow children, and verify `parent` in a separate call if it happens.

### clone-into-autolayout-inherits-stale-layoutpositioning

**Principle:** `sourceNode.clone()` + `autoLayoutParent.appendChild(clone)` does not guarantee that the clone respects manually set `x`/`y` — if the clone's `layoutPositioning` stayed `'AUTO'` (inherited from the source parent's context, e.g. `layoutMode: 'NONE'`, where the property had no effect), the new auto-layout parent (`VERTICAL`/`HORIZONTAL`) pulls the clone into the flow and recomputes its position, ignoring the assigned `x`/`y` — visually the clone "drifts" down/sideways and overlaps unrelated neighbours.
**Symptom:** an overlay element (tooltip, badge, courtesy cursor icon) cloned from a frame with `layoutMode: NONE` and inserted into a frame with `layoutMode: VERTICAL/HORIZONTAL` renders in an unexpected place (e.g. under a button, stretching the parent's height), although `x`/`y` were explicitly assigned right after `appendChild`.
**Pattern:** after `appendChild` of a clone into an auto-layout parent — always set `clone.layoutPositioning = 'ABSOLUTE'` explicitly BEFORE (or right after) assigning `x`/`y`; never rely on the inherited value. Check `parent.layoutMode` in advance (`'NONE'` vs `'VERTICAL'/'HORIZONTAL'`) — if auto-layout, `ABSOLUTE` is mandatory for any manually positioned overlay.
```js
const clone = template.clone();
autoLayoutParent.appendChild(clone);
clone.layoutPositioning = 'ABSOLUTE'; // mandatory if autoLayoutParent.layoutMode !== 'NONE'
clone.x = 272;
clone.y = 12;
```

### layoutpositioning-auto-blocks-manual-x-assignment

**Principle:** Direct assignment of `node.x` on a child of an auto-layout parent silently has no effect if `node.layoutPositioning === 'AUTO'` (it participates in the flow) — the engine recomputes the position by flow logic (order / itemSpacing / align) immediately, regardless of an explicit `.x` assignment in the same script. No error; the `return` value may even show the "applied" number if `.x` is read before the recomputation, but on the next inspection call the position is unchanged.
**Symptom:** a script repositioning an icon/overlay finishes without errors, the `return` shows `oldX===newX` (unchanged), although the formula and the parent width are right.
**Pattern:** before a direct `.x`/`.y` — first `node.layoutPositioning = 'ABSOLUTE'`, then assign coordinates (the node must already be appended; see `createautolayout-default-size-hug-collapse` in `../SKILL.md` about the right ABSOLUTE-after-appendChild order).
**Side effect that is easy to miss:** switching a child from `AUTO` to `ABSOLUTE` removes it from the parent's flow computation — if there is a FILL sibling nearby (e.g. a text block whose width was computed as "available space minus the icon"), that sibling silently GROWS into the freed space (including the freed itemSpacing). If that FILL width was a deliberate reserve (e.g. "leave 48 px for the icon" — such reserves belong in your project-specific notes), the reserve disappears once the icon becomes ABSOLUTE, and the sibling must be pinned SEPARATELY: `sibling.layoutSizingHorizontal = 'FIXED'; sibling.resize(reservedWidth, sibling.height)` — don't expect FILL to hold the old width by itself.
```js
const icon = await figma.getNodeByIdAsync(iconId);
icon.layoutPositioning = 'ABSOLUTE';           // without this the n.x below is a no-op
icon.x = icon.parent.width - icon.width - 16;

// the sibling whose FILL width held the reserve for the icon — pin explicitly
const value = await figma.getNodeByIdAsync(valueId);
value.layoutSizingHorizontal = 'FIXED';
value.resize(264, value.height);               // the same reserve, independent of the icon's presence in the flow
```

### new-instance-in-autolayout-defaults-to-auto-positioning

**Principle:** `masterComponent.createInstance()` inside an auto-layout parent creates the instance with `layoutPositioning='AUTO'` by default — a direct `x`/`y` assignment RIGHT AFTER `appendChild` is silently ignored (the parent recomputes the position by auto-layout flow on every render). This differs from cloning an EXISTING instance of the same component (e.g. from a donor page) — if the original's `layoutPositioning` was already `ABSOLUTE` (typical "floating" component behaviour), the clone inherits that value and manual x/y works at once.
**Symptom:** `instance.x = 24` throws no error, but `get_metadata` / a re-read shows `x=0` (or an auto-computed position) — the assignment "didn't stick", although there were no other mutations between the set and the read.
**Pattern:** before setting x/y on a CREATED (not cloned) instance inside auto-layout — explicitly `instance.layoutPositioning = 'ABSOLUTE'`, then `instance.x =` / `instance.y =`.
```js
const actionBar = actionBarMaster.createInstance();
mainContent.appendChild(actionBar);
actionBar.x = 24; actionBar.y = 626; // ❌ ignored — mainContent is auto-layout, positioning=AUTO by default

actionBar.layoutPositioning = 'ABSOLUTE'; // ✅ this first
actionBar.x = 24; actionBar.y = 626; // now applies and stays
```

### insertchild-reorder-index-relative-to-current-state-not-original

**Principle:** `autoLayoutFrame.insertChild(index, existingChild)`, when reordering SEVERAL children over several consecutive calls, counts `index` from the CURRENT state of the children array at the moment of each call, not from the original (pre-reorder) state — planning final indices "on paper" from the original list and blindly applying them as a series of calls gives the wrong order once one `insertChild` has already shifted the other elements.
**Symptom:** after a series of `insertChild` calls the final order doesn't match the expectation — e.g. two elements that should have been separated by a divider end up adjacent, and the divider "disappears" from the middle (it actually just moved to another position).
**Pattern:** after each `insertChild` — re-read `parent.children.map(c => c.id)`; don't rely on indices computed before the first call of the series. For a 2-element swap ONE `insertChild` with a recomputed (not original) index of the second element is usually enough.

### autolayout-manual-xy-silently-ignored-order-controls-position


**Principle:** Manually assigning `.x`/`.y` to a child inside an auto-layout parent (`layoutMode` = `HORIZONTAL`/`VERTICAL`) is silently ignored by the auto-layout engine — the real position is recomputed from the ORDER in `parent.children` (plus `itemSpacing`), not from the assigned coordinates. `appendChild(node)` inserts the node at the END of the children list regardless of the coordinates set on it afterwards.
**Symptom:** after `parent.appendChild(newChild); newChild.x = desiredX;` the node visually lands not where `x` was set but where its actual position in the children list puts it — e.g. elements meant to go at the START of the row (`x=0,478,956…`) actually appear at the END (after the existing children), because `appendChild` added them last and the subsequent `.x` assignment was silently overwritten by the auto-layout reflow. Deceptive: the script throws no error, `node.x` right after the assignment may even read as the "right" value, but the next `get_screenshot` / recomputation shows a different order.
**Pattern:** to insert nodes at a specific position in an auto-layout row — use `parent.insertChild(index, node)` with the needed index (not `appendChild` + manual `.x`). To insert several nodes AT THE START — call `insertChild(0, nodeA); insertChild(1, nodeB); insertChild(2, nodeC)` in sequence (each next call shifts the already inserted ones). Afterwards — do NOT set `.x` by hand at all; auto-layout recomputes positions by `itemSpacing`; read `node.x` AFTER the reorder for verification, don't rely on a value assigned before it.
```js
// ❌ WRONG — appendChild puts it last; the manual .x is overwritten by auto-layout
row.appendChild(shellA); shellA.x = 0;   // actually ends up LAST in the row; x ignored

// ✅ RIGHT — insertChild controls the order; auto-layout lays out x by itemSpacing itself
row.insertChild(0, shellA);
row.insertChild(1, shellB);
row.insertChild(2, shellC);
const verifiedX = row.children.map(c => c.x); // read AFTER the reorder; don't trust .x from before
```

**Also:** after reordering, check the ancestor chain — if any level above holds `primaryAxisSizingMode:'FIXED'` (or `counterAxisSizingMode:'FIXED'` for the relevant axis), the descendant's recomputed size does not reach the top and gets clipped; switch the blocking level to `'AUTO'` by hand. Check `layoutSizingHorizontal/Vertical` on the node itself too; switching `counterAxisSizingMode` does not always sync `layoutSizing*` in both directions.

### space-between-row-single-child-does-not-snap-to-start

**Principle:** A HORIZONTAL auto-layout row with `primaryAxisAlignItems='SPACE_BETWEEN'` and two children (e.g. "title + actions button") does NOT move the remaining child to the start of the row after one of the two is removed — `SPACE_BETWEEN` with a single child visually behaves like centring / arbitrary offset, not like `MIN` (left).
**Symptom:** after `actionsGroupNode.remove()` the title text in the cloned row renders noticeably to the right of the expected left edge (not at x=0 inside the row), with no other visible cause and no other structural change.
**Pattern:** when removing one of two children in a `SPACE_BETWEEN` row — explicitly set `row.primaryAxisAlignItems = 'MIN'` (and `counterAxisAlignItems = 'MIN'` if top alignment is needed); don't expect the remaining child to "slide" to the start by itself.
```js
const titleRow = clone.findOne(n => n.name === 'Frame 2147225513'); // HORIZONTAL, was primaryAxisAlignItems='SPACE_BETWEEN'
const actionsGroup = titleRow.findOne(n => n.name === 'actions group');
actionsGroup.remove(); // removed the duplicate Actions button (design note: don't build it here a second time)
titleRow.primaryAxisAlignItems = 'MIN'; // without this the remaining text "drifts" right of centre / old space-between logic
titleRow.counterAxisAlignItems = 'MIN';
```

**Also:** a direct `child.x = 0` does not fix it — auto-layout ignores the child's x until the parent's `primaryAxisAlignItems` is `MIN`/`MAX`. If the title-row pattern (title + optional secondary link) is reused on several cloned pages and the link is removed on each, the centring returns on every clone separately; a fix on one instance does not propagate to clones made before the master pattern was fixed.

### counter-axis-center-with-asymmetric-padding-biases-content

**Principle:** `counterAxisAlignItems: 'CENTER'` on an auto-layout frame centres in-flow children (TEXT/FRAME without `layoutPositioning: 'ABSOLUTE'`) relative to the area MINUS padding, not to the frame's full height/width — asymmetric `paddingTop`≠`paddingBottom` (or `paddingLeft`≠`paddingRight` for VERTICAL) gives a STABLE, not random, visual shift of the content by `|paddingBottom - paddingTop| / 2`, identical at any frame height (33 px, 50 px, 56 px — same offset). ABSOLUTE overlays (icons, cursors, hover backings) are not affected — they are positioned directly, independent of the parent's padding/alignment.
**Symptom:** content looks consistently shifted toward one edge (e.g. the top) in ALL rows/cards with the same auto-layout structure, but is especially visible on elements with a pair of neighbours of different heights (a 1-line value next to a 2-line one) — there the skew reads as "forgot to centre" or "didn't recompute the position after resize", although the centring formula is applied correctly and uniformly everywhere. A point fix of one node by hand (recomputing its y) cures the symptom in one place, not the cause — the bug resurfaces anywhere with the same structure.
**Pattern:** before fixing "uncentred" text with point y/x coordinates — first check `row.paddingTop` vs `row.paddingBottom` (and left/right for VERTICAL). If asymmetric and `counterAxisAlignItems === 'CENTER'` — just equalise the padding (usually 0 on both sides if the width/height is already pinned via `resize` in FIXED mode) and let the auto-layout engine recompute the in-flow children's positions by itself — without a single manual y coordinate. ABSOLUTE overlays (icon-box, nav icons, hover tint, cursors) are untouched by padding — they must be repositioned separately, by hand, with the true-centre formula (`(H - childHeight) / 2`), since they take no part in the auto-layout computation.
```js
// Diagnosis BEFORE a point fix of coordinates:
const row = await figma.getNodeByIdAsync(fieldRowId);
console.log(row.counterAxisAlignItems, row.paddingTop, row.paddingBottom);
// 'CENTER', 0, 16  → the asymmetry explains a systematic 16/2=8 px upward shift

// ❌ WRONG — fix every shifted label/value by hand with a compensation formula
label.y = (row.height - label.height) / 2 - 8; // the "magic" -8 is actually the padding bug, not a constant

// ✅ RIGHT — remove the asymmetry, let auto-layout recompute
row.paddingBottom = 0; // was 16, paddingTop already 0
row.resize(row.width, 56); // if the height must be pinned too — resize AFTER or BEFORE, order doesn't matter for padding
// label/value now centre truly, without a single manual coordinate

// ABSOLUTE overlays — separately, padding doesn't apply to them:
iconBox.y = (56 - 32) / 2; // 12, the true centre by formula
```

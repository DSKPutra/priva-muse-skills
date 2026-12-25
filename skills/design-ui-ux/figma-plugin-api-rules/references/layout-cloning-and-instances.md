---
name: figma-plugin-api-rules/layout-cloning-and-instances
description: Read when cloning nodes/instances, extracting children, or resizing instance sublayers and component sets — full detail for layout-and-geometry.md §7.
---

# layout-cloning-and-instances — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### clone-reference-frame-check-size

**Principle:** A top-level "reference frame" may turn out to be a page-sized wrapper with a single small real component inside — before `.clone()` compare `ref.width`/`ref.height` with the expected content size, and on a large mismatch clone the real compact sub-frame from `ref.children`, not the wrapper.
**Symptom:** a blind `.clone()` yields a giant, nearly empty clone (e.g. 1440×1024 instead of 426×160) covering neighbouring grid cells.

### createnodefromsvg-orphan-nodes

**Principle:** If `figma.createNodeFromSvg(svgString)` succeeds but the following code throws BEFORE `parent.appendChild(result)`, the node stays an orphan on the page root at (0,0) — in batch creation dozens of orphan nodes pile up and litter the canvas.
**Pattern:** always wrap creation in try + an immediate `appendChild` BEFORE any other operation that may throw; in catch — `node.remove()` if the node was created.
```js
let node;
try {
  node = figma.createNodeFromSvg(svgString);
  parentFrame.appendChild(node);  // critical: BEFORE any other ops that may throw
  // ... other modifications after
} catch (e) {
  if (node && !node.removed) node.remove();
  throw e;
}
```

### clone-then-extract-child-leaves-orphaned-wrapper-at-page-level


**Principle:** The pattern `const wrapper = donor.clone(); const child = wrapper.children.find(...); targetParent.appendChild(child);` moves only `child` INTO targetParent, while the `wrapper` ITSELF (already separated from `child` after the `appendChild`, which physically detaches the moved node) stays hanging as a separate top-level node on the current page (see the related core rule `clone-reparents-to-currentpage-if-source-not-on-currentpage` in `../SKILL.md` — this also covers the fact that `wrapper` was never explicitly removed).
**Symptom:** a page-wide collision check suddenly shows N extra top-level nodes named after the donor (e.g. the content-body wrapper) that weren't in the page plan — usually located near (0,0) or wherever `figma.currentPage` was at clone time; visually an empty frame with one orphaned text node (e.g. the donor's section heading, left without its original body).
**Pattern:** either (a) don't clone the whole `donor` if only one of its children is needed — clone THE needed child directly (`donor.children.find(...).clone()`), or (b) after extracting the needed child from `wrapper.clone()` explicitly call `wrapper.remove()`. The final page-wide collision check before screenshot QA (already a mandatory item of the guardrail checklist) catches these orphans — provided it runs AFTER all clone-and-extract operations, not only after the main assembly.

### clone-into-plain-frame-with-scale-constraints-distorts-on-resize


**Principle:** A cloned INSTANCE with `constraints={horizontal:'SCALE', vertical:'SCALE'}` (a frequent default for small icon instances inside third-party components), placed via `appendChild` into a NEW `figma.createFrame` (default size 100×100), gets visually DISTORTED (loses proportions) if that new frame is later resized via `.resize(w, h)` to dimensions with a different aspect ratio from the original 100×100 — the SCALE constraint scales the child PROPORTIONALLY to the parent's size change instead of keeping its original size.
**Symptom:** an icon (e.g. an x-circle icon, normally 24×24) renders as a squashed oval/ellipse instead of a circle — on inspection `icon.height` is a fractional number far below 24 (e.g. 5.76) while `icon.width` stayed 24. The arithmetic matches the parent's compression factor: `newParentHeight / 100 * originalIconHeight` (e.g. `24/100 * 24 = 5.76`) — confirming the cause is the SCALE constraint reacting to the **default** 100×100 size of the freshly created `createFrame`, not to an intermediate size the cloned icon "expected".
**Pattern:** before placing a third-party cloned instance into a new `figma.createFrame` that will then be resized — either (a) right after `appendChild` set `icon.constraints = {horizontal:'MIN', vertical:'MIN'}` BEFORE calling `.resize` on the parent, or (b) resize the parent to its final size FIRST, then append + position the icon (no proportional scaling happens, because the parent no longer changes after the child appears). If the bug has already shown — post-hoc fix: `icon.constraints = {horizontal:'MIN', vertical:'MIN'}; icon.resize(24, 24);` (or the original correct size).
```js
// ❌ WRONG — an icon with SCALE constraints lands in a 100×100 default frame, then the frame is resized to the table column
const cell = figma.createFrame();          // default 100×100
cell.appendChild(iconClone);               // iconClone: 24×24, constraints SCALE/SCALE
cell.resize(100, 24);                      // parent 100×100 → 100×24, child squashed proportionally: 24×5.76

// ✅ RIGHT — reset constraints to MIN right after appendChild, before any parent resize
const cell = figma.createFrame();
cell.appendChild(iconClone);
iconClone.constraints = { horizontal: 'MIN', vertical: 'MIN' };
cell.resize(100, 24);                      // the child no longer scales with the parent
```

### instance-sublayer-in-none-layout-parent-blocks-resize-and-x-y-override-detach-first

**Principle:** A child inside a LIVE INSTANCE (not the master), when that child's parent is an ordinary FRAME with `layoutMode='NONE'` (not auto-layout), does NOT allow overriding `resize` (width/height) or direct `x`/`y` assignment — Figma treats such a child's geometry as "structural", bound to the master, and gives no per-instance override in a NONE-layout context. `resizeWithoutConstraints` doesn't help either — both methods **silently don't apply the change** (the value stays, no error), whereas a direct `node.x = N` **explicitly throws** `Error: in set_x: This property cannot be overridden in an instance` — the same block, just with different behaviour per setter (resize is a silent no-op, x/y throws). Other mutations on the same node (rename, opacity) apply normally — the block is specific to geometry (position/size), not to the node as a whole.
**Symptom:** a script `fill.resize(newWidth, fill.height)` runs without a single error; `fill.width` right after the call (and on a repeat `getNodeByIdAsync` in the same and the next script) shows the OLD value — looks like "the edit didn't save", although technically the script "succeeded". Diagnose: try `node.x = node.x` (an identity assignment) — if it throws `"This property cannot be overridden in an instance"`, the node is geometry-locked for exactly this reason, not because of buggy script logic.
**Pattern:** `const detached = instanceChild.detachInstance();` converts THIS nested node into an independent FRAME (not the whole parent component) — after that `resize` / `x =` work freely. If the nested node lies inside a SHARED master component (used via `Instance` in many places of the file), do the detach + resize **on the master itself** (not in every embedding place separately) — the structural change (child type INSTANCE→FRAME) cascades correctly to all live instances of the master across the file, by the same mechanism as any other structural master edit (see cascade vs clone in `instances-ids-and-traversal.md`) — verify the cascade by reading the new IDs (`I<embeddingInstanceId>;<newDetachedFrameId>`) in 1–2 downstream places; don't take it on faith.
```js
const row = await figma.getNodeByIdAsync(rowInstanceId);
const detached = row.detachInstance();               // converts THIS node into a FRAME
const fill = detached.findOne(n => n.name === 'Fill');
fill.resize(targetWidth, fill.height);                // now applies for real
```

**Continuation — an unhandled throw somewhere AFTER this rule in the same script rolls back the edits already applied successfully BEFORE it.** Real case: a script looping over 2 items created + positioned a scrollbar instance (`appendChild` + `resize` + `x`/`y` on the TOP-level instance — all passed without errors), then tried resize/x/y on a NESTED instance sublayer (the thumb) WITHOUT detach — a silent no-op on resize, then an explicit throw on `x =` (this very rule) on the first loop iteration, which cut the script before the second iteration. Expectedly the 2nd item is untouched — UNEXPECTEDLY, on the next read the node created BEFORE the throw on the 1st iteration (the top-level scrollbar instance, already appended and positioned without a single error) **was also missing** from the tree. It seems the whole `use_figma` call with an unhandled exception rolls back entirely (as a single undo transaction), rather than committing everything that ran before the offending line.
**Practical consequence:** you cannot rely on "this mutation definitely applied because the script reached it without error" — if the SCRIPT AS A WHOLE later fails on a later line, the earlier executed (non-throwing) mutations of the same call may be undone with it. Wrap the risky operation (a non-standard nested INSTANCE, an untested API) in `try/catch` — or make it the FIRST/only operation in the call — so a failure doesn't erase useful work done alongside.

### resize-on-component-set-scales-its-variants

**Principle:** `componentSet.resize(w, h)` is not "fit the set's frame" but **scaling the content**: the variants inside a COMPONENT_SET sit on `SCALE/SCALE` constraints, so resizing the frame itself proportionally recomputes the sizes and positions of ALL variants and their children — independently on X and Y, i.e. with distortion of proportions if the new aspect ratio differs from the old. The set's frame can be grown/shrunk only via `resizeWithoutConstraints(w, h)` — it changes the frame without touching the children.
**Symptom:** after reorganising a grid of variants (rearranging by columns and then "fitting the frame") all variants turn out not the size explicitly given to them a line earlier. The numbers look "almost right", so the error easily slips by: 16 variants, each explicitly `resize(20, 20)`, after `set.resize(128, 128)` on a set frame 181 wide and 260 tall all became `14x10` (181→128 gives ×0.707, 260→128 gives ×0.492 — exactly those factors are visible in 20×0.707≈14 and 20×0.492≈10). The screenshot shows "flat pills" instead of square boxes, but since the glyphs inside scaled by the same factor the picture looks just "small and skewed", not obviously broken.
**Pattern:** first place the variants on the needed grid (`v.x`/`v.y`), then give them their final sizes one by one, and only then — if needed — stretch the set's frame via `resizeWithoutConstraints`. Never call `resize` on a COMPONENT_SET. A reverse check is mandatory: re-read the sizes of all variants AFTER changing the frame, not before.
```js
// ❌ WRONG — scales all variants and their children
set.resize(152, 152);

// ✅ RIGHT — changes only the set's frame
set.resizeWithoutConstraints(152, 152);
// and then make sure the variants didn't move:
// return set.children.map(v => Math.round(v.width) + 'x' + Math.round(v.height));
```
A separate consequence: the set's frame **doesn't hug** its content by itself. If variants are moved beyond its bounds, they are visually clipped (simply absent from the screenshot) while structurally in place — don't diagnose this as "the variants weren't created". Also leave an 8–12 px inset: variants with a focus ring / hover shadow have visual bounds wider than their own bbox, and at a zero frame margin they get cut off.

### fixed-width-row-badge-overflows-append-as-flow-sibling-use-fill-plus-absolute-overlay

**Principle:** When a design component (e.g. a reusable DS row with a fixed native width, say 256 px) must go into a card container of FIXED width (e.g. 300 px) TOGETHER with an extra small element (badge/icon), appending the badge as a HORIZONTAL flow sibling next to the row (`rowCard.appendChild(rowInstance); rowCard.appendChild(badgeInstance);`) visually overflows the container if `padding + rowWidth + itemSpacing + badgeWidth > cardWidth` — HORIZONTAL auto-layout does NOT shrink/clip children with `primaryAxisSizingMode='FIXED'`; the excess content simply renders BEYOND the card's visible edge (cut off by the next layout neighbour, looks like a "partially vanished" badge). The working pattern (confirmed on a reference row with a badge and a kebab menu in the same file): stretch the row with `rowInstance.layoutSizingHorizontal = 'FILL'` (using the WHOLE card budget minus padding), and make the badge/icon `layoutPositioning='ABSOLUTE'` inside the same rowCard, positioned into the freed "empty" space to the right of the row content (`x = paddingLeft + rowInstance.width - overlay.width - marginRight`). The DS component's inner auto-layout, when stretched, keeps its content (avatar + text) left-anchored rather than stretching it — the block on the right stays empty and safely takes the overlay.
**Symptom:** `get_screenshot` shows the badge/icon cut off at the card's right edge (only a fragment visible, e.g. "• C" instead of the full "Primary"), or entirely shifted past the card into the next sibling's area — while `get_metadata` confirms both nodes exist and are formally appended to the right parent, masking the real cause (the node seems "lost", while the issue is fixed-width overflow).
**Pattern:** extra nuance — with test content of variable length (a long username) the overlay may VISUALLY overlap the row text even after FILL+ABSOLUTE if the overlay's width (e.g. an 82 px badge) exceeds the available "tail" of empty space for that text — large overlays (a badge) may need shorter test content in the row; small ones (a 40 px kebab icon) usually have enough room even with long text.

```js
const rowInstance = variant.createInstance();
rowCard.appendChild(rowInstance);
rowCard.layoutSizingHorizontal = 'FIXED';
rowCard.resize(300, rowCard.height);
rowInstance.layoutSizingHorizontal = 'FILL'; // stretches the 256 px row to 276 px (300 - 2*12 padding)

const badgeInstance = badgeMaster.createInstance();
rowCard.appendChild(badgeInstance);
badgeInstance.layoutPositioning = 'ABSOLUTE'; // leaves the flow — takes no part in the overflow
const contentRight = rowCard.paddingLeft + rowInstance.width;
badgeInstance.x = contentRight - badgeInstance.width - 8; // overlay in the row's empty tail
badgeInstance.y = rowCard.paddingTop + 8;
```

**Correction:** FILL+ABSOLUTE above is a workaround, not the only solution. The component that "overflowed" above turned out to be a FULL auto-layout component (not hard 256 px) — a direct `topLevelInstance.layoutSizingHorizontal='FIXED'; topLevelInstance.resize(narrowerWidth, height)` on the INSTANCE itself (not its parent) correctly cascaded all nested FILL children (Master→Container→username) down to at least 176 px without a single error. If the task is a genuine flow-based accessory (not an overlay but a real width neighbour) — first check whether the component instance resizes on its own (a scratch test instance, `layoutSizingHorizontal='FIXED'` + `resize`, read the nested children's `.width`) — if yes, ABSOLUTE isn't needed at all: build `[instance(FILL)] [accessory(FIXED)]` as ordinary HORIZONTAL siblings. The ABSOLUTE pattern above remains the right solution only when the instance REALLY doesn't resize (hard HUG without an inner FILL cascade).
```js
// Discovery — check before reaching for the ABSOLUTE hack
const scratch = variant.createInstance();
page.appendChild(scratch); scratch.x = 40000; scratch.y = 40000; // park off-canvas
scratch.layoutSizingHorizontal = 'FIXED';
scratch.resize(narrowerWidth, scratch.height);
const stillOk = scratch.width === narrowerWidth; // true → the component is resizable, ABSOLUTE not needed
scratch.remove();
```

### clone-fill-collapses-in-hug-parent


**Principle:** `sourceNode.clone()` + `appendChild` into a NEW auto-layout parent of the same orientation but with `primaryAxisSizingMode='AUTO'` (HUG) instead of `FIXED` does not reset the clone's inherited `layoutSizingHorizontal='FILL'` (unlike an orientation change, see `appendchild-cross-orientation-resets-fill-to-fixed` in `layout-sizing-axes.md`) — but the result is still wrong: FILL in a HUG parent has no available width to lean on, so Figma resolves it by the width of the other HUG-defining siblings (e.g. a text label), not by the cloned node's "natural"/original width.
**Symptom:** a cloned component with an original width of 338/362 px (it was `FILL` against a FIXED parent like a card scroll container), after cloning into a new VERTICAL cell next to a short text caption, collapses to the caption's width (e.g. 84–95 px) — visually a narrow, ruined card, although the structure and all child nodes are intact.
**Pattern:** right after `cell.appendChild(clone)` — explicitly `clone.layoutSizingHorizontal = 'FIXED'; clone.resize(originalWidth, clone.height)`; don't expect the clone to "remember" its former FILL-resolved width. Check numerically (`clone.width`), not by eye — on a screenshot a narrow card may not be obvious without a same-width reference next to it.
```js
const clone = sourceRowCard.clone();      // sourceRowCard.layoutSizingHorizontal === 'FILL' inherited from the scroll container
cell.appendChild(clone);                   // cell — VERTICAL, HUG on both axes
// ❌ without the fix: clone.width collapses to the neighbouring label's width inside cell
clone.layoutSizingHorizontal = 'FIXED';
clone.resize(338, clone.height);           // ✅ restore the original width explicitly
```

### clone-reparent-into-fresh-hug-frame-inherits-fill-sizing-shrinks-to-first-sibling-width

**Principle:** `sourceInstance.clone()`, if the source node had `layoutSizingHorizontal='FILL'` in ITS original auto-layout parent (e.g. a 400 px column), keeps `FILL` when cloned. If the clone is then added (`appendChild`) to a NEW auto-layout FRAME with `counterAxisSizingMode='AUTO'` (HUG) that already has another child at that point (e.g. a short caption TEXT ~180 px, added first) — FILL makes the clone stretch/shrink to the parent's CURRENT hug width at layout time (~180 px), not to its own "natural" width (400 px), and the parent does NOT recompute its hug width upward to the maximum among children as intuition would expect.
**Symptom:** `clone.width` right after `appendChild` + `layoutSizingHorizontal='FIXED'` returns an already-corrupted smaller value (in the observed case 180 instead of 400) — an attempt to read the clone's "current" width for a subsequent `resize` gives a wrong baseline, because the read happens AFTER the corruption, not before. The final render — a squashed/compressed component (a histogram with compressed bars) — doesn't immediately read as a bug unless you compare the visible width with a screenshot of a neighbouring similar block.
**Pattern:** capture `sourceWidth = source.width` (and `height` if needed too) from the ORIGINAL node BEFORE `.clone()` / `appendChild` into the new context — after the move always explicitly `clone.layoutSizingHorizontal = 'FIXED'; clone.resize(sourceWidth, clone.height);`, not trusting a `clone.width` read after the fact in the new parent.
```js
const sourceWidth = source.width; // BEFORE cloning — the only reliable baseline
const clone = source.clone();
wrapper.appendChild(clone); // wrapper already holds a ~180 px caption; HUG hasn't grown to 400 yet
clone.layoutSizingHorizontal = 'FIXED';
clone.resize(sourceWidth, clone.height); // force the right width explicitly; don't rely on auto
```

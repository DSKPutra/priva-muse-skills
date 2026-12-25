---
name: figma-plugin-api-rules/layout-hug-fill-collapse
description: Read when a FILL child collapses, a HUG parent shrinks below its content, or converting a FIXED subtree to HUG — full detail for layout-and-geometry.md §2.
---

# layout-hug-fill-collapse — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### counteraxis-hug-then-child-fill-collapses-single-child-frame


**Principle:** Toggling `counterAxisSizingMode` back to `'AUTO'` (HUG) AFTER pinning the width with `resize`, then appending a single child with `layoutSizingHorizontal='FILL'`, creates a circular dependency (FILL needs a fixed parent, HUG needs a size from the child), and Figma resolves it degenerately: `primaryAxisSizingMode` falls back to `FIXED` with height ~1, and the parent's width collapses to the unwrapped single-line text width, not the planned fixed width.
**Symptom:** after creating an auto-layout "bubble"/tooltip frame with one TEXT child (`resize(280,1)` → `counterAxisSizingMode='FIXED'` → back to `'AUTO'` → append text → `text.layoutSizingHorizontal='FILL'`) the final screenshot/readback shows `height:1` and a `width` far larger than planned (e.g. 559 instead of 280) — the text doesn't wrap by words and reads as a single line over a narrow "bubble".
**Pattern:** don't switch `counterAxisSizingMode` back to `'AUTO'` for the axis that needs a FIXED width with text filling it via `FILL`. Sequence: `resize(w, anyH)` (pins BOTH axes to FIXED) → `primaryAxisSizingMode='AUTO'` (HUG on height only) → leave `counterAxisSizingMode` as is (FIXED from the resize) → append text → `text.layoutSizingHorizontal='FILL'`. If the bug has already shown — the post-hoc fix is the same sequence on the existing node (resize restores both FIXED, then set only primaryAxisSizingMode='AUTO').
```js
// ❌ WRONG — counterAxis returned to AUTO right before the FILL child
bubble.counterAxisSizingMode = 'FIXED';
bubble.resize(280, 1);
bubble.counterAxisSizingMode = 'AUTO';   // breaks the fixed width
bubble.appendChild(text);
text.layoutSizingHorizontal = 'FILL';    // circular dependency → height:1, width inflated

// ✅ RIGHT — counterAxis stays FIXED (already set by resize()); change only primaryAxis
bubble.resize(280, 40);                  // resize resets BOTH axes to FIXED
bubble.primaryAxisSizingMode = 'AUTO';   // HUG on height only; width stays FIXED 280
bubble.appendChild(text);
text.layoutSizingHorizontal = 'FILL';    // now FILL fills a real FIXED parent
```

### counteraxissizingmode-silent-auto-collapses-hug-width-below-fixed-children

**Principle:** An auto-layout frame (`layoutMode='VERTICAL'`) whose `counterAxisSizingMode` is unexpectedly `'AUTO'` (not `'FIXED'` as designed) hugs its width not "sensibly to the widest visible child" but may give a value substantially SMALLER than the width of deeply nested FIXED-width nodes further down the tree (e.g. `header row` / `body list` pinned at 394 px while the frame collapses to 209 px) — nested FILL chains without a defined parent width resolve to their minimal intrinsic size, not to the widest descendant.
**Symptom:** a visually "squeezed" window/card — text truncates/wraps aggressively although no text node changed on its own; the cause isn't obvious to the eye until you compare `counterAxisSizingMode` with a neighbouring correct instance of the same pattern.
**Pattern:** find a correct sibling/analogue (the same component in another state/variant) and compare `counterAxisSizingMode` + `width` — if the working one is `FIXED` + explicit width and the broken one `AUTO`, restore `FIXED` + `resize(correctWidth, currentHeight)`. The cascade of inner FILL children recomputes automatically, without separate edits at each level.
```js
const broken = await figma.getNodeByIdAsync(id);
broken.counterAxisSizingMode = 'FIXED';
broken.resize(426, broken.height);         // the reference width
broken.primaryAxisSizingMode = 'AUTO';     // re-set HUG height AFTER resize (resize resets both axes to FIXED)
```

### fixed-fill-inner-wrapper-blocks-huged-cell-from-growing-on-text-wrap

**Principle:** A grid cell of the form `Cell(HUG) > InnerWrapper(?) > [Label, Value]` doesn't grow when `Value` wraps to 2 lines, even when the (outer) `Cell` correctly has `primaryAxisSizingMode:'AUTO'` / `layoutSizingVertical:'HUG'` — if the inner wrapper (the intermediate, seemingly unimportant layer) kept `primaryAxisSizingMode:'FIXED'` + `layoutSizingVertical:'FILL'` from the original design (inherited from "one line = fixed height"). `FILL` inside a `HUG` parent creates a circular dependency: `Cell` wants to hug the inner wrapper, and the inner wrapper wants to fill `Cell` — Figma resolves it in favour of the old/small number rather than recomputing from real content.
**Symptom:** the outer cell is visually reported as HUG (checked — `layoutMode`/`sizingMode` on IT are right), but when the text wraps to 2 lines the neighbouring element below (the next grid row, a "more" button, etc.) runs over the second line — the clipping is visible only on a screenshot; a structural check of ONLY the outer cell (without walking 1 level deeper) shows nothing.
**Pattern:** when converting an existing FIXED grid to auto-layout — check `primaryAxisSizingMode` / `layoutSizingVertical` NOT only on the cell itself but on EVERY intermediate auto-layout layer between the cell and the text leaf; convert any `FILL` found in the chain leading to a HUG ancestor into `HUG`. A naive attempt to "force a recalc" via `primaryAxisSizingMode='FIXED'; resize(w,10); primaryAxisSizingMode='AUTO'` on the OUTER cell without fixing the inner FILL layer not only doesn't help — it collapses all cells to the same minimal height (observed: 60.8 px → 16 px on all 6 cells at once).
```js
// walk the whole chain from the cell to the text leaf, not just the cell itself
function auditChain(cell) {
  const chain = [];
  let n = cell;
  while (n && n.type !== 'TEXT') {
    chain.push({ id: n.id, name: n.name, primaryAxisSizingMode: n.primaryAxisSizingMode, layoutSizingVertical: n.layoutSizingVertical });
    n = n.children ? n.children[0] : null;
  }
  return chain;
}
// any { primaryAxisSizingMode: 'FIXED', layoutSizingVertical: 'FILL' } on an intermediate layer — fix:
inner.primaryAxisSizingMode = 'AUTO';
inner.layoutSizingVertical = 'HUG';
```

### fill-child-inside-hugging-parent-collapses-subtree-to-widest-hugging-sibling

**Principle:** `child.layoutSizingHorizontal = 'FILL'` doesn't "stretch to the width you see" — it stretches to the parent's width, and if the parent itself is **HUG** on that axis, the parent's width is defined by the widest NON-fill sibling. One unpinned neighbour (a legend, a caption, a badge) becomes the source of truth for the whole subtree, and the structure collapses to its width.
**Symptom:** a frame that was just 668 px arrives at 262 px after an innocuous `FILL` — exactly the width of the neighbouring legend; all nested rows/cells follow. The report shows that both the "wide" container and the small neighbour have ONE width — that's the tell.
**Pattern:** before giving children `FILL`, pin the parent on that axis (`parent.layoutSizingHorizontal = 'FIXED'` + `resize(W, h)`, or the parent itself `FILL` from ITS parent). The rule propagates up the chain — check up to the nearest ancestor with a fixed width, not only the direct parent.
```js
// pin the column, THEN hand out FILL to the children
right.counterAxisSizingMode = 'FIXED';
right.resize(668, right.height);
for (const c of right.children) c.layoutSizingHorizontal = 'FILL';
```

### parent-hug-silently-demotes-a-FILL-child-to-FIXED

**Principle:** `parent.primaryAxisSizingMode = 'AUTO'` (hug) on an auto-layout frame whose child is on `layoutSizingVertical = 'FILL'` is a contradiction: the child wants to take the parent's height, the parent wants to take the child's. Figma resolves it silently by switching the CHILD to `FIXED` at the height it had at the moment of assignment, and the parent "hugs" to that same number. No error; the script runs; the returned values look plausible.
**Symptom:** after `AUTO` the frame keeps its previous height (or takes an inexplicable one) although the content inside is definitely taller. Walking the container's children explains nothing — they are all `FIXED` and the right size; the discrepancy is visible only by reading `layoutSizingVertical` of the CONTAINER ITSELF, not its children. Tell-tale number: the new height equals `old_parent_height − sum_of_neighbouring_bands`, i.e. exactly what `FILL` was last computed as.
**Pattern:** convert bottom-up — first remove `FILL` from the child (`child.layoutSizingVertical = 'HUG'` if it's auto-layout itself, otherwise `resize` to real content), and only then set hug on the parent. And read `layoutSizing*` on every node in the chain, not only the leaves.
```js
// ❌ the parent collapses to the child's current FILL number
root.primaryAxisSizingMode = 'AUTO';

// ✅ child first, then parent
payBlock.layoutSizingVertical = 'HUG';
root.primaryAxisSizingMode = 'AUTO';
```

### self-fill-child-blocks-own-primaryaxissizingmode-auto

**Principle:** A node with `layoutMode` (itself an auto-layout container) can SIMULTANEOUSLY be a FILL child of ITS parent (`node.layoutSizingVertical = 'FILL'`, inherited from the parent auto-layout) — in this state assigning `node.primaryAxisSizingMode = 'AUTO'` (asking the node to hug its children) silently rolls back to `'FIXED'` in THE SAME script, without error. This is a mirror but separate trap from `parent-hug-silently-demotes-a-FILL-child-to-FIXED` above: there the problem is in the node's CHILDREN, here in the NODE ITSELF as someone else's child. FILL as "take the size the parent gives" is incompatible with AUTO as "compute the size from my children" — Figma gives FILL priority.
**Symptom:** `node.primaryAxisSizingMode = 'AUTO'; return node.primaryAxisSizingMode;` in ONE AND THE SAME script returns `'FIXED'` — not "not applied yet" but literally rejected; a repeat assignment in the NEXT call gives the same result. Diagnosis via `node.layoutSizingVertical` (not the node's own `primaryAxisSizingMode` and not its children's properties) immediately shows `'FILL'`.
**Pattern:** the same collapse trick as for new auto-layout frames (`createautolayout-default-size-hug-collapse` in `../SKILL.md`), but here it cures a different cause: `primaryAxisSizingMode = 'FIXED'` → `resize(width, 1)` (while still FIXED) → `primaryAxisSizingMode = 'AUTO'` — after the explicit collapse-resize the AUTO assignment holds, and `layoutSizingVertical` can be switched to `'HUG'` right after. Before touching the sizing of a node that is itself an auto-layout container, read its `layoutSizingVertical` (as a child) first, not only `primaryAxisSizingMode` (as a parent).
**Important:** a FILL height on a node filling a fixed viewport (e.g. a mobile bottom sheet calibrated to the device height) is often NOT a bug but a deliberate "remaining space falls to the bottom, toward the CTA" pattern. If so — don't convert to AUTO at all; just insert the new content as usual (the auto-layout parent recomputes the children's positions within the fixed height; the free space at the bottom just shrinks). Converting to AUTO is appropriate only when the task really is "let the height hug the content", not "add content inside an already calibrated height".
```js
// ❌ silently not applied — content is itself a FILL child of sheet-filter
content.primaryAxisSizingMode = 'AUTO';
// content.primaryAxisSizingMode is still 'FIXED'

// ✅ collapse trick: FIXED → resize(w,1) → AUTO
content.primaryAxisSizingMode = 'FIXED';
content.resize(content.width, 1);
content.primaryAxisSizingMode = 'AUTO'; // now it holds
content.layoutSizingVertical = 'HUG';   // also goes through right after
```

### cloned-fill-child-into-hug-parent-collapses-height

**Principle:** A node cloned from a context where it had `layoutSizingVertical: 'FILL'` (e.g. a child of a HORIZONTAL auto-layout with its height inherited from a neighbour), on `appendChild` into a NEW auto-layout parent with `primaryAxisSizingMode: 'AUTO'` (hug) doesn't inherit the meaning "take the height as before" — `FILL` in a hug parent has no reference height to fill (the parent computes its height FROM the children), and Figma collapses such a child to a minimal value (1 px in practice), NOT to its former "real" height. The difference from `parent-hug-silently-demotes-a-FILL-child-to-FIXED` above: there the parent EXISTED with that FILL child and is switched to hug after the fact — the child freezes at a reasonable current height; here the child is INSERTED as a clone into an already-hug parent that never had a reference height for that particular FILL value — a collapse, not a freeze.
**Symptom:** after cloning and `appendChild` into a VERTICAL hug container the node (usually a row with icon + text) almost disappears visually — on the screenshot the text/icon inside is clipped/invisible. A structural read shows `node.height` around 1 (not 0, not an error) and `node.layoutSizingVertical === 'FILL'` — inherited from the source cloning context, not reset by `clone`. The overall container (hug itself) meanwhile reports a correct cumulative height by the y coordinates of neighbouring children (spacing computed right), but the real row inside is a flat strip.
**Pattern:** after `appendChild` of a clone into a new auto-layout parent — explicitly check `clone.layoutSizingVertical` and, if it's `FILL`, switch it to `HUG` (if the clone is itself an auto-layout container) at once, before reading/screenshotting. Don't rely on the clone "bringing" the right height from the source context — the sizing mode is cloned literally, not recomputed for the new environment.
```js
const rowClone = fileRowTemplate.clone();
card.appendChild(rowClone); // card = VERTICAL, primaryAxisSizingMode='AUTO'
// rowClone.height is already 1 here — the inherited FILL can't lean on a hug parent
rowClone.layoutSizingVertical = 'HUG'; // fix — right after append
```

### clone-into-differently-oriented-autolayout-parent-can-coerce-fill-to-collapse


**Principle:** `node.clone()` inserted into a parent with a DIFFERENT `layoutMode` from the source parent (e.g. the node lived in a `HORIZONTAL` container, the clone is inserted into a `VERTICAL` one) may inherit/acquire `layoutSizingVertical:'FILL'` on the axis where the original had `'HUG'` — and if the new parent is itself `primaryAxisSizingMode:'AUTO'` (hugs its content), the `FILL` child has nothing to fill (a circular dependency: the parent waits for the child's size, the child waits for the parent's), and Figma collapses it almost to zero (1 px in the case), without error.
**Symptom:** the clone is correctly visible in `screenshot` of neighbouring nodes (the structure is in place) but itself occupies a few pixels of height/width; a direct read of the clone shows `layoutSizingVertical:'FILL'`, although the source node had `'HUG'` before cloning — i.e. the property CHANGED during cloning into a different layout context; it didn't stay as it was.
**Pattern:** after ANY `clone` + insertion into a parent with a DIFFERENT `layoutMode` from the source container — explicitly re-read and, if needed, re-set `layoutSizingHorizontal`/`layoutSizingVertical` on the clone (don't rely on "a clone = an exact copy of properties"); for a node that should simply hug its own content regardless of the parent — set `'HUG'` (and sync `counterAxisSizingMode:'AUTO'` on the clone itself) as an explicit separate step right after insertion.
```js
const clone = adRowSrc.clone();          // the source lived in a HORIZONTAL Grid, layoutSizingVertical was 'HUG'
verticalParent.insertChild(2, clone);    // the new parent is VERTICAL, AUTO-hug
clone.layoutSizingHorizontal = 'FILL';   // width set explicitly...
// ...but vertical became 'FILL' by itself on insertion — the parent has nothing to fill → clone.height collapses to 1 px

// ✅ fix — re-read and re-set the vertical axis explicitly
clone.counterAxisSizingMode = 'AUTO';
clone.layoutSizingVertical = 'HUG';      // restores the real height (352 px)
```

### fill-width-text-created-invisible-freezes-at-zero-instances-inherit-master-fix


**Principle:** A TEXT node created inside a `VERTICAL` auto-layout parent with `layoutSizingHorizontal = 'FILL'` but left `visible = false` from creation (the typical pattern for an optional sub-text driven by a boolean component property — `Has Sub` / `Has Caption` etc.) may never get a real FILL width — `.width` stays `0` even after the node is later switched to `visible = true` on a specific instance via `componentPropertyReferences`. Assigning `layoutSizingHorizontal = 'FILL'` to an invisible node apparently doesn't trigger the same layout recompute as for a visible one — related to the already-described `createautolayout-default-size-hug-collapse` (there HUG doesn't recompute height after `appendChild`), but here the trap is not in HUG but in FILL, and not in height but in width.

**Symptom:** on the finished render the optional sub-text shows only the first and last character on separate lines (e.g. `«clarifying details»` renders as `«` on one line and `»` on the next) — the rest of the characters are clipped/lost by line-wrapping inside zero width. A structural read of the node confirms: `width: 0`, `textAutoResize: 'NONE'`, `layoutSizingHorizontal: 'FILL'` — i.e. the prop is set right but the geometry doesn't resolve. `HUG` sizing of the same kind (e.g. a neighbouring chip with `layoutSizingHorizontal: 'HUG'`), created the same way and also invisible at creation, does NOT suffer this bug — HUG recomputes from the content bottom-up regardless of visibility, unlike FILL, which depends on the parent's live context at assignment time.

**Pattern:** for a TEXT node with optional visibility that needs the parent's full width, don't rely on `layoutSizingHorizontal = 'FILL'` set while the node is still `visible: false`. Instead — temporarily make the node visible, set an explicit `FIXED` width equal to the known container width and `textAutoResize = 'HEIGHT'` (matching the general `figma-use` skill recommendation for wrapping text — don't rely on FILL alone), then return `visible = false` as the component default. A fix on the MASTER component automatically reaches already-existing instances where this property was not overridden at instance level (in that case `setProperties` touched only `characters`/`visible` via `componentPropertyReferences`, not the geometry — the geometry remained a clean, un-overridden mirror of the master).

```js
// ❌ WRONG — FILL set while the node is invisible; the width sticks at 0
const sub = figma.createText();
sub.layoutSizingHorizontal = 'FILL'; // resolves to 0 because sub.visible is still false
body.appendChild(sub);
sub.visible = false; // component default — the sub-text is hidden while Has Sub=false

// ✅ RIGHT — make visible, set an explicit FIXED container width, textAutoResize=HEIGHT, return to invisible
sub.visible = true;
sub.textAutoResize = 'HEIGHT';
sub.resize(body.width, sub.height); // an explicit FIXED width instead of FILL
sub.layoutSizingHorizontal = 'FIXED';
sub.characters = '';
sub.visible = false; // the default is restored, but the geometry is already right

// Check: already-created instances with Has Sub=true pick up the fix automatically —
// no need to walk every instance separately if the geometry wasn't overridden there.
```

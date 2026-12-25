---
name: figma-plugin-api-rules/layout-sizing-axes
description: Read when setting layoutSizing, primary/counterAxisSizingMode, FILL/HUG/FIXED, min/max size, or resizing a fresh auto-layout frame — full symptom and code for each rule in layout-and-geometry.md §1.
---

# layout-sizing-axes — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### minwidth-zero-rejected-use-null

**Principle:** Assigning `minWidth = 0` is rejected by the API — use `null` to clear the constraint.

### layoutsizing-fill-silent-noop-primary-axis

**Principle:** `layoutSizingHorizontal = 'FILL'` is silently not applied on a frame with its own `layoutMode` whose primary axis matches the FILL direction — `primaryAxisSizingMode: 'FIXED'` blocks it; for containers with `layoutMode: NONE` use constraints instead of sizing (`horizontal: 'STRETCH'` — stretch to the parent, `'SCALE'` — keep the proportion).
**Symptom:** no error, but the property stays FIXED — even when called from a separate script or with `resize` beforehand.
```js
// ❌ WRONG — not applied
ticksFrame.layoutSizingHorizontal = 'FILL';

// ✅ RIGHT — constraints work regardless of layoutMode
trackFrame.constraints = { horizontal: 'STRETCH', vertical: 'CENTER' }; // stretch to the parent's width
activeFill.constraints = { horizontal: 'SCALE', vertical: 'CENTER' };   // keep the proportion (%)
thumbEllipse.constraints = { horizontal: 'SCALE', vertical: 'CENTER' };  // position scales
```

### fill-spacer-fifty-fifty-split

**Principle:** Two FILL siblings in a HORIZONTAL layout split the space exactly 50/50 — an empty FILL spacer takes half the width from the content FILL block; for variants where the spacer is empty, switch it to FIXED with a 1 px width (not 0).
**Symptom:** text in the content block clips even in a wide parent; content width ≈ spacer width — confirmation of the 50/50 split.
**Pattern:** don't apply the FIXED fix to variants where the spacer carries optional content — there it must stay FILL.
```js
// Diagnosis: Info.width ≈ Spacer.width → confirms the 50/50 split
const spacer = variant.findOne(n => n.name === 'Spacer' && n.layoutMode === 'NONE');
spacer.layoutSizingHorizontal = 'FIXED';
spacer.resize(1, spacer.height);  // 1 px minimum, not 0
```

### layoutmode-change-resets-sizing

**Principle:** Changing `node.layoutMode` silently resets `layoutSizingHorizontal/Vertical` to a HUG-derived mode — a FIXED node collapses to the width of its widest FIXED child; right after changing layoutMode, restore `resize` and set layoutSizing explicitly.
**Symptom:** a component suddenly becomes e.g. 48 px instead of 390 px after switching HORIZONTAL→VERTICAL.
```js
node.layoutMode = 'VERTICAL';
// Do nothing else without restoring size and sizing:
node.resize(390, node.height);           // restore the width
node.layoutSizingHorizontal = 'FIXED';  // pin FIXED (otherwise HUG)
node.layoutSizingVertical   = 'HUG';   // HUG on height — usually what you want
```

### appendchild-cross-orientation-resets-fill-to-fixed

**Principle:** `parent.appendChild(existingNode)`, when the new parent is an auto-layout with a DIFFERENT orientation from the previous one (e.g. the node lived in a `VERTICAL` stack with `layoutSizingHorizontal='FILL'` and moves into a `HORIZONTAL` row), silently resets the child's `layoutSizingHorizontal` to `'FIXED'` at the currently rendered width — even if the prop was `'FILL'` before the move. No error; the value just stops being `'FILL'`.
**Symptom:** after a restructure (e.g. turning a single-column list into a grid of pairs) the second/subsequent node in each pair gets the old FIXED width and sticks far out of its new narrow parent (e.g. a child with the former 880 px width in a 568 px column) — on the screenshot the content looks "gone" (it actually just left the visible area).
**Pattern:** after EVERY `appendChild` that changes the parent's orientation, set `node.layoutSizingHorizontal = 'FILL'` (or `'HUG'` / the needed value) again explicitly — don't rely on the prop "carrying over" from the pre-move state. If you do this in one loop over N nodes — verify the result with a SCREENSHOT, not only the `return` value: raw JS reads of `node.width` right after the mutation can give unstable intermediate numbers in batch processing (see `use-figma-stale-reads-after-mutation` in `../SKILL.md`).
```js
// ❌ before the move fieldRow.layoutSizingHorizontal === 'FILL'; expectation — it stays FILL
verticalStack.children.forEach(fieldRow => horizontalRow.appendChild(fieldRow)); // silently became 'FIXED'

// ✅ set explicitly after every move that changes orientation
horizontalRow.appendChild(fieldRow);
fieldRow.layoutSizingHorizontal = 'FILL'; // mandatory, even if it was FILL before appendChild
```

### primaryaxis-vs-counteraxis-sizing-mode-depends-on-parent-layoutmode-direction

**Principle:** `primaryAxisSizingMode` controls the size along the container's MAIN axis (for `layoutMode='HORIZONTAL'` — width, for `'VERTICAL'` — height); `counterAxisSizingMode` — along the CROSS axis (for `HORIZONTAL` — height, for `VERTICAL` — width). The rule applies at EVERY hierarchy level INDEPENDENTLY — if a child ROW frame is `HORIZONTAL` and the parent TABLE frame is `VERTICAL`, then "width" for one is controlled by `primaryAxisSizingMode` and for the other by `counterAxisSizingMode`, ALTHOUGH visually it's the same horizontal width down the whole column of frames. Setting `primaryAxisSizingMode='AUTO'` on the child ROWs (correct for HORIZONTAL — wants auto width) does NOT hug the parent VERTICAL TABLE to their width — the TABLE's width is governed by its OWN `counterAxisSizingMode`, which stays as it was (usually `FIXED` at a stale value), and the parent's `.width` keeps showing the old number even when all visible children have already recomputed to the new width.
**Symptom:** after fixing the width of the ROW children (`row.width` became correct, e.g. 5000), the parent container (`table.width`) STILL shows the old value (e.g. 5264) — visible as an "overhang" / empty space after the last real column before the outer container's edge, with perfectly correct inner data. Easy to mistake for "the fix didn't apply" and start re-checking already-fixed data instead of the parent.
**Pattern:** on finding "container wider than content" — check the PARENT's `counterAxisSizingMode` (if the parent is `VERTICAL`) or `primaryAxisSizingMode` (if `HORIZONTAL`) — i.e. the axis CROSS to the direction of the children's stack inside the parent, not the same property that was fixed on the children. Walk the WHOLE chain of parents from the row to the outermost auto-layout container, checking at each level the axis that is right for ITS orientation — a fix at one level doesn't propagate upward automatically if the parent has a different `layoutMode`.
```js
// ❌ fixing only the rows — the parent stays FIXED at the old width
for (const row of table.children) row.primaryAxisSizingMode = 'AUTO'; // row.layoutMode='HORIZONTAL' — right for the row
// table.layoutMode==='VERTICAL', table.width still 5264 (counterAxisSizingMode untouched)

// ✅ additionally pin the parent along ITS axis
table.counterAxisSizingMode = 'AUTO'; // VERTICAL parent — width = counter axis
// table.width is now correctly = max(children width) = 5000
```

**Prefer the screen-axis vocabulary where possible:** `layoutSizingHorizontal`/`layoutSizingVertical` (`FIXED`/`HUG`/`FILL`) are unambiguous and direction-independent — e.g. fixed width + hugging height is `cell.layoutSizingHorizontal='FIXED'; cell.resize(w, cell.height); cell.layoutSizingVertical='HUG'` on either orientation. Reach for `primaryAxisSizingMode` only when the frame's direction is definitely known and pinned. In particular, a force-recompute collapse recipe written for a HORIZONTAL frame (height = counter axis) copied onto a VERTICAL frame touches the WIDTH instead and can collapse it in a FILL-vs-HUG circular conflict (text wrapping one letter per line). On an already correctly configured existing frame, first try touching no sizing modes at all: removing/adding children usually recomputes the primary axis by itself.

### variant-swap-on-fill-child-inside-fixed-parent-has-no-visible-effect

**Principle:** When a node with `layoutSizingHorizontal='FILL'` is a nested INSTANCE whose variant axis (e.g. `Size: Mobile|Desktop`) in theory changes its "preferred"/intrinsic width — and its direct parent has `primaryAxisSizingMode='FIXED'` (not `AUTO`/HUG), `setProperties` on the child instance applies correctly (the value verifiably changes in `componentProperties`), but the RENDER doesn't change at all: `.width` before and after is identical. Cause — FILL ignores the variant's intrinsic size entirely and always takes exactly the space the FIXED parent gives minus siblings/gap/padding; the instance's "wish" to become wider after the variant change never reaches the outside until the FIXED container itself physically grows.
**Symptom:** `setProperties({'Size': 'Desktop'})` throws no error, `componentProperties['Size'].value === 'Desktop'` is confirmed by reading, but the instance's `.width` (and the whole visual state) is identical to before the call — looks like "the mutation didn't work", although structurally it fully did.
**Pattern:** diagnosis — read the target instance's `layoutSizingHorizontal` AND its direct parent's `primaryAxisSizingMode` / `counterAxisSizingMode` BEFORE changing the variant for the sake of width growth. If the parent is `FIXED` and the child `FILL` — growth must go through an explicit `parent.resize(newWidth, parent.height)` (the parent stays FIXED, just at a new value), not through attempts to make the variant itself "grow"; the FILL child picks up the new width automatically without a separate mutation.
```js
// ❌ no visible effect — trigger.layoutSizingHorizontal === 'FILL', rowCard.primaryAxisSizingMode === 'FIXED'
trigger.setProperties({ Size: 'Desktop' }); // componentProperties change, .width doesn't

// ✅ resize the FIXED parent directly — the FILL child stretches automatically
rowCard.resize(362, rowCard.height); // was 338; trigger.width jumped from 184 to 208 without a separate mutation
```

### fill-sizing-set-before-layoutmode-switch-resolves-against-stale-axis


**Principle:** Extends the general "stale read after mutation" rule with a particular case at the junction of two operations. If `layoutSizingHorizontal = 'FILL'` is set on a child while the parent is still in the OLD `layoutMode` (e.g. `VERTICAL`), and the parent is then switched to `HORIZONTAL` — the child's FILL-width resolution stays frozen in the old axis context and is NOT recomputed automatically on the `layoutMode` change. A subsequent `.width` read returns the stale (VERTICAL-context) value, not the new (HORIZONTAL-context) one — no error, no warning.
**Symptom:** a silent failure without exception — the screenshot shows content sticking out of the clip (`clipsContent: true`) or running into a neighbouring element (in the specific case a 24 px icon almost entirely hidden by the clip; 4 px visible). A structural `.width` read meanwhile gives a plausible-looking number — just not the one the new layout context should produce.
**Pattern:** switch the parent's `layoutMode` BEFORE setting `layoutSizingHorizontal`/`Vertical: 'FILL'` on the children. If FILL was already set earlier by mistake — force a recompute with the `FIXED` → `resize` → `FILL` cycle (but see the neighbouring rule `resize-on-fresh-autolayout-frame-before-hug-settles-corrupts-text-sizing` — this cycle is unsafe on a just-created, not-yet-settled frame).
```js
// ❌ WRONG — FILL set while the parent is still VERTICAL
child.layoutSizingHorizontal = 'FILL';
parent.layoutMode = 'HORIZONTAL';   // child.width stays frozen in the VERTICAL context

// ✅ RIGHT — switch layoutMode first, then set FILL
parent.layoutMode = 'HORIZONTAL';
child.layoutSizingHorizontal = 'FILL';   // resolves in the correct HORIZONTAL context

// If FILL was set too early and the parent is already switched —
// force a recompute (only on a SETTLED, not freshly created frame):
child.layoutSizingHorizontal = 'FIXED';
child.resize(10, child.height);
child.layoutSizingHorizontal = 'FILL';
```

### resize-on-fresh-autolayout-frame-before-hug-settles-corrupts-text-sizing


**Principle:** Calling `frame.resize(w, h)` on a just-created auto-layout frame (`createAutoLayout` in the same script, children just added), BEFORE its own HUG height has naturally settled from real content even once, can corrupt the sizing mode of TEXT children: `textAutoResize` switches from `'HEIGHT'` to `'NONE'`, `layoutSizingVertical` from `'HUG'` to `'FIXED'`, and the height freezes at a value that looks like an echo of the WIDTH argument of that same `resize` call rather than anything related to real content.
**Symptom:** a card/row after assembly visually "inflates" to an unexpected height (in the specific case 54 px → 218 px), while the child TEXT nodes read as `textAutoResize: 'NONE'` / `layoutSizingVertical: 'FIXED'` — a mode the script never set explicitly. The very same resize technique (`FIXED → resize → FILL/HUG`) applied to an ALREADY settled, previously assembled frame (e.g. in a separate follow-up `use_figma` call, after the first assembly had time to settle) goes through cleanly — the trap fires specifically on a freshly created node within ONE script.
**Pattern:** don't force a resize recompute (see the neighbouring rule `fill-sizing-set-before-layoutmode-switch-resolves-against-stale-axis`) on a frame created and populated with children in the same script — either split into two separate `use_figma` calls (assemble → let it settle → fix if needed in a separate call), or don't touch `resize` for the new frame at all and set `layoutSizingHorizontal`/`Vertical` once, in the already-correct layout context, without an intermediate forced-recompute cycle.
```js
// ❌ WRONG — resize() on a freshly created, not-yet-settled frame in the same script
const stack = parent.appendChild(figma.createAutoLayout());
stack.appendChild(textLine1);
stack.appendChild(textLine2);
stack.resize(100, stack.height);   // corrupts the sizing of textLine1/textLine2 in this same call

// ✅ RIGHT — either don't resize the fresh frame at all, or move the fix to a separate use_figma call
const stack = parent.appendChild(figma.createAutoLayout());
stack.appendChild(textLine1);
stack.appendChild(textLine2);
// … the use_figma call ends here; the frame is given time to settle …
// in the NEXT call, if a recompute is still needed — the resize technique is safe now
```

### hug-sizing-readback-on-text-child-may-report-fixed-despite-correct-geometry


**Principle:** After setting `layoutSizingVertical = 'HUG'` following an already-set `layoutSizingHorizontal = 'HUG'` in the same call on a TEXT node inside a `HORIZONTAL` auto-layout parent, a repeat read of the node in the same script may show `layoutSizingHorizontal: 'FIXED'` — although the actual geometry (real width, position) is correct and matches the expected HUG result. This is a readback artefact, not a discrepancy in the geometry itself.
**Symptom:** a property read right after the mutation shows `layoutSizingHorizontal: 'FIXED'` where the script has just explicitly set `'HUG'`, and it looks like a write bug — but measuring the node's real `x`/`width` (not the property flag itself) shows an exact match with the content width, precisely what a real HUG would give. For a static screenshot deliverable (not a live component that must reflow on future text edits) this has no visible/functional effect.
**Pattern:** don't trust a single post-mutation read of a `layoutSizing*` property as the source of truth about whether the mutation worked — check against the node's actual `width`/`x` geometry (what is really visible on screen), not only the echo of the property flag. If the node is part of a live component that must grow for future longer text rather than a static export, this readback anomaly is still worth re-checking in a separate fresh `use_figma` call (not the same call as the mutation) — it's possible the real `layoutSizingHorizontal` in the file did settle as `FIXED` at the current content width and won't grow automatically.
```js
node.layoutSizingHorizontal = 'HUG';
node.layoutSizingVertical = 'HUG';
// the next read in this same script may show layoutSizingHorizontal: 'FIXED' —
// check the fact, not the flag: node.width must equal the content width, node.x must sit at the row's right edge
```

### single-fill-child-in-horizontal-row-greedily-takes-full-width

**Principle:** A single `layoutSizingHorizontal: 'FILL'` child in a HORIZONTAL auto-layout takes 100% of the parent's available width (minus padding), not "its share", if the siblings that usually share the space are absent at that moment — relevant for "unpaired"/single slots in constructions that usually have 2+ FILL children, but the specific instance holds only one.
**Symptom:** a node that should take half the row (e.g. one column of two, the second deliberately empty) stretches across the whole row after switching to `FILL`, eating the space of the empty neighbouring slot.
**Pattern:** for a deliberately "incomplete" row (the neighbouring slot stays empty, not stretched) — keep that single child `FIXED` at an explicit width (e.g. half the usual row), not `FILL`, even if by the file's general rule similar elements in OTHER (full) rows should be `FILL`.

### binding-itemspacing-on-space-between-frame-kills-the-auto-affordance

**Principle:** On an auto-layout frame with `primaryAxisAlignItems === 'SPACE_BETWEEN'` the gap field in the UI shows `Auto`, while `itemSpacing` stores some number the render ignores. If a variable is bound to `itemSpacing`, `SPACE_BETWEEN` **doesn't break** and the layout doesn't move — but the panel shows a variable chip instead of `Auto`, and the first touch of the field switches the frame to a fixed gap. So a mass "bind all spacings to tokens" pass silently plants a mine under every space-between frame in the file.
**Symptom:** the user reports that "Auto is lost", although before/after screenshots are identical and `primaryAxisAlignItems` is still `SPACE_BETWEEN`. Checking the children's coordinates confirms the layout is intact (the right child sits at the right edge) — the discrepancy is only in what the panel shows. Easy to take for a false alarm and not fix.
**Pattern:** in any walk that binds `itemSpacing`, exclude `primaryAxisAlignItems === 'SPACE_BETWEEN'` (and `SPACE_BETWEEN` on the counter axis too if the frame wraps). Unbind what's already bound via `setBoundVariable('itemSpacing', null)` — the numeric value stays, but it's ignored anyway. Binding padding on such frames is fine; the restriction is only on the gap.
```js
const spaceBetween = n => n.primaryAxisAlignItems === 'SPACE_BETWEEN';
// bind the gap only where it really takes part in the layout
if (f === 'itemSpacing' && spaceBetween(n)) continue;
```

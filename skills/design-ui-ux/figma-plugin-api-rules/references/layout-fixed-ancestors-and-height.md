---
name: figma-plugin-api-rules/layout-fixed-ancestors-and-height
description: Read when added content is clipped, a root does not grow, or heights go stale after content edits — full detail for layout-and-geometry.md §5.
---

# layout-fixed-ancestors-and-height — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### enabling-layoutmode-on-populated-frame-hug-shrinks-despite-later-fixed-mode

**Principle:** Enabling auto-layout (`frame.layoutMode = 'HORIZONTAL'|'VERTICAL'`) on an already EXISTING plain FRAME that already has at least one child (added BEFORE enabling layoutMode) immediately recomputes the frame's size to its content (HUG-like behaviour) — this happens AT ONCE at the moment `layoutMode` is assigned, BEFORE the script manages to set `primaryAxisSizingMode = 'FIXED'` on the next line. The subsequent `'FIXED'` merely FREEZES the already-shrunk size — it doesn't restore the frame's original (pre-layoutMode) size.
**Symptom:** a frame pre-created via `figma.createFrame` + `resize(40, 40)`, then a 24×24 child is added, then `layoutMode = 'HORIZONTAL'` → `primaryAxisSizingMode = 'FIXED'` → `counterAxisSizingMode = 'FIXED'` — the frame's final width is **24** (by the child), not 40 (as set by `resize`), while the height (the other axis, `counterAxisSizingMode`) may stay a correct 40 — the asymmetric per-axis result masks the nature of the bug (looks like "half the settings didn't work", while both axes did the same thing — the frame and child just happened to match vertically, so the collapse is invisible there).
**Pattern:** after fully configuring an auto-layout frame (layoutMode + both sizingModes + alignItems) — if a SPECIFIC fixed size different from the current content is needed, an EXPLICIT repeat `frame.resize(w, h)` AT THE END, after all layout settings, is mandatory; don't expect a `resize` called BEFORE enabling `layoutMode` to survive the subsequent enabling of auto-layout.
```js
const badge = figma.createFrame();
badge.resize(40, 40);       // ⚠️ this resize will NOT survive enabling layoutMode below
parent.appendChild(badge);
badge.appendChild(icon24x24);
badge.layoutMode = 'HORIZONTAL';           // instantly hug-shrinks badge to ~24×40 (by the child)
badge.primaryAxisSizingMode = 'FIXED';     // only freezes the ALREADY shrunk width — not 40
badge.counterAxisSizingMode = 'FIXED';
badge.resize(40, 40);       // ✅ mandatory repeat resize AFTER the layout setup — the only way back to 40
```

### fixed-height-autolayout-with-clip-hides-extra-children-silently

**Principle:** An auto-layout frame with `primaryAxisSizingMode='FIXED'` and `clipsContent=true` **doesn't grow** when children are added: the extra children exist in the tree and take part in the layout, but are clipped and not drawn. A tree walk and `children.length` don't show it — the discrepancy is visible only on the render.
**Symptom:** the script added N items, the `return` honestly reported `itemCount: 13` and the full list of labels, and the screenshot shows 11. It feels like "half the operations didn't apply", although all did.
**Pattern:** after any addition of children to an auto-layout container — either immediately `primaryAxisSizingMode = 'AUTO'` / `layoutSizingVertical = 'HUG'`, or an explicit check: the sum of child heights plus gaps plus padding against `node.height`. A screenshot is mandatory: a structural check by definition doesn't catch this class.
```js
const need = wrap.children.length * ITEM_H + (wrap.children.length - 1) * wrap.itemSpacing
           + wrap.paddingTop + wrap.paddingBottom;
if (wrap.height + 0.5 < need) { wrap.primaryAxisSizingMode = 'AUTO'; wrap.layoutSizingVertical = 'HUG'; }
```

### fixed-height-root-with-vertical-autolayout-silently-clips-appended-children


**Principle:** `layoutMode:'VERTICAL'` by itself doesn't guarantee the frame adapts to new children — if it has `primaryAxisSizingMode:'FIXED'` (not `'AUTO'`), the height stays hard-pinned at its previous value regardless of how much content is added inside; with `clipsContent: true` (the usual setting for a top-level mockup frame) all content beyond the old height becomes invisible without a single error anywhere in the call chain.
**Symptom:** a child container (e.g. the grid wrapper) grew correctly (its own `primaryAxisSizingMode` was `AUTO`), the script returned the CHILD's new height without complaint, but the screenshot of the ROOT frame shows the page without the added content at all — as if the insertion didn't work. A direct read of the root (`root.height`) immediately shows the old number — the discrepancy is visible only if you explicitly compare `root.height` with the sum of its children's heights rather than relying on "no error above the level → everything's fine".
**Pattern:** after adding new content into an AUTO-LAYOUT (`layoutMode !== 'NONE'`) yet `primaryAxisSizingMode:'FIXED'` chain of parents — explicitly check EVERY level of the chain upward, not only the new nodes' direct parent. If the root should simply hug the content (the typical case for a single-screen mockup, not a card with a deliberately hard height) — switch `root.primaryAxisSizingMode = 'AUTO'` as an explicit separate step AFTER all insertions, and re-read `root.height` to confirm real growth rather than trusting the last command.
```js
// added content to GridWrap — it is AUTO itself and grew correctly
gridWrap.appendChild(newRow); // OK, gridWrap.height grows

// but variant_a_desktop (GridWrap's parent) stayed FIXED — the new row is clipped by clipsContent
// controlDesktop.height is still 1233 although GridWrap is already 1258

// ✅ fix — as a separate step, AFTER all insertions
controlDesktop.primaryAxisSizingMode = 'AUTO';
// controlDesktop.height is now recomputed correctly (1258 + prior siblings)
```

### none-mode-root-frame-never-auto-hugs-after-child-removal-or-insertion


**Principle:** A top-level frame with `layoutMode:'NONE'` (the typical pattern for mobile "device viewport" mockups with fixed children like a bottom nav / URL bar over a scrolling content frame) never recomputes ITS OWN height on any child change — not on addition, not on removal, not on a height change of the auto-layout the scrolling content frame inside. This is NOT the same as `primaryAxisSizingMode:'FIXED'` on an auto-layout frame (there at least `layoutMode` hints at auto-layout semantics) — here `layoutMode:'NONE'` takes no part in any hug computation at all; the height is a purely manual number requiring an explicit `resize` after EVERY structural edit that changes the content's total height.
**Symptom:** you removed/added a child of the scrolling content frame (the scrolling content frame itself is a correct `VERTICAL` auto-layout; its `.height` recomputed correctly); the screenshot of the root NONE frame shows the old height (extra empty space at the bottom OR clipped content, depending on the direction of the change) — at first glance it looks like an auto-layout bug, but auto-layout has nothing to do with it; the problem is one level up.
**Pattern:** after any structural edit inside the scrolling content frame (or another auto-layout direct child of a NONE root) — recompute `newRootHeight = insiderTop + insider.height + <heights of the other fixed-chrome children>`, call `root.resize(root.width, newRootHeight)`, and re-set `x`/`y` of all fixed-chrome neighbours (bottom nav, URL bar) to the new bottom edge — the same technique already applied to other variant frames in earlier passes of the same file. Don't rely on "since the scrolling content frame is auto-layout, the parent adapts too".
```js
const insiderTop = header.height + tabs.height;
insider.x = 0; insider.y = insiderTop;
const insiderBottom = insiderTop + insider.height;   // read AFTER the structural edit, not before
const newRootHeight = insiderBottom + nav.height + urlBar.height;
root.resize(root.width, newRootHeight);              // a NONE root never does this by itself
nav.x = 0; nav.y = insiderBottom;
urlBar.x = 0; urlBar.y = insiderBottom + nav.height;
```

### bottom-sheet-fixed-backdrop-children-fixed-height-not-hug-after-list-edit

**Principle:** In files where a bottom sheet is built on the pattern "fixed 844 px root (backdrop) → the sheet wrapper (VERTICAL) → `content` (VERTICAL, single child — a list/form)", and the sheet wrapper/`content` were calibrated to the ORIGINAL content volume via `primaryAxisSizingMode: 'FIXED'` (not `'AUTO'`) — adding or removing items inside the nested AUTO-hugging list (`primaryAxisSizingMode: 'AUTO'`) correctly recomputes the height of the LIST ITSELF but does NOT recompute `content`/the sheet wrapper, whose FIXED height is an independent number unrelated to the content. The difference remains as a visible empty gap between the last list/form item and the bottom button panel (footer), which is physically pressed to the bottom of the sheet wrapper, not to the end of the real content.
**Symptom:** after `item.remove()` / `list.appendChild(newItem)` the screenshot shows a correctly trimmed/extended list, but then — a noticeable (tens to hundreds of px) empty block before the "Cancel"/"Apply"/submit buttons; or, conversely, when adding content (not only removing) the content is clipped by `content`'s bottom edge if the list's new height exceeded the old FIXED height. `get_metadata` / a structural read doesn't hint at the problem — the `content.height` / `sheetFilter.height` numbers are valid, just unrelated to the actual content; caught only by screenshot.
**Pattern:** an own `resize(width, 1)` → 'AUTO' on EVERY fixed-sizing ancestor (usually two levels: `content`, then the sheet wrapper) forces each to recompute its hug height from real content — a direct `primaryAxisSizingMode` change without a preliminary `resize` to a small number sometimes doesn't trigger a recompute in the same tick (see `createautolayout-default-size-hug-collapse` in `../SKILL.md` about this same class of problem). After the recompute — explicitly pin `sheetFilter.y = root.height - sheetFilter.height` so the modal stays "glued" to the bottom of the fixed-viewport backdrop (rather than staying at its original `y`, which would leave a grey gap at the TOP instead of the bottom).
```js
// content — the single child of sheet-filter, originally FIXED (inherited from a donor with a different content volume)
content.resize(content.width, 1);
content.primaryAxisSizingMode = 'AUTO';   // recomputes the hug height from the real list inside

sheetFilter.resize(sheetFilter.width, 1);
sheetFilter.primaryAxisSizingMode = 'AUTO'; // recomputes from hat + content + footer

sheetFilter.y = root.height - sheetFilter.height; // glue to the bottom of the fixed 844 px backdrop
```

### hardcoded-resize-height-drifts-from-hug-as-content-changes

**Principle:** When a donor container (e.g. a modal template) is auto-layout with `HUG` height, and the clone/adaptation sets an explicit `resize(w, h)` to a "hand-computed" height (the sum of known child heights at build time) — that number goes stale immediately on any later content change (text grew and wrapped to 2 lines, a child was added/removed), because `resize` switches the container's `primaryAxisSizingMode` / `layoutSizingVertical` to `FIXED`, decoupling the height from the content. The same pattern hits not only the modal root but ANY wrapper around auto-layout content (e.g. a wrapper around a table + action bar) if the wrapper's height was set by hand rather than inherited via `HUG` from the `HUG` content inside.
**Symptom:** content is clipped at the bottom/top edge (with `primaryAxisAlignItems=CENTER` — symmetrically at both edges) for no visible reason; to the eye it's "just cramped", although every child looks fine on its own. Not caught by static code review — visible only on a screenshot of the real assembled state.
**Pattern:** default — auto-layout + `HUG` along the whole container chain where applicable; do NOT compute height by hand and don't call `resize` for it. If the container is already auto-layout and `resize` accidentally pinned it — roll back: `container.primaryAxisSizingMode = 'AUTO'` (or `layoutSizingVertical = 'HUG'` in the child context) instead of recomputing the sum again. Check after cloning a template — compare the clone's `primaryAxisSizingMode` / `layoutSizingVertical` WITH THE ORIGINAL; don't rely on visual similarity.

### height-read-for-downstream-math-precedes-late-recalc-after-child-fill-assignment

**Principle:** Within ONE `use_figma` script, after `appendChild(newChild)` into a HUG auto-layout parent, `newChild.characters = …` and then `newChild.layoutSizingHorizontal = 'FILL'` — an immediate read of `parent.height` (the HUG parent, not newChild itself) for further geometric arithmetic (e.g. computing how far to move the neighbours below) may return a value LARGER than the same `parent.height` read a bit later in the same script without any additional mutations between the two reads. The recompute of the parent's HUG height after assigning `layoutSizingHorizontal` to its child apparently doesn't fully fit into the same synchronous tick as the mutation itself — and a `resize` called on the basis of the FIRST (inflated) read pins exactly the inflated number, which is not recomputed afterwards.
**Symptom:** geometric arithmetic built on `const h = node.height` right after a series of mutations (append + text + `layoutSizingHorizontal`) gives a seemingly random but reproducibly larger number (in the specific case 884 instead of the correct 756 — a discrepancy of exactly twice the new block's height), which then cascades into breaking the dependent manual `resize` calls (a neighbour/composer slides outside a fixed-height parent with `clipsContent=true` — visually disappears from the screen although it exists structurally). A repeat read of THE SAME property at the end of the script (no new mutations in between) returns the correct, settled value — i.e. the bug is not in the order of mutation operations but in the TIMING of the read between the mutation and the settling of the recompute.
**Pattern:** don't use the `.height`/`.width` of a HUG parent for subsequent manual resize arithmetic (shifting neighbours, growing an outer fixed container) in THE SAME script where a child's `layoutSizing*` was changed right before. Split into two `use_figma` calls: the first — all content mutations (append/text/FILL), the second — the (now settled) geometry read and all dependent resize arithmetic. If it must be one call — insert an extra (safe) repeat read of the same property immediately before using it in the arithmetic, rather than relying on a value captured right after the mutations. Always check the final geometry with a screenshot — a discrepancy of this kind throws no error; it just visually breaks the layout.
```js
// ❌ reading .height right after layoutSizingHorizontal='FILL' on the child — a possible unsettled tick
errorText.layoutSizingHorizontal = 'FILL';
const h = clone.height; // may be larger than the correct value
list.resize(list.width, clone.y + h + 16); // pins downstream geometry wrongly

// ✅ a repeat read of the same property immediately before using it in the arithmetic
errorText.layoutSizingHorizontal = 'FILL';
const settledHeight = clone.height; // same call, but: if in doubt — move to a separate use_figma
const cloneBottom = clone.y + clone.height; // read afresh; don't reuse h from an earlier point in the script
list.resize(list.width, cloneBottom + 16);
composer.y = list.y + list.height;
root.resize(root.width, composer.y + composer.height); // derive the WHOLE chain from already-settled numbers, not accumulated deltas
```

### fixed-sidebar-vs-hug-content-row-leaves-asymmetric-fill-gap


**Principle:** A `HORIZONTAL` auto-layout row with two columns — one of `FIXED` height (a sidebar, canonically 960 px), the other of variable content height (`Main Content`, hug) — the row itself (`counterAxisSizingMode: 'AUTO'`) hugs to the TALLER of the two columns, but that does NOT stretch the shorter column to the row's height: `layoutSizingVertical` on a child `INSTANCE`/`FRAME` doesn't give `FILL` without an explicit setting, and attempting `FILL` for a HORIZONTAL parent requires an explicit `counterAxisAlignItems` / per-child stretch that isn't there by default. Result — the short column stays at its own hug/fixed height, and in the gap between its bottom edge and the row's edge a foreign background (page/canvas) shows, not the short column's background.
**Symptom:** the same "shell + variable content" pair gives DIFFERENT symptoms depending on which column is taller in a specific frame — if the content is taller than the sidebar (960), a grey gap remains under the sidebar; if the sidebar is taller than the content (short content), the white `Main Content` background ends before the row's bottom edge and a foreign background shows there. Both are the same uncomputed asymmetry, just from different sides; fixing one direction (e.g. stretching the sidebar under a tall Overview) does NOT fix the other (a short Users tab).
**Pattern:** for each frame/state derived from a common shell (several tabs/cases with the same sidebar + content skeleton) — separately, not once on the first frame: read the final `bodyRow.height` AFTER all the frame's content is assembled, and explicitly `resize` the shorter of the two columns (sidebar OR Main Content, whichever is shorter in this frame) to that height. This is a step AFTER filling the content, not part of the skeleton — the content height is known only at the end of assembling the specific frame.
```js
const bodyRow = await figma.getNodeByIdAsync(bodyRowId);
const sidebar = await figma.getNodeByIdAsync(sidebarId);
const mainContent = await figma.getNodeByIdAsync(mainContentId);
const target = bodyRow.height; // the row has already hugged to the taller column
if (sidebar.height < target) sidebar.resize(sidebar.width, target);
if (mainContent.height < target) mainContent.resize(mainContent.width, target); // symmetric check — not only the sidebar
```

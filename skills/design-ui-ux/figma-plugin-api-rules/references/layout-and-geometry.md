---
name: figma-plugin-api-rules/layout-and-geometry
description: Read when creating or editing frames and geometry — auto-layout, HUG/FILL, resize, coordinates, rotation, strokes/shadows, radii, vector paths, traversal and safe deletion, canvas collisions
---

# layout-and-geometry — use_figma rules

Canonical rules; full symptom/diagnosis/code in the detail files below, under original slugs. Most failures are silent — verify numerically in a separate call and by screenshot, not from the mutation return.

Core rules in full in `../SKILL.md`: `createframe-default-white-fill`, `createautolayout-default-size-hug-collapse`, `page-children-bbox-collision-check`, `createframe-default-clipscontent-true-clips-child-shadows`.

## 1. Sizing axes and FILL/HUG/FIXED

- `primaryAxisSizingMode` runs along `layoutMode`, `counterAxisSizingMode` across it (HORIZONTAL: primary=width; VERTICAL: primary=height), independently at every level — fixing rows does not hug their VERTICAL parent, whose width is its own counter axis. Prefer screen-axis `layoutSizingHorizontal/Vertical`, which cannot be transposed. Never copy a collapse/recompute recipe between orientations without remapping; on an already correct frame, first try touching no sizing modes — child add/remove usually recomputes the primary axis alone.
- `minWidth = 0` is rejected; use `null` to clear min/max.
- `FILL` silently does not apply when the frame's own primary axis matches the FILL direction. For `layoutMode:'NONE'` use `constraints` (`STRETCH`, `SCALE`).
- Changing `layoutMode` resets `layoutSizing*` to HUG-derived values and can collapse a FIXED node. Immediately `resize` back and re-set both `layoutSizing*`. Likewise `appendChild` into a differently oriented parent resets child `FILL` to `FIXED`; re-set after every such move, verify by screenshot.
- Two FILL siblings split 50/50 — an empty FILL spacer halves the content. Empty-spacer variants: `FIXED` at 1px; keep FILL where it carries optional content. A single FILL child takes 100%; a deliberately unpaired slot stays `FIXED`.
- Variant swap on a FILL instance in a FIXED parent changes properties, not width. Grow the parent with `resize`; the child follows.
- Set parent `layoutMode` before children's `FILL`; FILL set under the old orientation stays resolved against the stale axis. Force recompute (`FIXED → resize → FILL`) only on a settled frame.
- `resize-on-fresh-autolayout-frame-before-hug-settles-corrupts-text-sizing`: `resize` on a just-created frame in the same script can flip TEXT children to `textAutoResize:'NONE'`/`FIXED` with bogus height. Assemble in one call, fix in the next.
- Post-mutation `layoutSizing*` reads can report `FIXED` where `HUG` was set while geometry is correct. Judge by actual `width`/`x`; re-check fresh if the node must reflow later.
- Never bind a variable to `itemSpacing` on a `SPACE_BETWEEN` frame: layout holds but the UI `Auto` affordance dies. Exclude in token walks; unbind via `setBoundVariable('itemSpacing', null)`.

## 2. FILL/HUG circularity and collapse

FILL needs a fixed parent size; HUG needs a child size. On one axis together they are circular and resolve degenerately — collapse to a sibling, to ~1px, or demotion — never the intended size. Pin the parent on that axis before giving children FILL; check up to the nearest fixed ancestor.

- FILL child in HUG parent: subtree collapses to widest non-FILL sibling. Toggling counter axis back to `AUTO` after pinning width, then appending FILL text: height ~1, width unwrapped. Keep counter FIXED from `resize`; only primary `AUTO` for HUG height. A VERTICAL frame with unexpected counter `AUTO` can hug far below nested FIXED children — compare a correct sibling, restore `FIXED` + `resize`, re-set HUG height after.
- An intermediate `FIXED`+`FILL` wrapper between HUG cell and text blocks growth on wrap. Audit every layer cell→leaf; convert FILL-in-HUG-chain to HUG. Forcing the outer cell alone can collapse all cells.
- Hugging a parent whose child is FILL demotes the child to `FIXED` at current size. Convert bottom-up: child first, then parent. A node that is itself a FILL child rejects `primaryAxisSizingMode='AUTO'` (rolls back same script): collapse trick `FIXED → resize(w,1) → AUTO`, then `layoutSizingVertical='HUG'`. But FILL height in a fixed viewport is often deliberate — then don't convert, just insert content.
- Clones carry sizing literally: FILL clone into HUG parent collapses; clone into differently oriented parent can acquire FILL where source had HUG. Capture source width before cloning (post-insert reads are corrupted); re-set both `layoutSizing*` after insert.
- TEXT created `visible=false` with FILL width can freeze at width 0 even when later shown (HUG is immune). Build visible, explicit FIXED container width, `textAutoResize='HEIGHT'`, then hide. Master fix reaches non-overridden instances.

## 3. Positioning inside auto-layout

- Order controls position: manual `.x`/`.y` on an in-flow child is silently ignored; position recomputes from `children` order + `itemSpacing`. `appendChild` lands last regardless of later coordinates — use `insertChild(index, node)`, read coordinates after reorder. Then check ancestors for FIXED blockers clipping the new size. Conflicting report: manual `x` has also been seen to silently reparent the child to the page as an orphan, visible next read. Either way treat manual coordinates on in-flow children as unsafe and verify `parent` in a separate call.
- Overlays: `layoutPositioning='ABSOLUTE'` before `x`/`y`. AUTO→ABSOLUTE frees flow space, so a FILL sibling holding a reserve for it grows — pin that sibling `FIXED` separately. `createInstance()` defaults to AUTO (immediate `x`/`y` ignored); clones inherit source positioning, possibly stale ABSOLUTE/AUTO. Set explicitly in both cases.
- `insertChild` indices count from the current array at each call. Re-read child ids between calls in a series.
- `SPACE_BETWEEN` with one child centres it — after removing one of two, and on every clone where the second is removed. Fix parent `primaryAxisAlignItems='MIN'`; child `x=0` does nothing.
- `counterAxisAlignItems:'CENTER'` centres in the padding box; asymmetric padding shifts in-flow content by half the difference at any size. Equalise padding, don't hand-compensate. ABSOLUTE overlays ignore padding — true-centre formula separately.

## 4. Absolute children and constraints

- ABSOLUTE child at negative coordinates may not render even with `clipsContent=false`. Add parent padding on the protrusion side; keep the child positive. Padding shifts in-flow children, not ABSOLUTE ones.
- FILL on an ABSOLUTE child throws. Stretch/pin with legacy `constraints` (`{horizontal:'STRETCH', vertical:'MAX'}`), then set initial `x`/`y`.
- Bottom/right-pinned overlays need the matching constraint (`vertical:'MAX'`), not just a coordinate, or they detach when a HUG parent grows. Verify across clones: `parent.height - (child.y + child.height)` = expected gap.
- Pinned children move on parent `resize` and on their own height change (edge stays). Resize parent first, set pinned `x`/`y` last, anchored to an untouched `MIN`/`MIN` neighbour — hand-setting before resize double-applies the delta. Same ordering for `STRETCH` children of plain frames, whose `y` shifts on own HUG resize (Δy ≈ −Δheight/2) and again on parent resize.
- ABSOLUTE overlays render in `children` z-order with stale static geometry after container resize. Backgrounds first via `insertChild(0, …)`; recompute overlay geometry after any container change.
- Manual fixed-gap rows don't reflow when an item resizes: sort by `x`, recompute left→right, grow container if the last item crosses its edge.

## 5. Fixed ancestors, height and clipping

- FIXED auto-layout + `clipsContent=true` does not grow on child addition; extras exist in tree, clipped on render. Counts won't show it — screenshot, compare summed heights+gaps+padding to `node.height`, and check every ancestor: a growing child inside a FIXED root still clips. A `layoutMode:'NONE'` root never auto-hugs; recompute its `resize` and re-pin fixed chrome after edits inside.
- Enabling `layoutMode` on a populated frame hug-shrinks it before FIXED can be set; earlier `resize` doesn't survive. Repeat `resize` after all layout settings.
- Hand-computed `resize` height pins a HUG container FIXED and goes stale. Keep HUG up the chain; if pinned, restore `AUTO`/`HUG` rather than recomputing sums. Compare clone sizing modes with the original.
- Bottom sheets calibrated FIXED keep a gap/clip after list edits (only the inner list recomputes). Force each fixed ancestor `resize(width,1) → 'AUTO'`, re-glue `sheet.y = root.height - sheet.height`.
- HUG parent `height` read in the same script after a child's `layoutSizing*` change can be unsettled/inflated; downstream arithmetic pins the wrong number. Split mutation and geometry reads across calls, or re-read just before use.
- A HORIZONTAL row hugs to the taller column without stretching the shorter; foreign background fills the gap on either side. After assembly, `resize` the shorter column to row height — per frame, symmetrically.

## 6. Sections and groups

- SECTION children use section-local coordinates (`child.x = PADDING`, never `+ section.x`); manual coordinates are respected (not auto-layout). `resizeWithoutConstraints` size comes from local `child.x + child.width` — subtracting `section.x` throws negative. Reassigning saved page-absolute coordinates after `section.appendChild` double-offsets; assign `target − section.x/y` or reuse padding constants.
- `page.appendChild(section)` doesn't guarantee page parentage: membership is recomputed geometrically and an overlapping section can be reparented inside another, making separate walks duplicate. Check `section.parent.type` first. The same reshuffle can reorder sibling sections' `x` after several section resizes; re-read and re-set `x` afterwards.
- Growing a section can overlap unrelated page siblings while internal checks and its isolated screenshot pass. Bbox-check the section against all `page.children`; grow along a pre-scanned empty axis.
- Page merge needs no descendant math: `targetPage.appendChild(section); section.x/y = …` per section; verify source page empty before `page.remove()`. `SECTION.clone()` preserves positions, not `children` order — identify by content before renaming.
- GROUP auto-deletes on losing its last child; a following `group.remove()` throws and rolls back the script. Skip it or re-read by id first. Empty FRAMEs persist. GROUP children report coordinates in the group's parent system: subtract `group.x/y` when moving a child into a new frame; never subtract for FRAME sources.

## 7. Tables, cloning and instances

- Header/data cells from different templates auto-size to their own text; columns diverge. Build one real data row as width truth, force `resize` + `FIXED` on header and all rows, verify per-column width arrays, not screenshots.
- Add columns by cloning a neighbouring cell, changing only text, `insertChild` at live `findIndex`. Per row capture references first, insert-then-remove by reference, never cached indices.
- FIXED row frames keep stored `width` after columns are deleted/narrowed; ghost width hides under clip, surfaces unclipped. `row.resize(sum of child widths, height)` on every row. Header instance `resize` can confirm in return yet revert next call (data cells hold): re-read in a separate call, re-set on mismatch.
- Uncropped table reference: clone the inner table frame, not the clip wrapper; `clipsContent=false`, counter `FIXED`, `resize` to full row width, hide scrollbar child — else `node.width` stays viewport-narrow.
- Comparison tables row-major (`Row > [cell,cell,cell]`) so heights synchronise; pin row to tallest cell, cells `layoutSizingVertical='FILL'`; group columns instead of spacers.
- Check a reference frame's size before cloning — a page-sized wrapper around one small component must not be cloned whole.
- Silent orphans: `createNodeFromSvg` result must be appended before anything that may throw (remove in `catch`); extracting a child from a cloned wrapper leaves the wrapper top-level — clone the child directly or remove the wrapper. Page-wide collision check after all clone/extract work.
- `SCALE`/`SCALE` clone in a fresh 100×100 frame distorts on frame resize. Reset constraints `MIN`/`MIN` after append, or size the parent before appending.
- Instance sublayer under `layoutMode:'NONE'` parent: geometry override blocked — `resize` no-ops, `x`/`y` throws "cannot be overridden" (diagnose: identity `node.x = node.x`). `detachInstance()` that node first; in a shared master, detach on the master and verify cascade. Any unhandled throw rolls back the whole `use_figma` call — isolate or try/catch risky ops.
- Never `resize` a COMPONENT_SET (variants scale/distort on SCALE constraints): `resizeWithoutConstraints`, re-read variant sizes, leave 8–12px inset; the set frame doesn't hug, so out-of-bounds variants clip invisibly.
- Fixed row + flow badge overflows a fixed card. First test if the instance itself resizes (scratch, `FIXED`+`resize`): if yes, plain `[FILL][FIXED]` siblings; only if not, row FILL + badge ABSOLUTE in its empty tail, watching long-text overlap.

## 8. Vectors, rotation, clipping, strokes and shadows

- `vectorPaths.data` needs spaces (`'M 0 90 L 60 70'`); `'M0 …'` throws. `vectorpaths-node-box-normalizes-to-path-bbox`: box normalises to path bbox, `x`/`y` = bbox minimum, not zero; author the bbox in or recreate the node.
- `vector.fills = […]` destroys per-region fills. Clone and override `vectorNetwork.regions[i].fills`. Shared-viewBox SVG paths become separate Vectors; side-by-side viewBox offsets duplicate width — merge multi-region, overlap in one frame, or use TEXT.
- VECTOR rotated 90°/270° swaps bbox dimensions. `rectangle.rotation` pivot is not the centre; compute `relativeTransform` about an explicit centre. Walk ancestors for non-zero `rotation` before inserting directional geometry (metadata hides it); compensate or pre-rotate vertices. `vector.resize` after `setVectorNetworkAsync` can render non-square geometry rotated 90° while vertices read right — author target coordinates directly.
- Mixed 0°/90° and 45° geometry anywhere under a `clipsContent=true` ancestor renders the whole clip subtree blank, data correct, no error, even across child frames and after `figma.union`; not stale-read. Use one orientation family in the clip, or plain ELLIPSE/STAR. `clipsContent=false` rendering correctly confirms it.
- `PatternPaint` is in the `.d.ts` but runtime rejects `type:'PATTERN'`. Substitute a tile node cloned into a grid in a clipping container; 45° hatch tile overlay is one pentagon band, seamless.
- `ellipse-arcdata-inner-radius-zero-renders-a-pie-sector`: `innerRadius:0` is a pie sector regardless of stroke. Ring = `innerRadius = 1 − thickness/radius`, filled, `strokes=[]`, track/progress same radius; read back `innerRadius > 0`.
- Protruding element's shadow offsets along the protrusion axis, not always down. INSIDE stroke seam at a flat join: shift adjacent element 1px inward to cover it. Small circle frames: `clipsContent=false`, `strokeAlign='INSIDE'`, or rings square off and borders flatten.
- Root `clipsContent=false` (dropdown escape) kills visual corner rounding. Push radii to header (top) and footer (bottom), middle square; overlay as direct ABSOLUTE root child with own radius/shadow.
- `shadow-extent-vs-clipping-ancestors-scan`: shadow cut by first clipping ancestor smaller than box + reach (`|offset|+radius+spread`). Scan all DROP_SHADOW nodes against all clipping ancestors (fixing one level exposes the next), excluding intended device-edge root clip; rerun overflow checks after lifting clips.
- `strokeWeight = N` sets all sides, turning a one-sided divider into a frame. Read per-side weights; set sides individually if unequal.
- Effect-style binding replaces the shadow value; matching role name ≠ matching value. Compare before binding; keep raw effect and record divergence. Light/dark Tests frames need own fill bound to the mode background token, else dark text is near-invisible on white canvas.

## 9. Composition patterns and conversion recipes

- Axis-spread heuristic explodes on true 2D grids (all cells one row/column, HUG ancestors bloat). Many children varying in both X and Y: skip-and-report as grid; check a sibling file's handling first. Rollback = exact pre-conversion coordinates + `layoutMode:'NONE'`.
- html-to-figma children are in paint order, not visual order; enabling auto-layout reassembles by array order. Capture `y` first, `insertChild` ascending.
- Backing + icon overlap can't be auto-layout siblings: move fill/radius/shadow/padding onto the frame, icon sole child; move `effectStyleId` before removing the backing.
- Spacing-wrapper collapse (padding added to child) is unvalidated: FIXED child padding can exceed its box; FILL child stretches and loses margins. Check padding sums and new-parent sibling convention.
- Per-item alignment: no `layoutAlign`, no per-child counter alignment. Each item in its own FILL HORIZONTAL row wrapper; set that row's `primaryAxisAlignItems` MIN/MAX/CENTER.
- Icon aligned to first text line: wrap in FILL-height frame with the same `paddingTop` token as the text block. No magic offset; centring on the whole block is wrong.
- Inserting siblings into a `[FILL title][HUG actions]` row breaks the implicit spacer. Rebuild as HUG groups + parent `SPACE_BETWEEN`, or a dedicated spacer.
- Screen conversion, bottom-up: hug leaves → row wrappers in VERTICAL HUG list → body wrapper (clip, FILL height; list in flow, banners ABSOLUTE+constraints) → root VERTICAL but FIXED viewport height, reorder before enabling `layoutMode`, `resize` safety net, screenshot vs original each stage.
- Bottom-sheet shell: convert title wrapper/content/bottom panel to VERTICAL HUG (hard-coded content height collapses to real content — expected), inset on panel only (remove duplicate button-row padding), sheet HUG, root FIXED with `primaryAxisAlignItems='MAX'`; over real content, overlay ABSOLUTE STRETCH/STRETCH instead. Sheet sits shorter/lower — tell the user; that is the fix.
- Hugging an all-FILL card needs the full chain flipped bottom-up (TEXT HUG; each frame `layoutSizingHorizontal='HUG'` + own width-axis `AUTO`; fixed anchors untouched). Pointwise hug collapses width, explodes height. Only anchor narrower than wrapping content: don't hug, keep FIXED width. Setting counter `FIXED` also flips own `layoutSizingHorizontal` to `FIXED`.

## Detail Files

Relative to skill root; open with `muse.read` for full symptom/diagnosis/code.

- `references/layout-sizing-axes.md` — §1: axes, FILL no-op, spacer, resets, variant, fresh resize, itemSpacing.
- `references/layout-hug-fill-collapse.md` — §2: circularity triggers, demotion, self-FILL, invisible text.
- `references/layout-positioning.md` — §3: order vs coordinates, ABSOLUTE, SPACE_BETWEEN, padding.
- `references/layout-constraints-and-absolute.md` — §4: pinned overlays, constraints, z-order, reflow.
- `references/layout-fixed-ancestors-and-height.md` — §5: FIXED/NONE clipping, stale heights, sidebar.
- `references/layout-sections-and-groups.md` — §6: section coordinates/absorption, page merge, groups.
- `references/layout-tables.md` — §7 tables: column widths, add-column, ghost width, header revert.
- `references/layout-cloning-and-instances.md` — §7 cloning: orphans, SCALE, detach, component set, badge.
- `references/layout-vectors-and-rotation.md` — §8 vectors: paths, regions, rotation, clip-blank, pattern, arc.
- `references/layout-clipping-strokes-shadows.md` — §8 clipping: shadows/scan, strokes, radii, effects.
- `references/layout-composition-patterns.md` — §9 patterns: grid, paint order, backing, spacing, alignment.
- `references/layout-conversion-recipes.md` — §9 recipes: screen, bottom sheet, hug-card.

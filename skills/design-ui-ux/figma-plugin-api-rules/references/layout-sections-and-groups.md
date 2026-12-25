---
name: figma-plugin-api-rules/layout-sections-and-groups
description: Read when working with SECTION or GROUP nodes, merging pages, or moving nodes into sections — full detail for layout-and-geometry.md §6.
---

# layout-sections-and-groups — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### section-node-children-use-section-relative-coordinates

**Principle:** Children of a `SECTION` node are addressed in coordinates RELATIVE to the section's top-left corner, not in absolute canvas coordinates — contrary to the intuition that "a section is just a visual grouping on the canvas". `child.x = 48` puts the child 48 px from the section's left edge wherever the section itself sits (`section.x` can be anything). A `SECTION` is NOT auto-layout — manual `child.x`/`child.y` are set and respected (unlike an auto-layout FRAME, where a manual x is ignored — see `autolayout-child-x-assignment-orphans-node`).
**Symptom:** assembling content inside a section by "absolute" coordinates (`child.x = section.x + PADDING`) pushes the child far to the right; relative ones (`child.x = PADDING`) land correctly.
**Pattern:** quick convention check — for a section at `y=2100` its first child has `y≈88` (not `≈2188`) ⇒ coordinates are section-local. Position children as in an ordinary container: `child.x = PADDING; child.y = PADDING`.

### new-section-can-get-spatially-absorbed-into-existing-section

**Principle:** `page.appendChild(newSection)` does not guarantee that the new `SECTION` stays a sibling at page level — Figma periodically recomputes SECTION membership by geometry (bounding box), not by the explicit parent from the Plugin API. If the new section's position/size (or a later growth of an existing neighbouring section) leads to a geometric overlap with an existing SECTION, the new section may end up REPARENTED inside the existing one as a child — silently, without error, despite the explicit `page.appendChild` at creation.
**Symptom:** `node.parent` of a section meant to be top-level unexpectedly points at ANOTHER SECTION, not the `PAGE` — found not by an error but by redundant results: a `findAll` walk from the "independent" new section yields THE SAME nodes already found when walking the neighbouring section (duplicates in the combined list where 2 disjoint trees were expected).
**Pattern:** if 2 independent trees were expected (e.g. the main cluster + a new section next to it) — before walking "each separately", compare `newSection.parent.id` with the expected `page.id`. If the parent is another SECTION, walk ONCE from the outer (root) node — the nested tree is already in the result; a separate pass over the nested section gives pure duplicates, not new data.
```js
const section = await figma.getNodeByIdAsync(newSectionId);
if (section.parent.type === 'SECTION') {
  // reparented — walk only from section.parent (or the page), not from both separately
}
```

**Related symptom — the same geometric reshuffle moves `x`, not only `parent`.** After `resizeWithoutConstraints` on SEVERAL neighbouring top-level SECTION nodes in a row (the height of two sections out of five reduced sharply in one pass), all 5 sections of the page silently changed their order by `x` once — without a single line of code touching `x` directly; no error, no warning. Found not at the moment of the height edit but by a separate read-only call a bit later. Manually re-setting `x` to the original plan held on a repeated independent check. Looks like the same periodic geometry recompute mechanism of SECTIONs as the reparenting above, but here the effect is not a change of `parent` but a silent "tidying" of SIBLING positions at page level. Verified on a mobile chat app file — pattern: after ANY `resizeWithoutConstraints` on several sections in a row, if the relative order of sections matters (e.g. a narrative sequence of screens) — re-read `page.children.filter(n => n.type === 'SECTION')` and explicitly re-set `x` to the intended plan AFTER all resize operations; don't trust the values set at creation time.

### section-resize-must-use-local-not-page-absolute-coordinates


**Principle:** `SECTION.resizeWithoutConstraints(w, h)` expects dimensions computed from the children's **section-local** coordinates (the ones children have RIGHT AFTER `section.appendChild(child)` — see `section-node-children-use-section-relative-coordinates` above), not from the section's own page-absolute coordinates. Subtracting `section.x`/`section.y` (page-absolute) from already-local `child.x`/`child.y` is a double shift into the negative, not a normalisation.
**Symptom:** `resizeWithoutConstraints` throws `Property "width" failed validation: Number must be greater than or equal to 0` — the section sits at a large page-absolute offset (e.g. x=15356, typical for the Nth section in a row of existing ones), while its children have small local coordinates (e.g. x=2140) — subtracting `section.x` from `child.x` gives a deeply negative number.
**Pattern:** compute `sectionWidth`/`sectionHeight` DIRECTLY from the local `child.x + child.width` (+ margin) — without any arithmetic on `section.x`/`section.y`. The section itself already sits at the right page-absolute place (set by a separate `section.x = …; section.y = …;` before or after appending the children) — its own position and its size are computed in independent coordinate systems (the first — absolute position on the page, the second — a bounding box in the children's local coordinates).
```js
// ❌ WRONG — child.x is already section-local (60..2140), but the code also subtracts section.x (15356, page-absolute)
const sectionW = (wrap3.x + wrap3.width + 60) - section.x;  // 2140+940+60-15356 = negative → throws

// ✅ RIGHT — the children's local coordinates are self-sufficient; section.x is not part of the formula
const sectionW = wrap3.x + wrap3.width + 60;                 // 2140+940+60 = 3140, correct
section.resizeWithoutConstraints(sectionW, sectionH);
```

### section-clone-may-reverse-children-array-order

**Principle:** `SECTION.clone()` copies all child FRAME/INSTANCE nodes with their relative positions (`x`/`y` inside the section) correctly, but does NOT guarantee the same order in the resulting `clone.children` array as in the original — the visual left-to-right / top-to-bottom order (by `x`/`y`) may stay the same while the TRAVERSAL order (`clone.children[0]`, `[1]`, …) turns out reversed relative to the original `appendChild` order.
**Symptom:** a destructuring like `const [f1, f2] = clone.children` and subsequent naming/labelling by that order (`f1.name = 'A'`, `f2.name = 'B'`) yields a node NAMED "A" physically standing where node "B" stood before (and in the original) — a name↔content mismatch not caught by a position/geometry check (that stays correct), only by explicitly reading each node's content (text/structure) after the rename.
**Pattern:** after cloning a SECTION with several children — don't rely on the `children` index to identify "which node this is"; verify by content (e.g. `findAll(n => n.type==='TEXT').map(t=>t.characters)`) BEFORE renaming/annotating, or rename after the fact based on the content read, not on a pre-chosen order.

### page-merge-recipe-reparent-then-set-section-xy-no-child-math-needed

**Principle:** Merging N SECTION nodes from one page onto another (combining two Figma pages into one) requires no coordinate recomputation for any descendant — the combination of two already documented facts (`cross-page-appendchild-moves-node` in `../SKILL.md`: `targetPage.appendChild(section)` moves a section between pages directly by ID; `section-node-children-use-section-relative-coordinates` above: a section's children's coordinates are section-local, not page-absolute) gives a ready "one line per section" recipe: `targetPage.appendChild(section); section.x = newX; section.y = newY;` — setting `section.x`/`section.y` after the move shifts ALL the section's descendants in cascade (their local coordinates are untouched; page-absolute is recomputed automatically by transform composition). Works identically for sections already on the target page (just reposition, no reparent) and for those moved from another page.
**Symptom (when the recipe is NOT used):** trying to shift each descendant of the section by a delta by hand (`child.x += dx`) is redundant and risks accumulating rounding error / missing a nested node — the recipe does it with one assignment per section, not per node.
**Pattern:** for merging pages — one `use_figma` call, ID addressing without `setCurrentPageAsync` (not required for purely ID-based reparent/reposition operations): get both pages and all sections by id → `targetPage.appendChild(section)` for sections from the other page → `section.x = X; section.y = Y;` for ALL sections (both native and moved) per a precomputed non-overlapping layout (see `page-children-bbox-collision-check` in `../SKILL.md` — use the same house gap convention already visible in the file, e.g. 219 px). Finally: verify the source page is empty (`page.children.length === 0`) BEFORE `page.remove()`, so as not to lose unforeseen children.
```js
const targetPage = await figma.getNodeByIdAsync(targetPageId);
const section = await figma.getNodeByIdAsync(sectionIdFromOtherPage);
targetPage.appendChild(section);   // reparent — section.parent is now targetPage
section.x = newX; section.y = newY; // shifts ALL descendants in cascade; don't touch their (section-relative) x/y at all
```

### section-resizewithoutconstraints-growth-can-collide-with-unrelated-page-siblings

**Principle:** `SECTION.resizeWithoutConstraints(w, h)` to fit new/moved children is checked for collisions only against the section's OWN children (an internal pairwise bbox check) — but the very growth of the section's bounding box can geometrically overlap COMPLETELY UNRELATED nodes on the same page (other sections/frames unrelated to the current task) that are not children of this section and therefore take no part in the internal check at all. This is a separate failure mode from `page-children-bbox-collision-check` (that one is about positioning NEW top-level nodes) and from `new-section-can-get-spatially-absorbed-into-existing-section` (that one is about reparenting a NEW section into an existing one) — here the section remains a normal top-level child of the PAGE, no reparenting happens; the problem is purely visual/geometric.
**Symptom:** the internal collision check (pairwise bbox among `section.children`) shows 0 collisions, `section.screenshot()` in isolation looks fine (a node screenshot captures only its own children) — but viewing the whole page, the new content visually "runs over" someone else's frame elsewhere on the page; the user catches it by eye on an overall screenshot before any automated check does.
**Pattern:** after ANY `resizeWithoutConstraints` of an existing section — always repeat the bbox check in TWO passes: (1) internal pairwise among `section.children` (as usual), (2) the `section` bbox (via `absoluteTransform`) against EVERY other `page.children[i]`. It's cheaper to plan the section's growth ALONG the axis for which a preliminary page-wide scan has already confirmed emptiness at any value of the other axis (e.g. "there is nothing to the right of the section on the page at any Y" → grow only in width, don't touch height) than to grow in both directions blindly and roll back later.
```js
function overlaps(a, b) { return a.left < b.right && a.right > b.left && a.top < b.bottom && a.bottom > b.top; }
const sectionAbsX = section.absoluteTransform[0][2], sectionAbsY = section.absoluteTransform[1][2];
const sectionBox = { left: sectionAbsX, top: sectionAbsY, right: sectionAbsX + section.width, bottom: sectionAbsY + section.height };
const externalCollisions = [];
for (const n of page.children) {
  if (n.id === section.id) continue;
  const ax = n.absoluteTransform[0][2], ay = n.absoluteTransform[1][2];
  const b = { left: ax, top: ay, right: ax + n.width, bottom: ay + n.height };
  if (overlaps(sectionBox, b)) externalCollisions.push({ name: n.name, id: n.id });
}
```

### reassigning-page-absolute-xy-after-appendchild-into-section-double-offsets


**Principle:** `section.appendChild(node); node.x = savedAbsoluteX; node.y = savedAbsoluteY;` — the classic "forgot that x/y are now relative to the new parent" mistake (see `clone-reparents-to-currentpage-if-source-not-on-currentpage` in `../SKILL.md`, but that's about cloning to another PAGE; here it's about a **SECTION**; the exploitation pattern is slightly different and easier to miss, because the operation "wrap an already finished layout in sections" looks purely cosmetic). If `savedX/savedY` were PAGE-ABSOLUTE coordinates (natural when the node used to be a direct child of the PAGE) and the section itself isn't at (0,0), then after the assignment the node's real absolute position = `section.x + savedX`, `section.y + savedY` — i.e. the section's offset is added ON TOP of already-absolute numbers rather than replacing them.
**Symptom:** the section screenshot shows nodes shifted far down/right from the expected place, with large empty margins on top/left — visually like a "broken layout", but the structure (auto-layout, children, sizes) is completely correct; the shift grows cumulatively with each next section if the sections themselves sit at increasing Y (as in a grid of N rows) — the second row is shifted more than the first, the third more than the second, etc., which masquerades as a "progressive bug" while it's the same mechanism on every section.
**Pattern:** after `section.appendChild(node)` assign coordinates recomputed RELATIVE to the section itself: `node.x = targetAbsoluteX - section.x; node.y = targetAbsoluteY - section.y`. If all sections are built with the same padding around the content (the typical case), the coordinates inside each section come out as the same constants (e.g. "the first column is always at paddingX from the section edge") — i.e. after the first section the rest need no recomputation, just the insertion of the same constant.
```js
// ❌ WRONG — savedX/savedY were absolute page coordinates
const savedX = node.x, savedY = node.y;   // captured while node was still a child of the PAGE
section.appendChild(node);
node.x = savedX; node.y = savedY;         // now this is the section offset + savedX — a double shift

// ✅ RIGHT — recompute relative to the section
section.appendChild(node);
node.x = targetAbsoluteX - section.x;
node.y = targetAbsoluteY - section.y;
```

### group-auto-dissolves-on-last-child-removal-remove-call-throws

**Principle:** A Figma GROUP cannot exist without at least one child — when a programmatic "GROUP → FRAME" conversion (create a new FRAME in the group's place, move all children via `appendChild` into the new container) takes the GROUP's last child, the group **auto-deletes itself** by the same engine, before any explicit `.remove()` on it.
**Symptom:** `Error: in remove: The node with id "<groupId>" does not exist` — while a few lines earlier the same `groupId` resolved fine through `getNodeByIdAsync` and was used (`group.name`, `group.children`, etc.) without errors. The script is atomic — the error on the last line rolls back everything, including the already created FRAME and the moved children.
**Pattern:** after the `frame.appendChild(child)` loop that takes the group's last child — do NOT call `.remove()` on the original groupId blindly; re-read it via `getNodeByIdAsync` and call `.remove()` only if the reference still exists.
```js
const children = [...group.children];
for (const child of children) frame.appendChild(child);
const stillThere = await figma.getNodeByIdAsync(gid);
if (stillThere) stillThere.remove(); // the group may have self-deleted already — remove() on a missing id throws
```

**Also:** a FRAME behaves differently — an empty FRAME stays in the document and needs an explicit `.remove()` if unwanted. GROUP and FRAME are asymmetric here. If a post-check is needed, `await figma.getNodeByIdAsync(group.id)` returns `null`; no try/catch required.

### group-children-xy-relative-to-groups-parent-not-group-itself

**Principle:** A `GROUP` node (unlike a `FRAME`) has no coordinate origin of its own — the group's children's `.x`/`.y` are reported by the API in the coordinate system of the GROUP'S PARENT, not of the group itself, although the group also reports its `.x`/`.y` in that same parent system (i.e. the group and its children share one coordinate base — the group's parent). Moving a child from a GROUP into a new FRAME ("group-to-frame" conversion) with a naive `child.x = childXBeforeMove` (no correction) puts the child where it would be if the FRAME itself were transparent at 0×0 — i.e. shifted sideways by the original group.x/group.y.
**Symptom:** after a group→frame conversion the single/several children fly far outside the new (small) frame — the frame's final bounding box inflates many times over (drift of up to 300 px observed on a 30 px frame), and auto-layout HUG parents further up the tree inflate in cascade (the screen's height/width grows noticeably for no visible reason on a screenshot, unless compared with a reference).
**Pattern:** when moving a child from a GROUP into a new FRAME — subtract the coordinates of THE GROUP ITSELF (not the frame's parent) before restoring: `cx = child.x - group.x; cy = child.y - group.y`. For FRAME sources (not GROUP) this subtraction must NOT be done — there `.x`/`.y` are already honestly frame-relative; subtracting would break a correct move.
```js
// ❌ WRONG for a GROUP source — child.x is already in the group's ANCESTOR coordinates, not the group's
const childSnapshots = group.children.map(c => ({ node: c, cx: c.x, cy: c.y }));
// ... after appendChild into the new frame: node.x = cx — shifted sideways by group.x/group.y

// ✅ RIGHT — subtract the group's coordinates to get the offset relative to the NEW frame (which takes the group's place)
const localX = group.x, localY = group.y;
const childSnapshots = group.children.map(c => ({ node: c, cx: c.x - localX, cy: c.y - localY }));
```

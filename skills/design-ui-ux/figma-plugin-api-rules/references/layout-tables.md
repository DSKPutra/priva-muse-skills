---
name: figma-plugin-api-rules/layout-tables
description: Read when building or editing auto-layout tables — column widths, adding columns, uncropped references — full detail for layout-and-geometry.md §7.
---

# layout-tables — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### table-header-cell-column-width-mismatch

**Principle:** Header cells and data cells cloned from DIFFERENT master templates auto-size independently to the length of THEIR OWN text — the total widths of the header row and data rows diverge and columns don't align, even with identical `layoutMode: 'HORIZONTAL', itemSpacing: 0`.
**Symptom:** `headerRow.width !== row.width`; header and data columns visibly don't line up.
**Pattern:** first build ONE complete data row with real content (its natural width is the source of truth), then force the same widths onto the header and the remaining rows: `resize(targetWidth, h)` + `layoutSizingHorizontal = 'FIXED'`; verify with a per-column comparison of `row.children.map(c => c.width)` arrays (0 mismatches), not a visual screenshot (a scroll-viewport screenshot may return a cached crop).
```js
// ❌ independent assembly — columns diverge
const headerCell = headerTemplate.clone(); headerRow.appendChild(headerCell);
// headerCell auto-fitted the short label "UUID" → width ~120
const dataCell = cellTemplate.clone(); row.appendChild(dataCell);
setCellText(dataCell, 'e346d173-1d88-449c-ba75-cc7e337c09b0'); // auto-fitted the long text → width ~470
// headerRow.width !== row.width, columns don't match

// ✅ force the same width on the header AND on every data row of the same column,
// based on REAL content (not an arbitrary number)
const targetWidth = dataCell.width; // the width of an already-built data cell beats guessing
headerCell.resize(targetWidth, headerCell.height);
headerCell.layoutSizingHorizontal = 'FIXED';
dataCell.layoutSizingHorizontal = 'FIXED'; // and on every data cell of the same column in the other rows too
```

### add-column-clone-neighbor-not-build-from-scratch

**Principle:** When adding a new column to an auto-layout table (ROW = `layoutMode: HORIZONTAL`, every cell an INSTANCE of the same `table header` / `table cell` component) — clone a NEIGHBOURING cell of the same type (`anchorNode.clone()`), change only the clone's text, and `insertChild` it at the right position using a live `row.children.findIndex(c => c.id === anchorNode.id)` (not a cached index). Don't assemble a new cell from primitives — hand-picking padding / width / text colour / border almost never matches the other cells of the same row 1:1.
**Pattern:** do the removal of extra columns and the insertion of the missing one in a single pass per EVERY row (header + all data rows): first capture references to all affected nodes (the ones to delete + the anchor to clone) BEFORE any mutation, then clone + insert, then delete — "insert-then-remove" is robust to index shifts, "remove-then-insert by cached index" is not. Auto-layout recomputes the `x` of all neighbours after `insertChild` / `.remove()` — don't touch geometry by hand.
```js
const children = row.children;               // snapshot BEFORE mutations
const toDelete = [children[9], children[15], children[24]];
const anchor = children[18];                  // the neighbour whose style we clone

const clone = anchor.clone();
const cloneText = clone.findOne(n => n.type === 'TEXT');
await figma.loadFontAsync(cloneText.fontName); // the current font, not a hardcode
cloneText.characters = 'COLUMN NAME';
row.insertChild(row.children.findIndex(c => c.id === anchor.id), clone); // live index

toDelete.forEach(n => n.remove());            // remove AFTER insert, by reference — not by index
```

### fixed-sizing-row-frame-does-not-shrink-after-child-deletion

**Principle:** A table ROW frame (`layoutMode: HORIZONTAL`, `primaryAxisSizingMode: 'FIXED'`) stores its own `.width` as a separate property, not derived from the sum of its children — deleting/narrowing child columns does NOT recompute `row.width` automatically (unlike `primaryAxisSizingMode: 'AUTO'`, where it happens by itself). The row stays physically wide (e.g. 5264 px — the old 24-column size) even when the visible children already sum to 1184 px — the extra space is simply empty and invisible while the container clips to its narrow width.
**Symptom:** a table copy cloned as an "uncropped reference" (cloning itself works fine for cells/headers) suddenly renders across the whole old extent with `clipsContent=false` — the screenshot tool returns an `original_width` matching no sensible number in the current structure (the screenshot's aspect ratio is truly wider than what the preview shows). A direct check of `row.width` reveals the old number, while `row.children.reduce((s,c)=>s+c.width,0)` gives the right (small) sum.
**Pattern:** after ANY deletion/narrowing of children in a FIXED-sizing row (the header ROW and every data ROW) — explicitly `row.resize(row.children.reduce((s,c)=>s+c.width,0), row.height)`. Do this even when the children's width sum has long looked right visually (with a clipping parent the bug is invisible) — the "ghost" surfaces only when the parent is unclipped (`clipsContent=false`) or the parent container expands to full width (the typical case — building an uncropped full-width reference).
```js
// after resizing/removing children in every ROW (header + all data rows)
for (const row of tableFrame.children) {
  const sum = row.children.reduce((s, c) => s + c.width, 0);
  row.resize(sum, row.height); // without this row.width keeps the old value, hidden by the clip for now
}
```

### table-header-resize-silently-reverts-row-cells-keep-it

**Principle:** In a table with separate `table header` / `table cell` INSTANCE rows (not a single grid structure), a `.resize(w, h)` call on a HEADER cell can be confirmed by the call itself (the `return` value shows the new width) and yet revert to the original width by the NEXT `use_figma` call — while `table cell` instances in the SAME data rows, changed in the same script, keep the new width stably. Both types are instances of the same remote `COMPONENT_SET`; the exact cause of the asymmetry (why the header variants revert) is not established.
**Symptom:** after a column resize the screenshot shows mismatched header↔row width (the header text truncates with an ellipsis, or the data column is wider/narrower than the header), although the previous `use_figma` call returned `w: <expected>` for ALL affected nodes, header included.
**Pattern:** don't trust the resize call's `return` as proof of persistence — for `table header` instances ALWAYS do a separate read-only `use_figma` AFTERWARDS (in the next call, not the same script) and compare the actual `width` of the header vs the corresponding row cells across all rows before treating the column as aligned. If a revert is found — just set the width again (the re-set holds on the second attempt in practice).
```js
// Call N: resize + confirmation in return
header.resize(260, header.height);
return { w: header.width }; // shows 260 — but that is NOT a guarantee of persistence

// Call N+1 (next, separate): mandatory re-check
const h = await figma.getNodeByIdAsync(headerId);
const r = await figma.getNodeByIdAsync(rowCellId);
if (h.width !== r.width) { h.resize(r.width, h.height); } // re-set on mismatch
```

### unclip-clipped-table-clone-for-fullwidth-uncropped-reference

**Principle:** To assemble an "uncropped full-width reference" of a table that in its real form clips to the viewport — clone not the clip-container wrapper but the inner table frame itself (the VERTICAL frame whose rows are wider than it), then on the clone: `clipsContent=false` + `counterAxisSizingMode='FIXED'` + `resize(fullRowWidth, h)` (width = the rows' own width, e.g. 2328) + hide the scrollbar-layout child (`visible=false` — there is no scroll in full width). The clone's bounding box MUST become = the content width via `resize`, otherwise with `clipsContent=false` the rows visibly stick out but `node.width` stays viewport-narrow, and the section / neighbour is sized by the wrong width.
**Symptom:** a table clone with `clipsContent=false` shows the full content, but `node.width` = 1152 (viewport) → the section under it sizes narrow; the content's right edge crosses the section boundary.
**Pattern:** rows inside the table frame are usually `FIXED width=fullWidth` (assembly legacy, see `fixed-sizing-row-frame-does-not-shrink-after-child-deletion`); the table frame itself is often `counterAxisSizingMode=FIXED` at viewport width + `clipsContent=true`. The clip on the clone comes off easily (the wrapper parent isn't in the clone), after which `resize(clone, fullWidth)` shows the rows in full.

### comparison-tables-build-row-major-not-column-major

**Principle:** Build a comparison table (label | value | value) in Figma **row by row**, mirroring the DOM row, not column by column. In a column-major structure (`Column > [header, cells]`) the heights of cells in one logical row live in different tree branches and don't synchronise: a text wrap in the third column doesn't raise the height of the first two, rows drift apart, and the "fix" turns into manual height setting. Row-major (`Row > [cell, cell, cell]`) gives synchronisation for free — like `align-items: stretch` in flex.
**Pattern:** row = HORIZONTAL auto-layout; build the cells with HUG height, then `h = Math.max(...cells.map(c => c.height))`, pin the row height and switch the cells to `layoutSizingVertical = 'FILL'`. If the gap is needed not between all columns (the typical case: `me2` only before the last one), group the adjacent columns into a nested HORIZONTAL with `itemSpacing: 0` — nesting a group is more honest than inserting an empty spacer frame.
```js
const h = Math.max(...cells.map(c => c.height));
row.counterAxisSizingMode = 'FIXED';
row.resize(row.width, h);
for (const c of cells) c.layoutSizingVertical = 'FILL';
```

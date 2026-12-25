---
name: figma-plugin-api-rules/layout-conversion-recipes
description: Read when converting a plain-frame screen or bottom sheet to auto-layout, or hugging a card — full recipes for layout-and-geometry.md §9.
---

# layout-conversion-recipes — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### plain-frame-screen-to-autolayout-conversion-recipe


**Principle:** Old (pre-auto-layout) mobile screens are usually built on the same scheme: the screen's root `NONE` frame holds 3–4 top-level children (header / content list / pinned banner / footer) placed by hand via `x`/`y` + legacy `constraints` (`STRETCH` for stretching ones, `MIN`/`MAX` for pinned). Inside the list content the cards/bubbles are also on absolute `x`/`y` with constraints imitating left/right or other alignment. A full conversion of such a screen to auto layout is not a point edit of each node but a three-part rebuild:
1. **Header/footer** stay essentially as they are (usually a READY auto-layout instance/frame) — they just get `layoutSizingHorizontal='FILL'`, `layoutSizingVertical='HUG'` as children of the future root.
2. **The content list** (cards/messages) — wrapped in a new VERTICAL auto-layout, each item in a HORIZONTAL row wrapper for left/right alignment (see `autolayout-per-item-alignment-needs-row-wrapper-not-layoutalign` in `layout-composition-patterns.md`); the list itself `primaryAxisSizingMode: 'AUTO'` (HUG height — the content count/length varies; this is a LEGITIMATE case for hug).
3. **A new "body" wrapper** (VERTICAL, `clipsContent: true`, `layoutSizingVertical: 'FILL'` as a child of the future root) — holds the list inside as an ordinary flow child (top-anchored), and any banner/alert pinned over the content as a `layoutPositioning: 'ABSOLUTE'` child of the same wrapper (see `absolute-positioned-child-cannot-fill-use-constraints-for-pinned-overlay` in `layout-constraints-and-absolute.md`).
4. **The screen root** — `layoutMode: 'VERTICAL'`, but **`primaryAxisSizingMode: 'FIXED'`, not `'AUTO'`** — a screen viewport (device mockup) must not collapse when there's little content; the body takes via FILL whatever remains after the fixed header + footer, and the arithmetic converges by itself (`root.height = header.height + body.height + footer.height`) if the body is seeded with a start size = the old plain frame's old height BEFORE enabling layoutMode on the root (see `enabling-layoutmode-on-populated-frame-hug-shrinks-despite-later-fixed-mode` in `layout-fixed-ancestors-and-height.md` — the same principle, here used AS AN ADVANTAGE: a correctly computed body seed size spares a repeat `resize` afterwards).

**Execution order (bottom-up — each step lays the ground for the next):**
```
1. Hug the content leaves (card/bubble) — fix the cascade inside them first
   (see hug-card-with-fill-header-needs-full-chain-flip-to-hug), check a screenshot.
2. Wrap each item in a row wrapper, assemble the VERTICAL auto-layout list,
   HUG height. Check a screenshot — the list should "shrink" to the real
   content (much shorter than the old fake NONE frame — expected, not a bug).
3. Create the "body" wrapper, move the list inside (FILL width, HUG height,
   layoutPositioning=AUTO), move the pinned banner inside (ABSOLUTE +
   constraints). Check a screenshot in isolation.
4. On the root: reorder the children into the right top-to-bottom order (insertChild
   AFTER moving the nested nodes — their removal from the root changes the indices),
   ONLY THEN enable layoutMode. FIXED sizing, an explicit resize() at the end
   as a safety net. Check a screenshot of the whole screen — compare the composition
   with the original "before" screenshot.
```
**Symptom if the order is skipped (enabling root.layoutMode at once without preparing the body):** the root either collapses to the sum of the children's "raw" current sizes (which at that moment are not yet FILL/HUG — just their old fixed values), or (if not all children are in place yet) gives a wrong stack order requiring a second `insertChild` pass.

### hug-card-with-fill-header-needs-full-chain-flip-to-hug


**Principle:** Extends `fill-child-inside-hugging-parent-collapses-subtree-to-widest-hugging-sibling` (`layout-hug-fill-collapse.md`) for a specific frequent case — a card/bubble where ALL direct and indirect descendants were historically `FILL` (because the card was once `FIXED` width, and `FILL` up to a fixed ancestor worked harmlessly). Converting such a card to `HUG` **is not solved pointwise** ("set HUG only on the card") — if there are several independent FILL chains inside (e.g. "header: avatar + name + timestamp + menu" AND "message text" as two direct children of the card), the card must hug to the **wider** of them, and for that EACH chain must have its own intrinsic (non-FILL) anchor at the deepest meaningful level (usually a TEXT node with real content: name, timestamp, message text), and EVERY intermediate frame on the way up must be flipped from `FILL`+`FIXED` to `HUG`+`AUTO` (the child's `layoutSizingHorizontal` AND its own `primary`/`counterAxisSizingMode` on the same axis — these are two DIFFERENT properties on one node; don't confuse them, see rule 12b in `figma-use`).
**Symptom:** after a pointwise `card.counterAxisSizingMode='AUTO'` — the card's width drops sharply (many times below expected) and the HEIGHT explodes (hundreds of px instead of tens) — because the only surviving "anchor" for the whole card is the smallest FIXED element (a 20–40 px icon), and the text, given that tiny `FILL` width, wraps onto many lines.
**Pattern:** find ALL direct children of the collapsed card (usually 2: "header" + "content"/text) — if both are currently `FILL`, the card has no valid anchor for either. For each such chain, bottom-up: (1) the TEXT leaf → `layoutSizingHorizontal='HUG'` (valid for TEXT children of auto-layout — rule 12 in `figma-use`); (2) each intermediate frame on the way up → `layoutSizingHorizontal='HUG'` (as someone's child) **and** its own `primaryAxisSizingMode`/`counterAxisSizingMode` on ITS width axis → `'AUTO'` (as a container for its children) — both edits on the same node; the order between them doesn't matter, but both are mandatory. Fixed-size elements along the way (an avatar circle, icons) — don't touch; they stay `FIXED` anchors inside their branch. After the flip Figma itself picks the wider of the ready HUG branches as the card's width — no need to compare/compute by hand.
**Limitation of the method:** if in the original CSS/code the "wide" branch uses `justify-content: space-between` (i.e. it REALLY stretches to the card's full width when the card is wider than its natural content, pressing something to the far edge) — the HUG-flipped branch in Figma won't reproduce that: it stays at its intrinsic width even if the card became wider because of ANOTHER (wider) branch. For cards where this situation is realistic (not only theoretical) — either accept this visual approximation (won't stretch), or (harder) build an extra HORIZONTAL wrapper by hand with a `space-between`-like spacer.
```js
async function loadFonts(t) { for (const s of t.getStyledTextSegments(['fontName'])) await figma.loadFontAsync(s.fontName); }
// bottom-up: TEXT leaves → every intermediate frame
await loadFonts(nameText); nameText.layoutSizingHorizontal = 'HUG';
nameColumn.counterAxisSizingMode = 'AUTO';       // its own width axis (VERTICAL layout → counter=horizontal)
nameColumn.layoutSizingHorizontal = 'HUG';       // as someone's child
headerRow.primaryAxisSizingMode = 'AUTO';        // its own width axis (HORIZONTAL layout → primary=horizontal)
headerRow.layoutSizingHorizontal = 'HUG';
```

### bottom-sheet-shell-plain-frame-to-autolayout-recipe


**Principle:** Extends `plain-frame-screen-to-autolayout-conversion-recipe` for the second common type of old plain frames in such files — a bottom sheet over a screen (the sheet box → the sheet header/the title-row wrapper (title + close) → `content` (form fields) → the bottom panel (hint text + 2 buttons)). Unlike a chat screen, here the **inner content (`fields`, `button layout`) is usually already on auto layout** (the donor was built right) — only the "shell" is broken: the sheet box/the sheet header/the title-row wrapper/`content`/the bottom panel are all `NONE`, and `content` holds a hard-coded HEIGHT (e.g. 566 px) that has gone years without being recomputed for the specific field set of the specific sheet — this old bug is described separately in `bottom-sheet-fixed-backdrop-children-fixed-height-not-hug-after-list-edit` (`layout-fixed-ancestors-and-height.md`) (there an EXISTING auto layout with a stale FIXED mode was fixed); here the same root, but the shell was never auto layout in the first place.
**Symptom:** `content.height` (566 and similar round numbers) is far larger than the sum of the real content inside (`fields.height` + vertical paddings) — on the screenshot tens to hundreds of px of empty white space hang under the last form field before the bottom panel. Additionally: `button layout` often has its own `padding: 16` on ALL sides, and the bottom panel (after conversion to auto layout) must NOT re-apply the same 16 px horizontally — otherwise the buttons get doubly squeezed relative to an already-correct button-row width.
**Pattern (bottom-up, identical for all sheet nodes with this skeleton — the donor is the same):**
```js
// layuot (title-row wrapper) — NONE, the single child Frame*816 at x=16,y=16 → padding 16 on all sides
layuot.layoutMode = 'VERTICAL';
layuot.paddingTop = 16; layuot.paddingRight = 16; layuot.paddingBottom = 16; layuot.paddingLeft = 16;
layuot.primaryAxisSizingMode = 'AUTO';   // hug — recomputes to the original 56 (24 content + 16+16)
layuot.counterAxisSizingMode = 'FIXED';

// content — NONE, oversized FIXED (e.g. 566) → hug to the real fields
content.layoutMode = 'VERTICAL';
content.paddingTop = 16; content.paddingRight = 16; content.paddingBottom = 16; content.paddingLeft = 16;
content.primaryAxisSizingMode = 'AUTO'; // collapses sharply to the real content — EXPECTED, not a bug
content.counterAxisSizingMode = 'FIXED';

// bottom-panel — NONE; move the horizontal inset HERE, remove the duplicate on button-layout
bottomPanel.layoutMode = 'VERTICAL';
bottomPanel.paddingTop = 18; bottomPanel.paddingRight = 16; bottomPanel.paddingBottom = 0; bottomPanel.paddingLeft = 16;
bottomPanel.itemSpacing = 18;
bottomPanel.primaryAxisSizingMode = 'AUTO';
bottomPanel.counterAxisSizingMode = 'FIXED';
buttonLayout.paddingLeft = 0; buttonLayout.paddingRight = 0; // was 16/16 — bottomPanel provides them now

// sheet-box — NONE, FIXED (e.g. 754) → hug to hat + content + bottom-panel
sheetBox.layoutMode = 'VERTICAL';
sheetBox.primaryAxisSizingMode = 'AUTO';
sheetBox.counterAxisSizingMode = 'FIXED';
[hat, content, bottomPanel].forEach(n => { n.layoutSizingHorizontal = 'FILL'; n.layoutSizingVertical = 'HUG'; });

// root/overlay — a FIXED viewport (not hug!), sheet-box pressed to the bottom via primaryAxisAlignItems
root.layoutMode = 'VERTICAL';
root.primaryAxisAlignItems = 'MAX'; // the single (or the only "non-flow") child goes to the bottom
root.primaryAxisSizingMode = 'FIXED';
root.counterAxisSizingMode = 'FIXED';
root.resize(390, 844); // safety net
sheetBox.layoutSizingHorizontal = 'FILL'; sheetBox.layoutSizingVertical = 'HUG';
```
**When the screen under the sheet is NOT an empty backdrop but real content** (e.g. a sheet over an open chat; the sheet overlay full-screen; the root already holds nav/body/footer in normal flow) — the sheet overlay doesn't become the root itself but is added to the already three-part root as `layoutPositioning: 'ABSOLUTE'` + `constraints: {horizontal:'STRETCH', vertical:'STRETCH'}` (stretches over the whole screen, not just one axis — unlike the bottom pinned banner from `absolute-positioned-child-cannot-fill-use-constraints-for-pinned-overlay`, here BOTH axes need STRETCH), `x=0, y=0`. Inside, the sheet overlay itself is the same recursion of the recipe above (`layoutMode: 'VERTICAL', primaryAxisAlignItems: 'MAX'`, `resize` to the root's full height).
**Visible side effect (not a bug; expected and worth telling the user):** since `content`/the sheet box now hug honestly, the sheet becomes visually SHORTER and sits LOWER on the screen than with the hard-coded oversized height — that is the point of the fix (height = real content), but on the screenshot it's a noticeable composition change, not just an "under the hood" refactor.

### hug-card-collapses-when-only-anchor-is-narrower-than-content-keep-fixed


**Principle:** Extends `hug-card-with-fill-header-needs-full-chain-flip-to-hug` — "a frozen FIXED anchor saves the card from collapse" works ONLY when that anchor is wide enough (wider than the real content of the other FILL branches). If the card holds several direct/nested FILL children WITHOUT their own HUG anchor (ordinary TEXT labels/values not converted to HUG) and the ONE and only real FIXED anchor is NARROWER than the content needs (e.g. a narrow 132 px `File row` inside a card that has a comment paragraph designed for 256 px), an attempt to hug the outer container (`counterAxisSizingMode: 'AUTO'`) doesn't keep the old width (unlike the file-block case) but **collapses the whole card to the width of that narrow anchor** — Figma uses the single real FIXED descendant as the base for the hug computation regardless of it being the narrowest, not the widest, element of the tree.
**Symptom:** after `card.counterAxisSizingMode = 'AUTO'` the card narrows sharply (e.g. 280→156 px) and the height explodes (376→484 px) — the classic symptom of text wrapping into a too-narrow column, the same pattern as "a pointwise `card.counterAxisSizingMode='AUTO'` without preparing the anchors" from the parent rule, but here the trap is subtler: locally it SEEMS there is an anchor (a real FIXED descendant exists; the tree resembles an already-working file-block case), but its geometry doesn't match the content.
**Pattern:** if the card has NO reliable wide FIXED/HUG anchor (all text labels/values remain FILL; the only FIXED element is clearly narrower than the expected card width) — don't try to hug this node at all. Roll back / keep it in explicit `FIXED` mode (`counterAxisSizingMode: 'FIXED'`, `resize` to the original width) and place it in the row wrapper with `layoutSizingHorizontal: 'FIXED'`, not `'HUG'` — this is not a compromise but the correct solution: content with a wrapping paragraph (a comment, a rejection reason, etc.) must keep a FIXED width so that line wrapping works predictably (see `plain-frame-screen-to-autolayout-conversion-recipe` above — HUG only where the width is really needed).
```js
// rollback after a failed hug attempt — card reliably returns to its original size
card.resize(256, card.height);            // the inner content frame first
outer.counterAxisSizingMode = 'FIXED';
outer.resize(280, 0);                      // collapse trick to recompute the height
outer.primaryAxisSizingMode = 'AUTO';      // the height keeps hugging (varies; that's fine)
// layoutSizingHorizontal on outer returns to 'FIXED' by itself —
// a linked property; no need to set it separately after counterAxisSizingMode='FIXED'
```
**Side observation:** `layoutSizingHorizontal` and `counterAxisSizingMode` / `primaryAxisSizingMode` are linked properties in one direction: explicitly setting `counterAxisSizingMode = 'FIXED'` on a node automatically switches its own `layoutSizingHorizontal` to `'FIXED'` even if it was `'HUG'` before — no separate call is needed to roll back the second property.

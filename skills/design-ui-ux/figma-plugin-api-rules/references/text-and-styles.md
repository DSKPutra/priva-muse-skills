---
name: figma-plugin-api-rules/text-and-styles
description: Read when working with TEXT nodes — fonts and font loading, loadFontAsync, textStyleId, figma.mixed, letterSpacing, truncation, measuring text width, stale width/height of fresh text in the sandbox, applying created text styles
---

# text-and-styles — use_figma rules

## Fonts: loading, missing families, proprietary fonts

### Bind DS styles; a sandbox-absent font cannot be rescued by binding
Apply DS text styles by binding, never by installing fonts (loading a font before writing is still required — below). But when a licensed font is absent from the MCP sandbox, `loadFontAsync`, `setTextStyleIdAsync`, AND `setBoundVariable('fontFamily', …)` all fail. The cause is structural: a server-side tool sees only fonts uploaded to Figma's servers, so a family added on the machine through Figma's font helper is invisible here however well it renders in the desktop UI, while a family uploaded to the organization or team is visible. Symptom: repeated font-load errors on one family; `figma.listAvailableFontsAsync` omits it although existing TEXT nodes use it.

Two answers, in order. **(1) Name the real fix:** ask whether it can be uploaded to the org/team — fixes every later session, costs nothing at runtime. Conditions: org/team admin, Organization/Enterprise plans, `.TTF`/`.OTF` only (foundry-hosted e.g. Adobe Fonts is out). **(2) Only if refused/unavailable:** author in **Inter** matched to DS sizes/weights/line-heights, say the font was substituted, hand the restyle back (select-all in desktop, apply real styles). Don't retry loads: probe once and branch; absent from the list means absent in every style, and each attempt counts against the daily `use_figma` limit.

```js
const fonts = await figma.listAvailableFontsAsync();
const has = fonts.some(f => f.fontName.family === 'Gilroy');
if (!has) { /* author in Inter to spec, hand restyle to user — do NOT try loadFontAsync */ }
```

### Proprietary fonts (Adobe Fonts, Myriad Pro)
Unavailable via the Plugin API though visible in the UI and used in existing TEXT nodes: `listAvailableFontsAsync` omits them, `createText` + `setFontName({family:'Myriad Pro',…})` fails, even `node.characters = '…'` on an existing node fails (implicit `loadFontAsync`). Existing nodes keep rendering (reference preserved); `node.clone()` preserves the font. New text: clone-based creation (edit other properties, don't rewrite characters under an unloaded font), fallback Inter with documented mismatch, or manual UI fix. No org-upload escape — a foundry-hosted font isn't yours to upload, so don't offer it.

### Load every font actually used before mutating
Before mutating `characters` on cross-instance text, load ALL fonts used — DS components use different families in different nodes; discover a node's fonts via `getStyledTextSegments(['fontName'])` and `loadFontAsync` per segment. Otherwise: `Cannot write to node with unloaded font …` on an instance override. Preflight a pool of likely fonts (optional ones in try/catch) before any `characters`/`setProperties`; the script is atomic, so a font-load failure cancels everything — rerun whole.

```js
await figma.loadFontAsync({ family: 'Inter', style: 'Regular' }); // + Medium, Semi Bold, …
try { await figma.loadFontAsync({ family: 'JetBrains Mono', style: 'Regular' }); } catch (e) {}
try { await figma.loadFontAsync({ family: 'Lora', style: 'Regular' }); } catch (e) {}
for (const seg of textNode.getStyledTextSegments(['fontName'])) await figma.loadFontAsync(seg.fontName);
// only after this — the characters mutation
```

### `setTextStyleIdAsync` swaps the font mid-call — load both fonts first
Loading is required even when binding a style, not loading one. `setTextStyleIdAsync` swaps the node's font to the style's font while applying it, so any write after that call (e.g. clearing `textDecoration`) fails with `Cannot write to node with unloaded font "JetBrains Mono Medium"` if the target font was never loaded. Load the node's current font, then the style's target font, before the style-id write.

```js
await figma.loadFontAsync(node.fontName);
await figma.loadFontAsync({family: 'JetBrains Mono', style: 'Medium'});
await node.setTextStyleIdAsync(styleId);
node.textDecoration = 'NONE'; // safe — new font already loaded
```

### `node.fontName` is `figma.mixed` on multi-font text
With more than one font in a node, `node.fontName` reads back as `figma.mixed`, not a descriptor — passing it to `loadFontAsync` throws `Error: in loadFontAsync: Cannot unwrap symbol`, naming neither font nor `figma.mixed`. The same cause in a read-only dump reads `TypeError: cannot convert symbol to string` when a helper concatenates `fontName`, `fills`, `cornerRadius` or `letterSpacing` while the value is `figma.mixed`. Test `=== figma.mixed` before loading or printing any of them; walk the real per-run fonts:

```js
for (const seg of node.getStyledTextSegments(['fontName'])) await figma.loadFontAsync(seg.fontName);
```

### Apple system fonts are `SF Pro` in the sandbox
They arrive as families `SF Pro`, `SF Pro Rounded`, `SF Compact`, `SF Compact Rounded`, with styles such as `Regular`, `Medium`, `Semibold`, `Bold` and `Condensed`/`Expanded` variants inside the same family. There are no `SF Pro Display`/`SF Pro Text` families — a spec in those names fails on every style (`Cannot write to node with unloaded font "SF Pro Display Semibold"` while `SF Pro Semibold` loads). Probe once with `listAvailableFontsAsync`, branch on `family === 'SF Pro'`; optical size Display/Text is not a separate family here.

### Missing unicode glyphs render empty
Custom UI fonts often don't cover the Unicode Miscellaneous Symbols block (e.g. U+2665 `♥`) even when Arrows/basic Latin are covered: `loadFontAsync` and writing `.characters` pass, but the glyph renders literally empty (not a missing-glyph box). Screenshot shows an empty tile while `.characters`/`codePointAt` are correct. Don't change the code point — switch that node's `fontName` to a broad-coverage system font (Inter usually covers the symbol blocks), leaving the rest on the original font. Check symbols used as icons (↗/♥/★) glyph by glyph by screenshot; one rendering doesn't guarantee the rest of the block.

## Applying text styles

### Any typographic override after `textStyleId` detaches it
Setting ANY typographic property (`letterSpacing`, `fontSize`, `textCase`, probably `fontName`, `lineHeight`) after assigning `textStyleId` silently resets it to `''`. The node still looks roughly right, so only an explicit `node.textStyleId !== ''` check catches it. Assign `textStyleId` LAST of the typographic properties, or don't touch typography after binding. `fills` is a separate system and can change after without detaching (checked: red/grey caption overrides kept the binding).

```js
label.textCase = 'ORIGINAL'; label.characters = 'Account';
label.textStyleId = 'S:abc...'; // nothing typographic after this line
label.fills = [boundColorPaint]; // OK — fills don't detach
```

### A created style does not apply by value match — bind by id
`figma.createTextStyle()` and a node set to the same `fontName`/`fontSize`/`lineHeight` are unrelated; Figma never matches by value. A file can carry a full type ramp with zero nodes using it and nothing reports that — every text renders as specified, only `textStyleId === ''` on every node tells. The text helper takes a style id and applies `await node.setTextStyleIdAsync(id)`; read back `styled/total` at the end. Retrofit an unstyled screen by matching each node's `fontSize + fontName.style` to a style, binding, and re-counting.

```js
const styles = await figma.getLocalTextStylesAsync();
const S = name => { const s = styles.find(x => x.name === name); if (!s) throw new Error('no text style ' + name); return s.id; };
const T = async (chars, styleName, fillVar) => {
  const t = figma.createText(); t.characters = chars;
  t.fills = [figma.variables.setBoundVariableForPaint({ type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', fillVar)];
  await t.setTextStyleIdAsync(S(styleName)); // the binding — not fontName/fontSize
  return t;
};
const texts = root.findAllWithCriteria({ types: ['TEXT'] });
return { styled: texts.filter(t => t.textStyleId).length, total: texts.length,
         unstyled: texts.filter(t => !t.textStyleId).map(t => t.id) };
```

### Remote DS styles are mode-responsive — apply the plain token
A DS library's remote text styles often bind `fontSize` to a float variable with Desktop/Mobile modes: one plain token (e.g. `text-3xl`) resolves differently by the frame's active mode — same `setTextStyleIdAsync(style.id)` gives 32px on desktop, 24px on mobile. Separate `Desktop/text-3xl`/`Mobile/text-3xl` variants are non-responsive pins; if frames already carry the right mode (e.g. cloned from onboarding), the plain token gives both breakpoints automatically. If a frame has NO explicit mode, the plain style resolves to the default mode (may give desktop size on mobile) — check `node.fontSize` after applying, on both frames; identical values mean a frame lacks the mode.

Get keys via `search_design_system(includeStyles:true)` (name + key + Desktop/Mobile variants), or copy `node.textStyleId` from a node already using the style (already imported, no key needed). `const s = await figma.importStyleByKeyAsync(key); await node.setTextStyleIdAsync(s.id);` overrides family/size/weight/lineHeight/letterSpacing, not fill — keep colour as a separate variable binding. Load the style's font before applying.

### Fixing the master cascades to live instances, not detached copies
`setTextStyleIdAsync` on a master component (or CS variant) TEXT node propagates to all nested live INSTANCE copies with no local override on that property (see `component-cascade-instance-vs-manual-clone-inheritance-divergence` in `instances.md`). `detachInstance`-ed copies (independent FRAMEs) do not receive it and need an explicit fix each. Before fixing "the same mistake in N places", check each `node.type` (or instance id `I<parent>;<base>` — base matching master = live). Fix only the master, then re-check a random nested copy's `node.textStyleId` — don't assume the cascade worked.

```js
const nestedCopy = await figma.getNodeByIdAsync('I<parentInstanceId>;<masterTextNodeId>');
return { styleId: nestedCopy.textStyleId }; // must match master's new style unaided
```

## Finding and rebinding text inside components

### `findOne` TEXT may hit a hidden sibling, or leave a visible duplicate
A component with several TEXT children (e.g. `Title`+`Subtitle` in a `Hint`/card instance) may keep one `visible=false` as an unused slot. `instance.findOne(n => n.type === 'TEXT')` returns the first in traversal order, not necessarily visible; mutating the hidden node succeeds, nothing changes visually, and the screenshot still shows the old text. Filter explicitly:

```js
const realText = instance.findAll(n => n.type === 'TEXT' && n.visible === true)[0];
```

The reverse: a multi-line component (list item "name + address", both layers named e.g. `Field label`) may have BOTH text nodes visible. `findOne` overrides only the first; the second keeps the master's default placeholder ("Label"/"Title"), easily mistaken for a designed sub-label. Find ALL TEXT children in the target text frame, set the first, and `visible = false` on the rest — don't `.remove()` instance children (see `instance-child-remove-not-allowed` in `instances.md`).

```js
const textFrame = menuItem.findOne(n => n.name === 'text' && n.type === 'FRAME');
const textNodes = textFrame.children.filter(c => c.type === 'TEXT');
for (let i = 1; i < textNodes.length; i++) textNodes[i].visible = false;
```

### Mixed-segment fills are invisible to node-level `fills`
On a TEXT node with per-segment styling, `node.fills` returns `figma.mixed`, not an array — a bulk script guarding with `Array.isArray(node.fills)` silently skips such nodes. Also `getStyledTextSegments(['boundVariables'])` does NOT return the per-segment colour binding in `segment.boundVariables.fills`; the real binding is `segment.fills[i].boundVariables.color.id` on the Paint object (segment `boundVariables` covers typography like fontFamily, not colour). Together, a bulk variable rebind without a separate mixed-TEXT path leaves those nodes unchecked and unconverted while reporting 0 errors — even a verification pass using the same guard is blind. Symptom: an inline-emphasis word/digit stays on the old library/token (invisible or wrong colour on the new background), found only visually.

Pattern: separate TEXT pass — `getStyledTextSegments(['fills'])`, compare `s.fills[0]?.boundVariables?.color?.id` for remote/differing bindings, process each segment paint via `setBoundVariableForPaint`. If the user asks to "split into layers", record that case (moving the space at the split boundary) in your per-project notes file.

### CENTER on a FILL-width text drifts with string length
A TEXT node in an auto-layout parent with `layoutSizingHorizontal='FILL'` and `textAlignHorizontal='CENTER'` renders with a left inset depending on string length (shorter → larger inset), even when the neighbouring column is `LEFT` with identical paddings/cell width. It reads as columns desyncing although header/row `cell.width` match. Diagnose by reading `textAlignHorizontal` on the suspicious column; if `CENTER`+`FILL` beside a `LEFT` column, set it `LEFT` for consistency rather than adjusting cell widths.

## Truncation and wrapping

- `textTruncation` accepts `'ENDING'`, not `'ENDING_ELLIPSIS'` (validation: `Expected 'DISABLED' | 'ENDING'`). Single-line truncation: fixed width via `resize`, `textAutoResize = 'TRUNCATE'`, `textTruncation = 'ENDING'`.
- A TEXT node in an instance with `layoutSizingHorizontal='FILL'` and `textAutoResize='HEIGHT'` does NOT ellipsis-truncate when the parent narrows — it wraps to 2+ lines and inflates row height. The master may default `textTruncation:'DISABLED'` even in a clearly single-line design; override at instance level (allowed on a sublayer — see `textstyleid-mutable-on-instance-sublayer` in `instances.md`), in this mandatory order: save the single-line height, `FIXED` + `resize` to it, `textAutoResize='TRUNCATE'` (only settable while `FIXED`), `textTruncation='ENDING'`, then return `layoutSizingHorizontal='FILL'` for width only, height staying pinned.

```js
const singleLineHeight = usernameText.height;
usernameText.layoutSizingHorizontal = 'FIXED';
usernameText.resize(usernameText.width, singleLineHeight);
usernameText.textAutoResize = 'TRUNCATE';
usernameText.textTruncation = 'ENDING';
usernameText.layoutSizingHorizontal = 'FILL';
```

- Truncation is a render property (`textTruncation:'ENDING'` + `maxLines:1`); `.characters` still carries the whole string, so structural walks, ledger/spec comparisons and property diffs all pass on a heading rendering as "Start of the lin…". Frequent on modal/card headings given a longer string than the donor (box 342px in a 426px modal; 20px Semi Bold fits ~26 characters). Read `textTruncation` and `maxLines` alongside `characters` wherever a string may have lengthened, or look at the render. To lift: load segment fonts, `textTruncation='DISABLED'; maxLines=null` (wraps; HUG heights recompute; both overridable on an instance sublayer). Caution: if the node was set up with the `TRUNCATE` recipe above, also return `textAutoResize` to `'HEIGHT'` (or the original mode), else it stays pinned in `TRUNCATE` sizing.

## Measuring text: stale metrics and imposed widths

### Fresh text metrics are stale in the sandbox
A freshly created TEXT node's `width`/`height`/`absoluteRenderBounds` don't recompute after `fontName`, `fontSize`, `lineHeight` or `setTextStyleIdAsync` in the creating call — they stay at default-font metrics (Inter 12: five-letter word ≈37×15 at any size). No nudge fixes it: write order, toggling `textAutoResize`, re-assigning `characters`, binding, or appending to auto-layout (HUG parent hugs the stale size). Later calls mostly report real metrics; some stay stale indefinitely. Render is right, numbers lie — 34px title reads `h:15`, centring by `t.width` lands off-centre, tap-zone/overflow checks pass or fail for no visible reason. Don't abandon numeric checks: only TEXT metrics, only until recomputed.

Never derive position or size from `text.width`/`height` in the call that created or restyled the text. Centre with auto-layout alignment (`counterAxisAlignItems`/`primaryAxisAlignItems`) or constraints, give text a `FIXED` width from the design rather than a measurement, verify geometry by `get_screenshot`. In a numeric audit, `h ≈ 15` on a node whose `fontSize` isn't 12 means stale — re-read in a later call before filing a finding.

### Imposed width is not natural width — measure by toggling
On a parent-stretched node (`textAutoResize='HEIGHT'`, width = cell minus paddings), `node.width` is the imposed width, so "does it fit" always answers yes; a real wrap shows only as height being a multiple of line height, or on a screenshot. Column checks can report Δ=0 while headers clip and values wrap. Measure natural width by toggling mode and restoring; column need = `max(natural over header and all rows, badge instance widths) + paddings`.

```js
async function natural(t) {
  for (const seg of t.getStyledTextSegments(['fontName'])) await figma.loadFontAsync(seg.fontName);
  const mode = t.textAutoResize, w = t.width;
  if (mode === 'WIDTH_AND_HEIGHT') return Math.ceil(t.width);
  t.textAutoResize = 'WIDTH_AND_HEIGHT';
  const nat = Math.ceil(t.width);
  t.textAutoResize = mode;
  t.resize(w, t.height); // restore imposed width
  return nat;
}
```

Two related traps:
- Toggling `layoutSizingHorizontal` to `'HUG'` to measure, then back: back to `'FILL'` is safe (recomputed from parent), but back to `'FIXED'` pins the just-measured hug width as the new FIXED value, silently leaving the node narrower/wider than before. If originally `FIXED`, save the numeric width first and `resize(savedWidth, height)` after measuring.
- Retexting a clone with `textAutoResize:'NONE'` does not recompute the box: new `.characters` keeps the donor's width, so longer text wraps over neighbours and shorter leaves an empty tail (`node.width` after writing equals the donor's — the tell). Measure via temporary `'WIDTH_AND_HEIGHT'`, read width/height, switch back to `'NONE'` and `resize` to the measured values; recompute neighbours positioned from the old width.

### Hug text collapses a trailing space, keeps a leading one
On `textAutoResize:'WIDTH_AND_HEIGHT'`, a space as the LAST character isn't included in measured width (collapses to zero); a space as the FIRST is preserved — confirmed empirically, not documented. When splitting inline-emphasis text into neighbouring TEXT children in a HORIZONTAL auto-layout with `itemSpacing:0`, move the inter-style space to the first character of the NEXT piece, not the previous piece's tail — otherwise words stick together ("function«Replace»") although `.characters` and `x`/`width` look right. A piece consisting entirely of space(s) (e.g. the middle of `"12,000" + " /" + " " + "50,000"`) risks collapsing on both sides: delete it as a node and glue its text as leading characters onto the next piece.

## Detail Files

- `~/workspace/custom-skills/figma-plugin-api-rules/references/text-and-styles-bulk-localization.md` — one-atomic-pass dictionary translation/replacement over a whole page (discovery TSV, dictionary rules, fontCache, verify walk). Open with `muse.read` before a mass text localization/replacement.
- `~/workspace/custom-skills/figma-plugin-api-rules/references/text-and-styles-html-capture.md` — html-to-figma/DOM capture artefacts: `SemiBold` with no loaded 600 weight (browser renders Bold), and `AUTO` line-height meaning "not captured". Open with `muse.read` when fixing captured mockups.

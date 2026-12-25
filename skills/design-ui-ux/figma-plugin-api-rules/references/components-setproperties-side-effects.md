# setProperties side effects and no-render props — full rules

Open when a variant switch hides/resets/retexts something, or `setProperties` writes a value the render ignores, with code.

Detail for `components-and-variants.md`; rule slugs match that document.

### multi-axis-setproperties-can-silently-hide-instance
**Principle:** `instance.setProperties({...})` with SEVERAL variant axes in one call (e.g. `{State: 'Disabled', 'Show helper in title': 'Yes'}`) can, as a side effect, set `instance.visible = false` and `instance.opacity = <0.6ish>` on the instance itself (not on a child node) — even though neither `visible` nor `opacity` was mentioned in the call. A NEIGHBOURING element may be affected too (e.g. a divider right after the instance in the same auto-layout), also without explicitly taking part in the call.
**Symptom:** a field/row that was supposed to just change its visual variant (e.g. to "Disabled") disappears from the canvas entirely — `get_screenshot` shows content starting from the NEXT field, as if the needed one didn't exist at all. The cause isn't visible in `componentProperties` (they read correctly as set), only in the instance's own `.visible`/`.opacity`.
**Pattern:** after any multi-axis `setProperties` on an existing (not just-created) instance — explicitly re-read and, if needed, forcibly restore `instance.visible = true; instance.opacity = 1;`, and the same for the immediate auto-layout neighbours (divider/spacer); don't assume a variant change doesn't touch the base SceneNode properties.
```js
const field = await figma.getNodeByIdAsync(id);
field.setProperties({ State: 'Disabled', 'Show helper in title': 'Yes' });
// ⚠️ check right after — don't trust the successful return
if (!field.visible || field.opacity < 1) {
  field.visible = true;
  field.opacity = 1;
}
// check the neighbours in the parent auto-layout too (the divider right after the field)
```

### setproperties-single-axis-swap-silently-resets-unrelated-state-axis
**Principle:** `instance.setProperties({ Type: 'Negative' })` on a button instance whose `State` was already `'Default'` before the call may, after the swap, silently return `State: 'Disabled'` — even when only ONE variant axis (`Type`) is changed, and `State` wasn't passed and "should" have stayed as is. It looks as though the variant resolver picks the closest match inside the COMPONENT_SET not strictly by the unspecified axes, but sometimes falls back to the set's default for the new Type branch.
**Symptom:** the button looks "faded"/muted after the colour/type swap — to the eye it resembles a different (lighter) shade of the same semantic colour, while it's actually a full `State=Disabled` variant, not another tone of `State=Default`.
**Pattern:** after any `setProperties` changing one axis (`Type`/`Style`/`Size`), explicitly re-read AND re-set `State` if it matters for the scene — don't assume the unspecified axes stay the same:
```js
btn.setProperties({ Type: 'Negative' });
// ⚠️ State may have silently become 'Disabled' — don't trust; re-read
if (btn.componentProperties['State'].value !== 'Default') {
  btn.setProperties({ State: 'Default' });
}
```
**Adjacent rule (don't confuse):** `variant-switch-retains-matching-property-overrides` (the core SKILL.md) — that one is about keeping a FOREIGN override value of a matching property from the previous variant; this one is about a silent RESET to the set's default on an unspecified axis. The symptom is similar (an unexpected state after the swap); the cause is the opposite.

### variant-switch-can-silently-replace-text-content-not-just-styling
**Principle:** Switching a COMPONENT_SET instance's variant via `setProperties` can replace a TEXT layer's content with the NEW variant's default, even if the real application code uses this variant axis exclusively for STYLING (a class/colour), not for content — if the master variant being switched to originally had different demo text hard-coded (e.g. a placeholder word instead of a real value) on the same named TEXT layer.
**Symptom:** after `row.setProperties({Kind: 'best'})` the `Label` text layer, which used to show real data (`"12–34"`), started showing `"Top"` — while the React code (`ChartRow.tsx`) renders `{row.label}` identically for ANY `kind` value, i.e. no such text change happens in the app at all; it's a purely Figma-side artefact: the `Kind=best` master variant was originally assembled/tested with static demo text in place of Label, and the variant switch substituted exactly that default instead of carrying the text over from the source variant.
**Pattern:** after ANY `setProperties` switch of a variant axis that per the code affects ONLY styling — explicitly re-read ALL TEXT nodes inside the instance and compare with the expected content (don't assume "since the axis is stylistic, the text won't be touched"); if they diverged — restore the needed text by hand right after the switch, in the same script, before `detachInstance` / further mutations.
```js
const labelBefore = row.findOne(n => n.name === 'Label').characters; // "12–34"
row.setProperties({ Kind: 'best' });
const labelAfter = row.findOne(n => n.name === 'Label').characters; // "Top" — unexpectedly different!
if (labelAfter !== labelBefore) {
  const label = row.findOne(n => n.name === 'Label');
  await figma.loadFontAsync(label.fontName);
  label.characters = labelBefore; // restore the real data
}
```

### variant-switch-carries-over-the-whole-state-of-the-previous-first-child
**Principle:** `setProperties({<axis>: '<another value>'})` on a component-set instance carries onto the new child node **the whole set of the previous one's overrides** matching by property key — not only boolean and text (see `variant-switch-retains-matching-property-overrides` in the core), but also **`visible`, the INSTANCE_SWAP value and the paint binding of a nested VECTOR**. If the former first child had `visible` off, the new single child arrives invisible; its label, glyph and glyph colour will be the former one's.
**Symptom:** after switching `Actions: Double → Single` the actions group is left with one button, but the button is invisible, labelled with the donor text ("Actions"), carries a foreign glyph (a filter icon instead of a plus icon) and its colour (`icon/primary` instead of `icon/inverse`). Each of the four defects shows separately and is cured separately; a property read right after the switch reports them honestly, but only if you know what to look at.
**Pattern:** after a variant switch go through a checklist of the new child's state, comparing with a reference instance of the same component on another screen: `visible` → the icons' boolean props → the text directly by the canonical recipe (not via a text prop) → the INSTANCE_SWAP value via `importComponentByKeyAsync` → recolouring the VECTOR stroke via `setBoundVariableForPaint`. **Verify by render, not by property reads.**
```js
btn.visible = true;
btn.setProperties({ 'Show icon-left#36:0': true, 'Show icon-right#36:25': false });
for (const s of label.getStyledTextSegments(['fontName'])) await figma.loadFontAsync(s.fontName);
label.characters = 'Confirm action';
const plus = await figma.importComponentByKeyAsync('<key of the reference glyph>');
iconMaster.setProperties({ 'Icon library#786:2': plus.id });
const st = vec.strokes.map(p => ({ ...p }));
st[0] = figma.variables.setBoundVariableForPaint(st[0], 'color', iconInverse);
vec.strokes = st;
```

**Adjacent — the reason the switch was made in the first place:** a hidden (`visible:false`) child in a variant that declares N buttons **breaks the neighbour's rendering**. The layout reserves the hidden one's slot (the hidden one's width + `itemSpacing`), and draws the visible button **at the hidden one's dimensions** — on screen the button is cut off at the right edge with a flat cut and the label is truncated. Property reads meanwhile show correct values (`width: 162`, label `106`, `textTruncation: DISABLED`), i.e. the defect exists only in the raster. Diagnostic sign: the width measured on the render equals the width of the **hidden** child, and the visible one's offset equals `hidden width + itemSpacing`. Cured not by an override but by switching the group to the variant with the right number of buttons.

### orphaned-component-props-no-render
**Principle:** If `setProperties` on an instance writes a value without error but the render doesn't change — the prop is orphaned: defined in `componentPropertyDefinitions` but bound to no node via `componentPropertyReferences`. The specific case below — the real text is rendered through a NESTED INSTANCE with its own prop key, not through a direct TEXT node with empty `componentPropertyReferences` (that case is `setproperties-orphaned-prop-silent-noop` below — a different mechanism under the same symptom heading).
**Symptom:** `instance.componentProperties[...].value` changes, but the text/visibility on the canvas stays the same.
**Pattern:** diagnosis: compare the target node's `componentPropertyReferences` with the prop key; workaround — call `setProperties` on the nested instance that actually renders the value (for test frames only; the proper fix is to bind or delete the orphaned prop).
```js
// Diagnosis:
const cp = instance.componentProperties;
// If cp['Amount#355:6'].value changes but the text stays — the prop is orphaned
// Find what the text inside is actually bound to:
const textNode = instance.findOne(n => n.name === 'Amount' && n.type === 'TEXT');
return textNode?.componentPropertyReferences; // {} or { characters: 'Amount#316:0' } → a different prop!

// Workaround: call setProperties directly on the nested instance that renders the text:
// Instead of instance.setProperties({ 'Amount#355:6': '500 000' }) — doesn't work
const nestedInst = testInstance.findOne(n => n.name === 'Amount' && n.type === 'INSTANCE');
const amtKey = Object.keys(nestedInst.componentProperties).find(k => k.startsWith('Amount'));
nestedInst.setProperties({ [amtKey]: '500 000' }); // works
```

### setproperties-orphaned-prop-silent-noop
**Adjacent rule (don't confuse):** `orphaned-component-props-no-render` above — that case is solved through a nested INSTANCE with its own key; this one — the target is a direct TEXT node with empty `componentPropertyReferences`; the fix differs (mutate `characters` directly, not search for a nested instance).
**Principle:** If a text component prop is orphaned (the TEXT node's `componentPropertyReferences` is empty), `setProperties` writes the value into `componentProperties` but the render doesn't change — find the real TEXT node by type/name and mutate `characters` directly.
**Symptom:** `componentProperties` shows the prop's new value, but the render shows the old text.
**Pattern:** the canonical text edit: `findOne(TEXT by name)` → `getStyledTextSegments(['fontName'])` → `loadFontAsync` per segment → `characters = value`.
```js
// ❌ setProperties silently doesn't work — the prop is orphaned
item.setProperties({ 'Title#319:0': 'Enabled' });
// item.componentProperties['Title#319:0'].value === 'Enabled', but the render shows the old text

// ✅ Find the real TEXT node and mutate characters directly
const titleNode = item.findOne(n => n.type === 'TEXT' && n.name === 'Title');
const segs = titleNode.getStyledTextSegments(['fontName']);
for (const s of segs) await figma.loadFontAsync(s.fontName);
titleNode.characters = 'Enabled';
```

### mega-component-non-text-variants-hide-nested-instance-with-own-property-key
**Principle:** In a mega-component with a `type` axis (e.g. a `table cell` with `type=Text/Status/Progress/Link/Icon/...`), top-level componentProperty keys like `Title#256:0` belong ONLY to the text/simple variants. The `Status`/`Progress`/`Link` variants (and probably other non-trivial types) render their content through a NESTED INSTANCE with its OWN set of componentProperties, under a different key: the status badge → `Text#125:3` (+ a `Type` variant for colour), the labelled progress bar → `Amount#281:3`, the text-button component (inside `type=Link`) → `Text#147:1`. Calling `outerInstance.setProperties({ 'Title#256:0': value })` on such a variant throws no error and doesn't roll the script back — the property simply doesn't exist on this instance in this variant, so a `try/catch` around `setProperties` silently swallows the mismatch, and the visible text stays the master component's default placeholder (`x%`, `Status`, `Label`).
**Symptom:** after a script that passed without a single error, the render shows the master's literal placeholders — `x%` on the progress bar, `Status` on the badge, `✳ Label ✳` on the link — instead of the passed values; structurally everything looks right (the `type` variant is correct), but the visible text matches none of the script's arguments.
**Pattern:** for every non-trivial `type` variant first read its inner structure (`variantMaster.children` recursively, with `componentProperties` on every `INSTANCE`) EXACTLY ONCE to learn the real nested component and its property key, and cache that mapping for all further cells of the same table — don't expect the text visible in a screenshot to hint by itself which property didn't work.
```js
// ❌ passes without error, but the text stays at the default "x%"/"Status"/"Label"
progressCell.setProperties({ 'Title#256:0': '68%' });
statusCell.setProperties({ 'Title#256:0': 'Enabled' });
linkCell.setProperties({ 'Title#256:0': 'f2940de4-…' });

// ✅ find the nested instance and its OWN key
const bar = progressCell.findOne(n => n.type === 'INSTANCE' && n.name === 'Progress Bar / Labeled');
bar.setProperties({ 'Amount#281:3': '68%' });

const badge = statusCell.findOne(n => n.type === 'INSTANCE' && n.name === 'Badge / Status');
badge.setProperties({ 'Text#125:3': 'Enabled', Type: 'Positive' });

const textBtn = linkCell.findOne(n => n.type === 'INSTANCE' && n.name === 'Text button');
textBtn.setProperties({ 'Text#147:1': 'f2940de4-…' });
```

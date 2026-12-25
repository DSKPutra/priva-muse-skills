---
name: figma-plugin-api-rules/instances-swap-and-overrides
description: Detail for instances.md — setProperties vs swapComponent, what swaps reset (vectors, strokeWeight, nested overrides), variant positional overrides, resetOverrides, copying overrides
---

# instances detail — swap and overrides

## What can be overridden locally
INSTANCE_SWAP properties → `setProperties`; a nested INSTANCE → `swapComponent`; `characters` — yes; textStyle/fill of nested nodes — yes, cross-instance. What cannot: a child's VECTOR geometry, layout direction. If what you need isn't on the list, it's a DS update or a new component, not "tweaking the instance".

Property overrides of existing nested instances work directly via `setProperties` (find the nested instance via `findOne`/`children`) — detach is needed only for injecting new children. Text nodes inside nested instances (IDs `I...;...`) accept direct `textStyleId` mutation without touching the source component, although `componentPropertyReferences` on an instance sublayer throws `Cannot set component property references on instance sublayer`. Always `await figma.loadFontAsync(...)` before any text mutation, including assigning `textStyleId`.

## setProperties or swapComponent? Compare mainComponent ids first
"A visually similar button treatment" ≠ "the same component". Before a planned "just change the variant", compare `target.mainComponent.id` and `donor.mainComponent.id` in one read-only call. Match → `setProperties` with the donor's props. Differ (different families, non-overlapping property keys — e.g. a text-button/clear-link vs `button`/filled-primary) → `setProperties` with donor keys is a no-op or the keys don't exist; use `swapComponent(donor.mainComponent)` and transfer by hand: visible text into the NEW property key, and the icon — capture the donor's original INSTANCE_SWAP glyph BEFORE the swap if icon semantics must survive, rather than inheriting the new component's default icon.

## INSTANCE_SWAP setProperties needs `.id`, not `.key`
`setProperties({ 'Icon library#786:2': value })` requires the imported component's `.id` (like `"2794:33754"`), not its `.key` (the library hash) — even when that key appears in the prop's `preferredValues`. The wrong format throws `Property value is incompatible with component property type`, which masks the cause (looks like the icon is unsupported). Pattern: `const comp = await figma.importComponentByKeyAsync(key); iconWrapper.setProperties({ 'Icon library#786:2': comp.id })`. Scripts are atomic: an error here rolls back all earlier mutations in the same call, so a retry must re-include the whole change set, not just the failed line.

## What a swap resets — recolour and re-copy every time
- INSTANCE_SWAP (via `setProperties({'Icon#xx:y': comp.id})`) and `swapComponent` bring the new sub-icon's vectors with THEIR default stroke/fill and lose colour-variable bindings. After every swap, rebind stroke/fill of all VECTOR/BOOLEAN_OPERATION nodes via `figma.variables.setBoundVariableForPaint`, and screenshot-check BOTH theme modes: a default black stroke looks fine in light, invisible in dark. The same for a nested State override — a swapped vector's per-state colour does not follow the variant; recolour after every swap/state change.
- An icon-box wrapper's `Style` variant (Accent/Positive/Neutral…) colours only the box's background plate, never the glyph swapped inside. A green plate with a black tick reads as "success" and is easy to miss. Swap and glyph-recolour are two independent steps.
- A Lucide icon imported via key/INSTANCE_SWAP also carries a FOREIGN variable on `strokeWeight`, separately from stroke colour — rebind both. Foreign variables show as `VariableID:<hash>/<id>` (hash prefix = remote marker) vs local `VariableID:<n>:<n>`. Values can be near-identical (~1.5), so it's invisible until scaling: resizing 24→13px scales geometry, not `strokeWeight`, leaving the stroke too thick vs code where the whole SVG scales. This is systemic across Lucide instance-swap slots — sweep all of them in a cleanup, not just the spotted one.
- `swapComponent` doesn't carry per-instance overrides of nested sub-instances; they roll back to the new variant master's defaults even if the donor overrode them. Confirmed for `visible` (hidden icon placeholders reappear) and `layoutSizingHorizontal` (donor `FILL` → `HUG`, so long text in a `clipsContent` cell overflows without ellipsis; short strings hide it). After a swap, explicitly compare and copy all relevant overrides from a finished reference instance of the same variant.

```js
btn.setProperties({ 'Icon#4138:0': filterComp.id, 'State': 'default' });
for (const v of btn.findAll(n => n.type === 'VECTOR' || n.type === 'BOOLEAN_OPERATION')) {
  if (v.strokes?.length) v.strokes = [figma.variables.setBoundVariableForPaint({...v.strokes[0]}, 'color', iconSecVar)];
  if (v.fills?.length)   v.fills   = [figma.variables.setBoundVariableForPaint({...v.fills[0]}, 'color', iconSecVar)];
  v.setBoundVariable('strokeWeight', localStrokeThinVar); // separately from colour
}
```

## swapComponent mechanics: void return, rename, depth change, geometry kept
- It mutates in place and returns `undefined`; `const x = inst.swapComponent(m); x.findOne(...)` throws on `undefined`, though the swap already applied. The node's id also changes, so the old variable isn't directly usable. Re-find the child from a stable parent after the call.
- The instance's name may change to the new master's name (if not pinned as an override), unpredictably per component. Don't re-find by old name (`'icon master component'`); find VECTOR/BOOLEAN_OPERATION descendants via `findAll` from a stable parent.
- Inner structure/nesting depth isn't guaranteed stable across masters, even same-library icons: the relative sublayer suffix can go from `I<id>;251:10322` to `I<id>;7325:55688;251:10598`. After a swap, probe the real structure (recursive describe over container types, returning id/type/fills/strokes of vectors) before follow-up edits; don't construct ids by analogy with the old master.
- Position/size are preserved by the swap itself (see structure detail) — no corrective `resize`/`x=`/`y=`, which can throw.
- Mirroring: there is no `node.flipHorizontal`, and in the `use_figma` sandbox accessing a non-existent property THROWS (so `typeof` doesn't save you). Mirror via `relativeTransform` scaleX = −1 (works in HORIZONTAL auto-layout, bindings untouched). `swapComponent` preserves an existing scaleX=−1, so a swapped-in component arrives mirrored if the original was; a repeat flip is a double reflection.

```js
const t = inst.relativeTransform; // [[a,c,e],[b,d,f]]
inst.relativeTransform = [[-t[0][0], t[0][1], t[0][0]*inst.width + t[0][2]],
                          [-t[1][0], t[1][1], t[1][0]*inst.width + t[1][2]]];
```

## Variant swap carries overrides by slot position
On `setProperties({Variant: ...})` for a nested instance whose component-set variants have entirely different node IDs (no shared template), old per-slot overrides carry over by slot POSITION, not ID — the render mixes old and new texts/states while IDs look fully correct. After the swap, explicitly rewrite every slot with target values via `getNodeByIdAsync(instance.id + ';' + suffix).setProperties(props)`. Separately, switching a variant rebuilds children lazily: nodes only the new variant has aren't findable in the same script — split across two `use_figma` calls. And variants of one set may genuinely differ in structure (a `State=Active` variant lacked the tick/radiobutton `State=Default` had), so no re-read produces them.

## resetOverrides is a full rollback, not a repair
`instance.resetOverrides()` rolls back ALL properties — including the variant choice — to the master's true default and wipes legitimate per-instance overrides (translations, highlight replaced by source-language placeholders). Never use it as a quick fix on customised instances; repair pointwise via `setProperties` on specific nodes.

## Copying overrides between instances of one master
Copying top-level `componentProperties` transfers only top-level properties; captions, badge texts and nested-instance content stay at master defaults (headers "Text", badges "Status", pagination showing all pages) while the top-level diff reads empty. Transfer by deterministic subpath: descendants have ids `I<instanceId>;<subpath>`, identical for two instances of one master. Walk the source capturing `characters`, `visible` and nested `componentProperties`, apply to `I<dstId>;<same subpath>`. The mapping breaks where a nested instance in the source was `swapComponent`-replaced (different subpath, target not found) — transfer those by a separate explicit swap.

```js
const CONT = new Set(['FRAME','COMPONENT','COMPONENT_SET','INSTANCE','GROUP','SECTION','BOOLEAN_OPERATION']);
const pre = 'I' + src.id + ';';
const items = [];
const walk = n => {
  if (n.id.startsWith(pre)) items.push({ s: n.id.slice(pre.length), type: n.type,
    chars: n.type === 'TEXT' ? n.characters : null, visible: n.visible,
    props: n.type === 'INSTANCE' ? Object.fromEntries(Object.entries(n.componentProperties)
      .filter(([, v]) => typeof v.value !== 'object').map(([k, v]) => [k, v.value])) : null });
  if (CONT.has(n.type)) for (const c of n.children) walk(c);
};
walk(src);
for (const it of items) {
  const t = await figma.getNodeByIdAsync('I' + dst.id + ';' + it.s);
  if (!t) continue; // absent — usually a swapComponent in the source
  // apply props / characters / visible
}
```

## Icon-box glyphs hide behind one shared master
Two icon-box instances with different glyphs (green check-circle vs red x-circle) can resolve `getMainComponentAsync` to the SAME mainComponent id — a generic wrapper; the glyph is switched by an INSTANCE_SWAP property deeper in the tree. You can't derive another glyph from that id via `createInstance()` + guessing the nested prop. Find an already-working instance with the needed glyph and clone it: scan `page.findAllWithCriteria({types:['INSTANCE']})` for `name === 'icon master component'`, filter by the nested `Icon/<glyph>` child name, walk up to the `icon-box` ancestor, clone that. Composite ids of found instances are reliable only within one call — search and clone in one script, or re-resolve at the start of the second call (see `instances-ids-and-traversal.md`).

---
name: figma-plugin-api-rules/variables-collections-modes-primitives
description: Detail for variables-and-tokens.md — modes, scopes, primitive cascades, sibling-brand transplant, ladder luminance
---

# variables-collections-modes-primitives — detail

Code and worked cases for the collection, mode, and primitive rules in `variables-and-tokens.md`.

## addMode returns a string, and copies existing values

```js
const modeId = semColl.addMode('Crimson Light'); // already the modeId string
semVar.setValueForMode(modeId, ...);
// or look up later: semColl.modes.find(m => m.name === 'Crimson Light').modeId
```

Overwriting a new mode from a known-good mode, for every variable:

```js
const newModeId = collection.addMode('BrandA Light');
for (const v of allVarsInCollection) {
  const sourceVal = v.valuesByMode[knownGoodModeId];
  if (sourceVal !== undefined) v.setValueForMode(newModeId, sourceVal);
}
```

## Mode-limit sentinel

```js
const test = brandCollection.addMode('_preflight_DELETE_ME');
brandCollection.removeMode(test);
// throws → pivot (variant swap + baked values, or split collections, hand-synced) before starting
```

## Flavour-named single-mode variables freeze the brand

```js
const v = await figma.variables.getVariableByIdAsync(boundId);
const coll = await figma.variables.getVariableCollectionByIdAsync(v.variableCollectionId);
// coll.modes.length > 1 → switchable, probably the normalisation target
// coll.modes.length === 1 && /^[A-Z]{2,4}\//.test(v.name) → nailed to a flavour, probably the source
let n = frame, pins = {};
while (n && n.type !== 'PAGE') { Object.assign(pins, n.explicitVariableModes || {}); n = n.parent; }
// non-empty pins on a multi-mode collection = the frame already knows how to switch; don't break it
```

## Same role, different family, identical primitives

Observed false claim: "visible in three themes, one variable defined in seven modes and the other in four" — measured one collection, four modes for both, identical primitives.

```js
const col = await figma.variables.getVariableCollectionByIdAsync(v.variableCollectionId);
for (const m of col.modes) {
  const val = v.valuesByMode[m.modeId];
  if (val && val.type === 'VARIABLE_ALIAS') {
    const t = await figma.variables.getVariableByIdAsync(val.id); // the primitive; compare both variables per mode
  }
}
```

## scopes: [] is a deliberate hidden state

Semantic role scopes look like `["TEXT_FILL"]` or `["FRAME_FILL","SHAPE_FILL"]`; a `Colors-base`-like primitive collection at `scopes: []` keeps hundreds of raw hex primitives out of the fill/stroke/text picker.

## Editing a shared primitive vs re-pointing one mode

Worked case: `green/50`, used exclusively by Brand B-Light positive roles, fixed Brand A Light too when edited in place (its `text/positive` aliases the same primitive). `red/60`/`yellow/60` were also needed untouched in dark-mode borders and fills, so new `red/45`/`yellow/33` were re-pointed for Brand B Light only — and Brand A Light stayed broken until its own explicit re-point.

```js
const usages = [];
for (const v of allSemanticVars) {
  for (const mode of semanticCollection.modes) {
    const val = v.valuesByMode[mode.modeId];
    if (val && val.type === 'VARIABLE_ALIAS' && val.id === candidatePrimitiveId) {
      usages.push({ token: v.name, mode: mode.name });
    }
  }
}
// only the desired scope → edit in place; roles/modes that mustn't change → new primitive + re-point per (token, mode)
```

## Transplanting a sibling brand's alias map

Triples (`[name, aliasNameOrHex, aliasNameOrHex]`) are more compact than objects with repeating keys; 129 variables fit the `use_figma` budget without pagination (see `use-figma-result-hard-truncated-at-20kb-plan-recursive-capture` in `mcp-and-environment.md`). Example derived rules: "hover = index+1 in the same ladder", "tint/tint-low = alpha 12%/8% of `strong`", "`-inverse` = the same token's value in the opposite mode". Deriving from scratch instead gave inconsistent alphas and hover directions and many visual correction rounds.

## Swapping primitive values to invert a shared pair

Observed affected slots: `fill/bg/primary`, `fill/bg/secondary`, `fill/neutral-primary`, plus three `-inverse` derivatives in the other mode. Record a primitive pair's exclusivity in per-project notes when confirmed.

```js
const bgVal = bgVar.valuesByMode[modeId];
const surfVal = surfaceVar.valuesByMode[modeId];
bgVar.setValueForMode(modeId, surfVal);
surfaceVar.setValueForMode(modeId, bgVal);
```

## HSL lightness vs WCAG luminance on ladders

The trap arises when interpolating/rebuilding a ladder (constant-H/S HSL interpolation between anchors): an HSL-L monotonicity script returns `monotonic: true` while `fill/bg/tertiary` is really lighter than `fill/bg/secondary`. Check on the live values just written, not numbers pre-computed in the head.

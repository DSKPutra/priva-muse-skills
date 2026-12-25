---
name: figma-plugin-api-rules/variables-audits-and-scans
description: Detail for variables-and-tokens.md — audit/scan code, icon and matcher traps, container unmasking, harvesting IDs
---

# variables-audits-and-scans — detail

Code for the audit and scan rules in `variables-and-tokens.md`.

## Unbound-binding scan, both directions

```js
const inInstance = n => { let p = n.parent; while (p) { if (p.type === 'INSTANCE') return true; p = p.parent; } return false; };
const texts = root.findAllWithCriteria({ types: ['TEXT'] }).filter(n => !inInstance(n));
const unstyledText = texts.filter(t => !t.textStyleId).map(t => t.id);
const rawEffects = root.findAll(n => 'effects' in n && n.effects.length && !n.effectStyleId && !inInstance(n)).map(n => n.id);
const usedStyles = new Set([...texts.map(t => t.textStyleId), ...root.findAll(n => 'effectStyleId' in n).map(n => n.effectStyleId)]);
const orphanStyles = [...await figma.getLocalTextStylesAsync(), ...await figma.getLocalEffectStylesAsync()].filter(s => !usedStyles.has(s.id)).map(s => s.name);
return { unstyledText, rawEffects, orphanStyles };   // all three empty — done
```

## Dual-stroke icon scan

```js
// for each leaf with a stroke: tag = boundVariables.color.id OR 'RAW:'+rgb
// climb to the enclosing INSTANCE; group; if Object.keys(tags).length > 1 → flag
```

## On-fill icon colour

```js
const labelNode = variant.findOne(n => n.name === 'Label' && n.type === 'TEXT');
const labelVarId = labelNode.fills[0].boundVariables.color.id; // e.g. text/inverse
const matchingIconVar = await figma.variables.getVariableByIdAsync('VariableID:3:22'); // icon/inverse, same role suffix
iconVector.strokes = [bindColor(matchingIconVar)];
```

## deltaE matcher and token alpha

After binding, re-read the final opacity; a solid source landing below 0.95 usually means a `-tint`/`-inverse` token was matched. The solid sibling is usually `*-primary` without the suffix, or the `icon/`/`text/` equivalent, found via a shared resolved alias id.

```js
node.fills = [figma.variables.setBoundVariableForPaint(paint, 'color', matchedVar)];
if (node.fills[0].opacity < 0.95) { /* suspicious — check the context */ }
```

## Hex-match scan must include opacity

Use the same key shape as the inventory scan's deduplication bucket (`hex` plus alpha suffix), and literally the same `hex` function in inventory and write scripts.

```js
function hexWithAlpha(paint) {
  const base = '#' + [paint.color.r,paint.color.g,paint.color.b]
    .map(x => Math.round(x*255).toString(16).padStart(2,'0')).join('');
  return paint.opacity !== undefined && paint.opacity < 1
    ? base + Math.round(paint.opacity * 100) : base;
}
if (hexWithAlpha(paint) === '#ffffff') bindPaint(node, targetVar); // '#ffffff30' won't match
```

## Tokenising a container background unmasks raw-white siblings

```js
const suspects = container.children.filter(c => c.fills?.[0]?.type === 'SOLID' && !c.boundVariables?.fills
  && c.fills[0].color.r > 0.98 && c.fills[0].color.g > 0.98 && c.fills[0].color.b > 0.98);
// suspects.length > 0 — tokenise them with the container's variable before moving on
```

## Harvest variable IDs from bound nodes

```js
const seen = {};
const walk = async n => {
  for (const arr of [n.fills, n.strokes]) {
    if (!Array.isArray(arr)) continue;
    for (const p of arr) {
      const b = p.boundVariables && p.boundVariables.color;
      if (!b) continue;
      const v = await figma.variables.getVariableByIdAsync(b.id);
      if (v && !seen[v.name]) seen[v.name] = { id: v.id, sample: p.color, on: n.name };
    }
  }
  if (CONTAINER_TYPES.has(n.type)) for (const c of n.children) await walk(c);
};
```

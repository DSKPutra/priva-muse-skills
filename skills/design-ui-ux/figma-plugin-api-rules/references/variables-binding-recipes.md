---
name: figma-plugin-api-rules/variables-binding-recipes
description: Detail for variables-and-tokens.md — code recipes for paint binding, gradients, remote paints, opacity restore, corner radius
---

# variables-binding-recipes — detail

Code for the binding rules in `variables-and-tokens.md`.

## Gradient stops — boundVariables in the literal

```js
const gradientPaint = {
  type: 'GRADIENT_LINEAR',
  gradientTransform: [[1, 0, 0], [0, 1, 0]],
  gradientStops: [
    { position: 0, color: { r: 0.95, g: 0.95, b: 0.92, a: 1 },
      boundVariables: { color: { type: 'VARIABLE_ALIAS', id: 'VariableID:3:28' } } },
    { position: 1, color: { r: 0.95, g: 0.94, b: 0.92, a: 1 },
      boundVariables: { color: { type: 'VARIABLE_ALIAS', id: 'VariableID:4:19' } } },
  ],
};
node.fills = [gradientPaint];
```

## Remote paint that will not resolve — copy it whole

```js
const refPaint = referenceVector.strokes[0];
targetVector.strokes = [{
  type: 'SOLID',
  color: { ...refPaint.color },
  boundVariables: { color: { type: 'VARIABLE_ALIAS', id: refPaint.boundVariables.color.id } }
}];
```

## Stroke paint colour

```js
// ❌ node.setBoundVariable('strokes', 0, variable);  // does not bind the paint colour
let paint = { type: 'SOLID', color: { r: 0, g: 0, b: 0 } };
paint = figma.variables.setBoundVariableForPaint(paint, 'color', variable);
node.strokes = [paint];
```

## Opacity after binding — the reliable two-call restore

```js
// call 1 — binding only
bar.fills = [figma.variables.setBoundVariableForPaint(bar.fills[0], 'color', v)];

// call 2 (a separate use_figma) — restore the opacity remembered from the donor
const flat = JSON.parse(JSON.stringify(bar.fills[0]));
flat.opacity = 0.7;
bar.fills = [flat];
```

The same-call plain-copy variant is unreliable (worked once in 8 bars, even with a double JSON round trip) — do not use it as the default:

```js
const srcOpacity = donor.fills[0].opacity;
let fills = JSON.parse(JSON.stringify(node.fills));
fills[0] = figma.variables.setBoundVariableForPaint(fills[0], 'color', v);
fills = JSON.parse(JSON.stringify(fills));   // unfreeze
fills[0].opacity = srcOpacity;
node.fills = fills;
```

Pixel verification when 0.7 vs 1 is not visible (e.g. a 3 px bar): sample inside the element and compare with the composite `255 + (channel − 255) × opacity` over the background. At 0.7 over white `#79ce64` gives `(161,221,146)`; at 1.0, `(121,206,100)` — far above rounding error.

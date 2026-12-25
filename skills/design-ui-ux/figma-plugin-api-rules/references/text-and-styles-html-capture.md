# text-and-styles detail — html-to-figma capture artefacts

Read when fixing text in a mockup that arrived from html-to-figma or another DOM capture.

## Capture `SemiBold` with no loaded 600 weight means browser-rendered Bold, not Medium

A capture may name a text style `SemiBold` (`font-weight:600` in computed styles) even when no font-face/font config of the product loads a 600 weight (checked in code in one stack: Roboto loaded only 300/400/500/700 — 600 declared nowhere as a real file). That does not make 600 a capture typo: `font-weight:600` may really be requested in the component's CSS/classes (legitimate design intent), but the browser, not finding the exact weight, matches the nearest loaded one by the CSS Fonts Module Level 4 algorithm — for a target weight **>500** the search goes through available weights **upward** (in that stack, to 700/Bold), not down to 500/Medium. Most fonts (including classic static Roboto) also have no real `SemiBold` face as a separate file, so even a designer picking "Roboto SemiBold" in Figma has no such master style; the name is an artefact of how the capture names the computed numeric weight.

Symptom: `fontName.style === 'SemiBold'` (or any face non-existent in the real font), from the page's computed `font-weight` at capture; on screenshot the node is visually bolder than neighbouring `Regular` text of the same size — the browser really rendered it bold, not "medium".

Don't substitute the nearest by name (`Medium`) intuitively — set `Roboto Bold` (a really existing style) and check by screenshot next to neighbouring `Regular` text: it must read clearly bolder, not slightly denser. Verify the code evidence (a delegated code-archaeology request: "which font weights are really loaded for this font") before a mass fix — if 600 is requested nowhere in the code for this element, it may be a genuine font-substitution artefact on the capture machine, not the CSS round-up above.

```js
await figma.loadFontAsync({ family: 'Roboto', style: 'Bold' });
node.fontName = { family: 'Roboto', style: 'Bold' }; // not 'Medium' — CSS Fonts L4 rounds >500 up, not down
```

## `AUTO` line-height in imports means not captured — do not compute a value

In a DOM capture, `lineHeight.unit === 'AUTO'` means "the capture didn't record a value", not "the value equals such-and-such". When "bringing line-height units to pixels", don't run all runs through one rule and substitute something plausible for the AUTO cases (`fontSize × 1.3`, `× 1.2`, a neighbouring mockup's value): that bakes an invented number into a mockup later read as a spec. `AUTO` honestly says "inherited from the font"; baked-in pixels assert a specific layout that isn't in the source. Only `PERCENT` → `PIXELS` can be converted (there the value exists, just in other units).

Symptom of getting this wrong: after a "cosmetic normalisation" the screen's vertical rhythm changes on dozens of nodes with nothing to justify the number; in the diff it looks like meaningful work because the units really became uniform.

```js
for (const s of t.getStyledTextSegments(['fontName','fontSize','lineHeight'])) {
  if (s.lineHeight.unit === 'PERCENT') {
    t.setRangeLineHeight(s.start, s.end, { unit:'PIXELS', value: Math.round(s.fontSize * s.lineHeight.value) / 100 });
  }
  // AUTO — leave as is
}
// rollback of a wrong substitution: return AUTO where value ≈ fontSize * factor
if (Math.abs(s.lineHeight.value - s.fontSize * 1.3) < 0.15) t.setRangeLineHeight(s.start, s.end, { unit:'AUTO' });
```

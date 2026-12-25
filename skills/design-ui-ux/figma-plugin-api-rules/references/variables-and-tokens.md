---
name: figma-plugin-api-rules/variables-and-tokens
description: Read when binding variables/tokens — figma.variables, setBoundVariableForPaint, per-corner radius and per-paint colour bindings, collections and modes, tinted fills, library vs local files
---

# variables-and-tokens — use_figma rules

Code recipes, scan implementations, and worked cases live in the detail files listed at the end. This file keeps the rule and the trap for each.

## Choosing and resolving a token

### token-name-vs-actual-value
A variable/token's name may not match its real value. Check the token's actual value before use; don't guess from the name.

### verify-variable-ids-before-write
_Core: full text — `../SKILL.md`._

### harvest-variable-ids-from-bound-nodes-when-local-collection-is-empty
In a file consuming a remote token library, `getLocalVariableCollectionsAsync` returns almost nothing — the needed variables are remote and cannot be enumerated by name. Harvest first, write second: walk an already assembled screen, collect `boundVariables.color` from `fills` and `strokes`, resolve to names. That gives the tokens really applied in this file, with actual values, and shows which token family the system assigns to a role. Never take a `VariableID` from memory or notes on another file; it won't resolve, or points at a different variable. Walk code: `variables-audits-and-scans.md`.

### getvariablebyidasync-null-remote-variable
`getVariableByIdAsync` can silently return `null` (no exception) for a remote/library variable whose ID came from another node's `boundVariables` (format `<hash>/<num>:<num>`, not `VariableID:X:Y`), and `setBoundVariableForPaint(paint, 'color', null)` silently erases the binding — the paint stays at the development colour. Instead of resolving, copy `color` + `boundVariables` (`{color: {type: 'VARIABLE_ALIAS', id}}`) whole from the reference paint into the new paint. Local variables (`VariableID:X:Y`) resolve normally.

_Open discrepancy, unresolved: harvesting IDs from bound nodes in a remote-library file (above) resolves the same call successfully — several dozen tokens in one file — at first glance the same condition that gives `null` here. Not re-checked live how the conditions differ (collection type? library publication state?). Don't treat either entry as wrong without a re-check in a real file; if resolve returns `null`, fall back to copying the paint whole._

### when-the-file-is-the-library-resolve-local-variables
If you're editing the library file itself, resolve against local variables (`getLocalVariablesAsync` / local collections), not `figma.teamLibrary` (returns empty). Local colour bindings are **correct**, not orphaned — only truly hardcoded values are fix candidates. A library's colour/spacing/radius vars are local (`remote:false`): bind colours by VariableID via `getVariableByIdAsync(id)` + `setBoundVariableForPaint`, spacing/radius via `setBoundVariable`. The resolver can fail silently, so always run a binding audit at the end.

### styles-ts-source-of-truth-for-variable-bindings
When a designer complains about "strange colours" after a rebrand / token reshuffle, first compare the Figma variable bindings with the component's `styles.ts` (or equivalent style source) in code, rather than guessing intent. Often Figma is bound to a token that got a new meaning in the rebrand while the code used another, unaffected token all along. Pattern: find `color.X.Y` for the problematic state in code → read `boundVariables.color.id` on the Figma node → resolve the name → compare.

### on-fill-icon-color-must-mirror-sibling-text-not-role-name
For an icon next to text on a coloured/accent fill, resolve its colour from the neighbouring TEXT node's actual `boundVariables` in the same state, not from a same-named `icon/*` token. In several semantic schemes `icon/accent` / `text/accent` resolve to the same colour as the `accent` fill itself (the role names the fill, not a contrast to it), so the icon becomes invisible on its own background; the real contrast token is often `text/inverse` / `icon/inverse`, which the text already uses. Caught only by screenshot — structurally the binding reads correctly. Use exactly the sibling text's token, or its `icon/` analogue with the same role suffix.

### same-role-different-family-may-alias-identical-primitives
Rebinding a glyph from `text/<role>` to `icon/<role>` is a semantic edit, not necessarily a visual one: both often alias the same primitive in every mode. Before declaring it visible in N themes or requiring a user decision, unwrap both variables' aliases to primitives in every mode and compare. Mode count is identical within one collection by construction; only the alias target can diverge. Code: `variables-collections-modes-primitives.md`.

## Binding paints and fields

### setboundvariable-invalid-for-stroke-paint-color
`node.setBoundVariable('strokes', index, variable)` does not bind a variable to a paint's colour: the script runs, but `boundVariables` stays empty or wrong and the border renders default/black or not at all. Build the paint, run it through `figma.variables.setBoundVariableForPaint(paint, 'color', variable)`, assign `node.strokes = [paint]`.

### setboundvariableforpaint-instance-child-strokes
The strokes of VECTOR children inside an instance do accept `setBoundVariableForPaint` — binding on instance sublayers works. Find the nested node precisely, e.g. `variant.findOne(n => n.name === '…' && n.type === 'INSTANCE')`, then descend.

### setboundvariableforpaint-no-gradient-stops
`setBoundVariableForPaint` accepts only `field='color'` for a SOLID paint; `'gradientStops/0/color'` fails with `Invalid enum value. Expected 'color'`. For gradients, set `boundVariables: { color: { type: 'VARIABLE_ALIAS', id } }` directly inside each gradientStop when creating the paint literal. Recipe: `variables-binding-recipes.md`.

### cornerradius-binding-lands-on-four-per-corner-fields
`setBoundVariable('cornerRadius', v)` binds the four per-corner fields (topLeft/topRight/bottomLeft/bottomRight), not an aggregate — `node.boundVariables.cornerRadius` stays false, so an audit can report the radius unbound after a "successful" bind. Bind and verify all four; re-check after creating wrappers (a wrapper set to 24 has read back as 72). Cover mixed per-corner radii, values `>=100`, negative, and sub-pixel values in the first pass; they are repeatedly missed.

## Opacity: re-read it after every bind

One rule covers the next three traps: **after `setBoundVariableForPaint`, always re-read the final `opacity`, not only the fact of a successful bind.** Opacity drifts both ways — the binding drops the paint's own alpha, and it can import the variable's alpha.

### setboundvariableforpaint-returns-frozen-paint-and-drops-source-opacity
`setBoundVariableForPaint` returns a **frozen** new paint whose own `opacity` from the source paint is reset to 1. Fixing it head-on (`newPaint.opacity = 0.7`) is a silent no-op: no error, `fills` assigned, readback still 1 — easy to misread as "opacity can't be written on this node". Setting `opacity` on a paint before it is on the node likewise clobbers it to 1 (an eyebrow chip at 0.16 renders solid, same-colour text vanishes).

Reliable pattern: remember the donor opacity before binding, bind in one `use_figma` call, then restore opacity on a plain JSON copy in a **separate next call**. The same-call plain copy worked only once in a sample of 8 bars, even with a double JSON round trip; plan two calls by default, and if the first happened to work the second is a harmless no-op. Read back both `boundVariables.color` and `opacity`; verify by pixel sampling when 0.7 vs 1 isn't visible to the eye. `node.clone()` (including moving between pages) drops opacity the same way while the binding survives, so re-read opacity after every clone of a translucent element. Recipes and the pixel check: `variables-binding-recipes.md`.

### deltae-color-matcher-must-check-token-opacity-not-just-rgb
A deltaE/Lab colour matcher compares RGB only. `-tint`/`-tint-low` tokens are often the same base hex at alpha < 1 (e.g. `fill/warning-tint` = `warning` at `a:0.12`), and `*-inverse` tokens are meant for text/icons on a dark background — either can win on RGB proximity for a solid element, and binding then carries the variable's alpha onto the paint, leaving it translucent/barely legible with a syntactically correct binding. Before accepting a match, check the resolved variable's opacity (or `paint.opacity` after binding). If the token name contains `-tint`/`-tint-low`/`-inverse` and the source is solid and not on an inverted background, find a sibling solid token via a shared resolved alias id, or leave the raw colour unbound.

### hex-match-scan-must-include-opacity-not-just-rgb
`paint.color` stores RGB only; alpha lives in `paint.opacity`. A scan keyed on bare hex falsely matches translucent paints of the same RGB (e.g. `rgba(255,255,255,0.3)` against `#ffffff`), binds a node meant to stay a documented hardcode, and binding then resets its opacity to 1 — fully opaque, no error, a clean-looking "N mutations, 0 errors" report. Key matches on `hex + opacity`, and reuse literally the same `hex` function in the read-only inventory and the write script. Code: `variables-audits-and-scans.md`.

## Audits before "done"

### unbound-binding-scan-before-done
Scan in **both directions**. Forward: `findAllWithCriteria` by type plus `boundVariables` (colour/spacing), `textStyleId` on every TEXT, `effectStyleId` on every node with effects; skip nodes with `;` in the id (instance internals) and anything nested inside an `INSTANCE`, whose properties the main component owns. Reverse: every local text style, effect style, and variable created in this build has at least one consumer — a zero-user style is the same defect as a zero-binding node, invisible from the node side. It catches raw hexes surfacing on a theme switch, a full type ramp with `textStyleId === ''` everywhere, and a shadow variable nothing references. Scan code: `variables-audits-and-scans.md`.

### dual-stroke-icon-inconsistent-path-variable
A monochrome icon must bind every path's stroke to one colour variable. Individual paths bound to another variable or a hard-coded colour live in the master / baked overrides and survive a component swap; the icon shows a foreign second colour on specific curves. It is local and scattered — scan for it, don't predict it. Two-colour-by-design icons (checkmark + circle) are exempt; don't "fix" them.

### tokenizing-container-bg-can-unmask-sibling-raw-white-as-visible-box
If a container and a nested element both sit at raw `#FFFFFF`, they merge invisibly. Tokenising only the container to a near-white semantic variable (`#F9F9FB`) leaves the child pure white; the 1–2 RGB-unit divergence makes a previously invisible rectangle appear — easily mistaken for an API bug. Before/after tokenising a container background, find direct visible children (`FRAME`/`INSTANCE`/`RECTANGLE`) whose raw fill nearly matches the old background and tokenise them to the same token in the same pass. Screenshot immediately; don't defer it.

## Collections and modes

### variable-collection-mode-limit
A collection is limited to 20 modes on Pro/Starter and 40 on Enterprise; `addMode` past the cap throws `"Limited to 20 modes only"` (40 on Enterprise), overflow variants keep empty `explicitVariableModes` and show default-mode colours, and there is no workaround — an architectural constraint of the whole DS strategy. Before designing modes = brands/flavours/themes with >10 of them, preflight the count against the plan cap in Phase 0, before starting. If modes exceed the cap, switch to variant swap + baked values, or split into multiple collections (consumer syncs by hand). A sentinel add/remove test checks headroom for exactly one mode; for a batch of N, compute `collection.modes.length + N` against the cap directly.

### addmode-returns-string
`VariableCollection.addMode('Name')` returns a string (the modeId) at runtime, not a VariableMode object as in the docs; `.modeId` on it is `undefined` and breaks the subsequent `setValueForMode`. Use the returned string directly, or look up `collection.modes.find(m => m.name === '...').modeId`.

### addmode-copies-existing-mode-values-not-blank
A new mode is not blank: Figma copies values from an existing mode (not necessarily the first, possibly one not yet final), including references to variables an edit intends to orphan and delete — so a reference search right after `addMode` finds real, just-copied alias bindings that look like a search bug. Either create a placeholder mode after cleanup, or overwrite it from a known-good mode for every variable. Run the final "nothing else references this" check after all mode operations (addMode/removeMode/renameMode), not before.

### mode-pinned-tests-via-setexplicitvariablemodeforcollection
Build two-theme test blocks by cloning and pinning the mode on the clone: `clone.setExplicitVariableModeForCollection(collection, modeId)` — light clone pinned light, dark clone pinned dark. Bindings untouched; no component duplicates needed.

### check-collection-modes-before-normalising-onto-a-flavour-named-variable
Before normalising a token muddle onto a variable with a brand/flavour in its name (`BRD1/…`, `Brand X/…`), check both sides' collections and mode counts. A multi-mode `Brand` collection and single-mode flavour-named variables can hold identical values — indistinguishable by colour — but only the first switches with the frame; normalising onto the flavour-named one freezes that flavour. The screen then only partly switches brand, while looking perfect in the active mode. Resolve `variableCollectionId` → collection → `modes.length`, and read `explicitVariableModes` on the root frame and ancestors: if the frame pins a multi-mode collection, that variable is the target, and the flavour-named ones move onto it — not the reverse.

### empty-scopes-array-is-a-distinct-state-not-all_scopes-serialization
`variable.scopes = []` is a meaningful state ("hidden from all property pickers"), not how `ALL_SCOPES` serialises — an explicit `ALL_SCOPES` reads back as `["ALL_SCOPES"]`. In a two-tier architecture primitives are deliberately `[]` so colour is reached only through semantic tokens with role scopes. Applying the general "always set explicit scopes" rule (Rule 16 in the `figma-use` SKILL.md) to new primitives there leaks only the new ones into pickers. Before creating variables in an existing collection, read `scopes` on 10–15 existing variables of the same collection (not an adjacent one); if unanimously `[]`, copy that convention; Rule 16 still holds for semantic or newly started collections.

## Primitives, brands, and ladders

### editing-shared-primitive-in-place-vs-new-primitive-plus-per-mode-repoint-have-opposite-cascade-scope
Editing an existing primitive in place changes colour everywhere any semantic token aliases it, in any mode/brand — including ones not meant to be touched. Creating a new primitive and re-pointing one semantic token in one mode changes only that mode; sibling modes keep the old value, and a re-point never propagates between modes by itself. Before promising "one primitive fix closes all brands", harvest which (token × mode) pairs alias the candidate primitive. Exclusive to the needed scope → edit in place, cascade free. Shared with untouchable roles/modes (fills, dark-mode borders) → new primitive plus an explicit re-point for every (token, mode) that should receive the fix. Worked green/red/yellow case and harvest code: `variables-collections-modes-primitives.md`.

### harvest-sibling-brand-alias-map-as-transplant-template-for-new-brand
When a new brand's source covers only part of the semantic palette (~36 of 129 slots observed), don't derive the rest slot by slot. Harvest the full "semantic slot → aliased primitive" map for the closest implemented sibling brand (usually the last added) in both modes, in one read-only call,, as `[name, aliasNameOrHex, aliasNameOrHex]` triples (fits the `use_figma` budget without pagination). It supplies validated formulas — hover step/alpha, tint alpha %, `-inverse` as the opposite mode's value, neutral-border tiers. Classify slots sourced (new brand's source, always priority) vs derived (sibling formula onto its own primitives), state uniform derived rules before writing, create missing primitives programmatically in one pass, and write the mapping as a data array so completeness is checkable. It transfers the topology of relations, not values — screenshot review still applies.

### swap-primitive-values-not-aliases-to-invert-a-shared-role-pair
If several semantic slots (plus their `-inverse` pairs) alias one background/surface primitive pair and which is lighter should swap, swap the two primitives' values with `setValueForMode` and keep their names — names describe roles regardless of current hex, and the whole alias network updates in one write. Re-pointing each slot (at least 6 observed) risks missing one, leaving a silently inconsistent UI. First confirm the pair is exclusive to the needed brand/mode, and that slots which must not swap reference a third, independent primitive.

### hsl-lightness-disagrees-with-wcag-luminance-at-nontrivial-saturation
HSL lightness `(max+min)/2` can report a colour ladder monotonic while WCAG relative luminance (`0.2126R+0.7152G+0.0722B` on gamma-corrected channels) runs in reverse: G is weighted 0.7152, so a saturated step (typical green wash) is really brighter at a numerically lower HSL-L, enough to flip primary > secondary > tertiary. Check ladder order exclusively by WCAG luminance on the live values just written — for any ladder edit, never bare HSL-L even as a draft. Flag an anchor whose saturation is >~3× the neighbours' median as a likely source.

## Detail Files

- `~/workspace/custom-skills/figma-plugin-api-rules/references/variables-binding-recipes.md` — code for gradient-stop bindings, copying an unresolvable remote paint whole, stroke paint colour, and the two-call opacity restore with pixel verification. Open with `muse.read` when implementing a binding.
- `~/workspace/custom-skills/figma-plugin-api-rules/references/variables-audits-and-scans.md` — unbound-binding scan code, dual-stroke icon scan, on-fill icon colour, deltaE/alpha check, hex+opacity matching, container-background unmasking, harvesting variable IDs. Open with `muse.read` when running an audit or scan.
- `~/workspace/custom-skills/figma-plugin-api-rules/references/variables-collections-modes-primitives.md` — addMode and mode-limit code, flavour-named variable check, same-role alias comparison, primitive cascade case and harvest code, sibling-brand transplant specifics, primitive value swap code, HSL vs WCAG case. Open with `muse.read` when working on collections, modes, or primitive/semantic architecture.

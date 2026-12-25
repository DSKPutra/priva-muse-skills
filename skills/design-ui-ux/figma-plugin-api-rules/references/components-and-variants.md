---
name: figma-plugin-api-rules/components-and-variants
description: Read when working with COMPONENT / COMPONENT_SET — creating components, combineAsVariants, the variant grid, componentPropertyDefinitions / addComponentProperty, setProperties, deleting properties, dissolving sets
---

# components-and-variants — use_figma rules

Slugs are stable — other files cite them. Full symptoms/code: detail files at the end.

## Before designing or extending

- **convention-discovery-before-extending-component** — Before extending a component or adding a variant, check the DS file's existing practice: neighbours' variant properties, inner-node naming, semantic variables, Tests-block format. File convention outranks general best practice.
- **pattern-a-overlay-vs-pattern-b-variant-axis** — A state that changes only decoration (badge, checkmark, highlight) is a BOOLEAN property + ABSOLUTE overlay (Pattern A). Start a VARIANT axis only when the state changes children's structure/layout (Pattern B) — fewer axes, less combinatorics.
- **variantoptions-ceiling-check-first** — Before designing for N slots/states, check the real ceiling in `componentPropertyDefinitions[prop].variantOptions`; the needed variant may not exist, and the compromise must be chosen before assembly, not after.
- **file-wide-component-search-via-root-children** — "Does the component exist in the file" means `search_design_system` + a loop over `figma.root.children` (all pages), not `page.findAll`; a single-page search gives a false "no".
- **variant-swap-reveals-extra-slots-avoids-instance-insertion** — Needing one more element inside an INSTANCE (insertion fails: `New parent is an instance or is inside of an instance`): before detaching (see `nested-instance-boundaries-need-individual-detach` in `instances.md`), check the nearest variant's `componentPropertyDefinitions` — via `(await instance.getMainComponentAsync()).parent` if that is a COMPONENT_SET, else the component itself — for a count axis with more slots (e.g. `Actions: Single|Double|Triple`). `setProperties({Actions:'Double'})` gives ready placeholder slots, no structural mutation; then configure each (Style/Size/Type, retext, INSTANCE_SWAP icons).

## Creating and combining component sets

- **combineasvariants-requires-component-not-frame** — `figma.combineAsVariants(nodes, parent)` throws `A COMPONENT_SET node cannot have children of type other than COMPONENT` for ordinary FRAMEs (e.g. from `createAutoLayout`). Convert each first with `figma.createComponentFromNode(frame)`.
- **combineasvariants-reapply-hug** — After `combineAsVariants`, re-set `layoutSizingVertical = 'HUG'` on every variant and all nested auto-layout containers, or variants get height ≈ 0.
- **combineasvariants-auto-positions-siblings-side-by-side** — `combineAsVariants` lays components side by side along x in array order. Resize the set from all children's bounding box (`Math.max(...children.map(v => v.x + v.width))`, likewise bottom), not one variant's width, or it clips every variant but the first while metadata looks correct.
- **component-set-no-autoresize** — A COMPONENT_SET never auto-resizes to its children after manual variant positioning; call `set.resize(W, H)` explicitly after combining.
- **component-set-appendchild-manual-grid** — `set.appendChild(clone)` on an existing set triggers no auto-reflow and no auto-resize: compute the grid by hand, set `child.x/y`, then `set.resize(W, H)`.
- **component-set-none-layout-appendchild-stale-bounds-1x1-screenshot** — Same duty after `appendChild` on a `layoutMode='NONE'` set when the variant sits outside current bounds — worse, `get_screenshot` on the new child returns a degenerate 1×1 px PNG, no error, while metadata looks normal. Recompute bbox, `cs.resizeWithoutConstraints(maxRight + pad, maxBottom + pad)`, before the first screenshot.
- **componentset-no-fills-strokes** — A COMPONENT_SET is a structural container: no fills/strokes. On inspection check `cs.fills.length` / `cs.strokes.length`; fix with `cs.fills = []; cs.strokes = [];`.
- **variant-size-unstable-between-sessions** — HUG variant sizes are unstable between sessions; Figma recomputes HUG on next file open. A set aligned by eye yesterday can come apart today with no edits — don't treat fitted sizes as pinned.
- **componentpropertydefinitions-existing-errors** — `componentPropertyDefinitions` / `componentProperties` fail with "Component set has existing errors" if the variant matrix is inconsistent: all variants must declare the same `Key=Value` keys in their names. Typical cause: a new variant added a dimension the old names lack. Diagnose by comparing key sets across `cs.children` names; fix by renaming the old variants to add the missing dimension.
- **createtext-autoname-breaks-name-wiring** — TEXT without an explicit `name` is auto-named from `characters`, so `findOne(n => n.name === '...')` reference-wiring silently misses (TEXT only). Set `name` at master creation, before clone/combine; fallback: find by `n.type === 'TEXT'`, then set name + references.

## Cloning a variant into an existing set

Order: clone → name → `appendChild` → restore references → position → resize.

- **clone-variant-lands-on-page** — Cloning a variant creates the copy at the set's parent level (usually PAGE), not inside it. Name it `Prop=Value,...`, `cs.appendChild(clone)`, set x/y; `variantOptions` update from the name.
- **componentpropertyreferences-after-appendchild** — `componentPropertyReferences` on a cloned variant's sublayers are settable only after `cs.appendChild(clone)`; before registration the assignment throws "Could not find a component property with name: '...#N:M'". The refs aren't lost, just not yet registered.
- **componentpropertyreferences-lost-on-variant-copy** — References aren't copied on variant duplication: copy nodes have `componentPropertyReferences === {}`, so `setProperties` updates values while render stays default. Restore by hand on every copied node (`{ characters: 'Prop#id', visible: 'Prop#id' }`).

## Property definitions, keys and references

- **componentpropertydefinitions-throws-on-variant-component-use-parent-set** — Reading it on a specific variant throws `Can only get component property definitions of a component set or non-variant component`, rolling back the script. Read `variantComponent.parent.componentPropertyDefinitions`; keep the SET at hand, not only the variant.
- **addcomponentproperty-lookup-real-key** — `addComponentProperty` doesn't return the final prop ID. Afterwards read `componentPropertyDefinitions` and find the real key by prefix: `Object.keys(defs).find(k => k.startsWith('PropName'))`.
- **setproperties-key-formats** — `setProperties` accepts shorthand keys only for VARIANT properties (`'Status': 'active'`); TEXT and BOOLEAN need the full suffixed key (`'Title#191:0'`). Reliable pattern: read definitions first, find each key by prefix.
- **componentpropertyreferences-visible-no-negation** — `componentPropertyReferences.visible` doesn't support negation; for inverted visibility create two separate boolean props.
- **componentpropertyreferences-scope-limited-to-visible-characters-instance-swap** — References bind only `visible` / `characters` / instance-swap. Font swap, transparent background, opacity etc. aren't bindable even with a boolean prop; use a VARIANT axis (`false`/`true`).
- **api-created-frames-block-component-property-references** — References can't be set on API-created frames (`createFrame`/`createAutoLayout`): "Can only set component property references on symbol sublayer". Keep the binding on the component's original child node and control visibility/structure by hand (e.g. collapsing a HUG frame — see `createautolayout-default-size-hug-collapse` in the core SKILL.md).
- **instance-swap-property-syntax** — Create as `addComponentProperty(name, 'INSTANCE_SWAP', defaultNodeId, { preferredValues: [{type:'COMPONENT', key:'…'}] })`; bind via `inst.componentPropertyReferences = { mainComponent: 'Prop#xx:y' }`.
- **exposedinstance-does-not-surface-nested-props-to-parent-componentproperties** — `isExposedInstance = true` does not surface a nested prop via parent `componentProperties`/`setProperties` programmatically, despite the docs (UI panel only, apparently). Substitute: find the nested instance (name + `type === 'INSTANCE'`) and `setProperties` on it with its own key, at every use. References can't be set on the nested instance (`Unrecognized key(s)`) or its TEXT sublayer (`Cannot set component property references on instance sublayer`) either.

## setProperties: values and combinations

- **setproperties-variant-value-case-sensitive** — VARIANT values are case-sensitive and must literally match variant names; `'default'` for `State=Default` throws "Unable to find a variant with those property values". Before writing, read `componentPropertyDefinitions[*].variantOptions` (filter `type === 'VARIANT'`) and use exactly those strings.
- **setproperties-partial-axis-combination-missing** — Multi-axis sets define only needed combinations, not the Cartesian product; changing one axis fails if the combination with current other-axis values doesn't exist. Read `set.children.map(v => v.name)`, find a variant with the needed value, pass ALL its axes in one call.
- **numeric-variant-prop-position-mismatch** — A numeric VARIANT value (e.g. `Selected: '7'`) needn't match visual position; hidden/duplicated labels make traversal order deceptive. After `setProperties`, find the child whose own `componentProperties` show the needed state (e.g. `State.value === 'Selected'`) and check its label by fact.
- **fresh-createinstance-boolean-props-default-to-master-not-to-known-good-usage** — `createInstance()` starts boolean props (`Show X`) at master defaults, not a canonical instance's overrides — e.g. Title and Subtitle both visible where exemplars show one. Compare with a reference instance of the same variant (`componentProperties`) and duplicate its `setProperties` before writing text. Don't guess the primary text child by name (Hint's hidden `Title` vs visible `Subtitle`, `references/text-and-styles.md`).

## setProperties: silent side effects — verify by render

- **multi-axis-setproperties-can-silently-hide-instance** — Several axes in one call can set `visible = false`, `opacity` ≈ 0.6 on the instance itself, and hit a neighbour (e.g. following divider) too; `componentProperties` still read correctly. After any multi-axis call on an existing instance, restore `visible = true; opacity = 1` on it and immediate auto-layout neighbours.
- **setproperties-single-axis-swap-silently-resets-unrelated-state-axis** — Changing one axis (`{Type: 'Negative'}`) can reset an unspecified axis (`State: 'Default'` → `'Disabled'`, set-default fallback); looks like a lighter shade. Re-read/re-set `State`. Distinct from `variant-switch-retains-matching-property-overrides` (core), which keeps a foreign override.
- **variant-switch-can-silently-replace-text-content-not-just-styling** — A variant switch can replace TEXT content with the new variant's demo text, even for a styling-only axis (real `"12–34"` became `"Top"`). Re-read all TEXT nodes after switching; restore by hand in the same script, before detach/further mutations.
- **variant-switch-carries-over-the-whole-state-of-the-previous-first-child** — A switch carries the previous child's whole override set onto the new child: `visible`, INSTANCE_SWAP value, nested VECTOR paint, not just boolean/text. Checklist against a reference instance: `visible` → icon booleans → text via direct `characters` → INSTANCE_SWAP via `importComponentByKeyAsync` → VECTOR stroke via `setBoundVariableForPaint`. Verify by render. Related: a hidden child in an N-button variant reserves its slot and draws the visible button at the hidden one's dimensions (clipped/truncated, reads correct); cure by switching to the right-count variant, not override.

## When setProperties writes but nothing renders

- **orphaned-component-props-no-render** — The prop is defined but bound to no node; the real text renders through a NESTED INSTANCE with its own prop key. Compare the target node's `componentPropertyReferences` with the prop key; workaround (test frames) is `setProperties` on the nested instance that actually renders the value. Proper fix: bind or delete the orphaned prop.
- **setproperties-orphaned-prop-silent-noop** — The target is a direct TEXT node with empty `componentPropertyReferences`. Find the real TEXT node and mutate `characters` directly: `getStyledTextSegments(['fontName'])` → `loadFontAsync` per segment → `characters = value`. (Autonamed text nodes, above, produce the identical symptom by a different cause.)
- **mega-component-non-text-variants-hide-nested-instance-with-own-property-key** — In a mega-component (`type` axis: table cell Text/Status/Progress/Link/…), top-level keys (`Title#256:0`) belong only to text/simple variants; others render via a nested instance with its own key (badge `Text#125:3`+`Type`, progress `Amount#281:3`, text-button `Text#147:1`). Outer `setProperties` then no-ops, leaving placeholders (`x%`, `Status`, `Label`). Read each non-trivial variant's inner structure once; cache and reuse the nested-instance/key mapping.

## Importing and resolving masters

- **local-unpublished-component-importbykeyasync-not-found-despite-matching-key** — `importComponentByKeyAsync`/`importComponentSetByKeyAsync` resolve only library-published components. Local ones throw `Component with key "..." not found` even when the key matches `node.key`. Use `getNodeByIdAsync(componentId)` or `getMainComponentAsync()`; this failure is not key drift.
- **importcomponentsetbykeyasync-required-for-set-level-key** — `search_design_system` with `assetType: "component_set"` returns the SET's key, which `importComponentByKeyAsync` (expects a variant's key) rejects as not found. Use `importComponentSetByKeyAsync(key)`, then pick the variant from `set.children` by `variantProperties`.
- **componentset-key-string-can-resolve-to-wrong-set-verify-via-live-instance** — A `componentSetKey` from one live instance can resolve in the next call to a different, similarly named set with a different schema, so `setProperties` fails "Could not find a component property". Resolve from a live instance in the current script — `(await getNodeByIdAsync(knownGoodId)).mainComponent.parent` (sync `.mainComponent` can be `null`; then `getMainComponentAsync()`) — or `.clone()` a correct neighbour instead of `createInstance()`. Same class as `verify-variable-ids-before-write` (core).
- **promotion-local-master-to-library-manual-step** — Copying a master to another file is manual UI copy-paste + manual Publish only; the API neither copies masters between files nor publishes (`clone` same-file; import-by-key is read-only reference). Pattern: user pastes + Publishes → agent verifies (nested source library, `resolved-instance-not-guarantee-correct-source-library` in `instances.md`; 0 local-token duplicates) → rebinds by keys.

## Converting, connectors and list walks

- **create-component-from-node-changes-own-id-preserves-children-ids** — `figma.createComponentFromNode(frame)` changes the node's own id (despite the docs' "preserving all of its properties and children") but keeps every child id. Before converting, collect connectors/references targeting the top-level id; afterwards retarget only those to the new `component.id`.
- **componenttoframe-manual-conversion-drops-visual-properties-not-just-fills** — No API turns COMPONENT into FRAME: new `createFrame`, copy properties, move children, delete old. Copying only auto-layout + fills silently loses `cornerRadius`/per-corner radii, `effects`, `strokes`/`strokeWeight`, `clipsContent` (defaults, no warning, screenshot still "broadly similar"). Same trap wrapping content in a new `createAutoLayout` wrapper. Copy the full visual set (deep-clone `effects`/`strokes` so `boundVariables` survive); compare against an untouched neighbouring example.
- **connector-endpoint-rejects-virtual-instance-descendant-node** — `connectorStart`/`connectorEnd` reject ids of virtual INSTANCE descendants (composite `I<instanceId>;<masterChildId>`), throwing `Invalid endpointNodeId`, even though they resolve via `getNodeByIdAsync`/`findOne`. Target the INSTANCE root id; the arrow pointing at the instance edge rather than an inner element is an expected limitation.
- **decorative-instance-siblings-break-type-only-filter** — A list container may hold decorative INSTANCE siblings (pointer cursor, hover illustration) that pass `n.type === 'INSTANCE'` but aren't list elements; walking them hits `null.componentProperties`. Filter by type AND specific component name; diagnose by comparing `children.map(c => ({name, type}))` with expectations first.

## Deleting and dissolving

- **accessing-property-on-removed-node-throws** — After `node.remove()`, any access to its properties throws `get_parent: The node with id "..." does not exist` rather than returning null — often on an innocent later `return`/logging line. Save id/name/flags into variables before removing; never read them off the removed node.
- **deleted-variant-lives-on-as-parentless-master-while-any-instance-points-at-it** — Deleting a variant doesn't destroy the master while an instance points at it: alive but parentless (`remote === false`, `parent === null`, no page), name flattened (`control/Input/Loading`); showcases render N+1 cells. Walk parents to root — top not `DOCUMENT` = phantom. Check showcases by master name, not screenshot. Remove the last instance; GC collects it.
- **deleting-a-component-property-resets-every-instance-override** — Deleting a property resets every instance override to default — the override was stored as the property value (26 properties deleted across three components rewrote 21 instances). Snapshot all instances (`getInstancesAsync()`: texts, hidden names) before `deleteComponentProperty`; re-apply via nested nodes.
- **component-properties-are-owned-by-the-set-dissolving-it-drops-them** — Properties belong to the SET, not the variant. Dissolving it (last variant moved out, empty set auto-deletes) drops all properties (survivor's definitions `{}`) while instance content survives as node overrides — mirror trap of the rule above. Re-create properties on the survivor, re-wire references.
- **emptied-component-set-deletes-itself-mid-script** — An emptied COMPONENT_SET deletes itself mid-script. Read `description`, `x`, `y` and anything else needed before moving variants out; touching it afterwards throws `The node with id "…" does not exist`. Same mechanism as a GROUP losing its last child (see `group-auto-dissolves-on-last-child-removal-remove-call-throws` in `layout-and-geometry.md`).

## Detail Files

Full rules — symptoms, diagnostic code, examples. Open with `muse.read` when a condensed rule is not enough:

- `~/workspace/custom-skills/figma-plugin-api-rules/references/components-sets-creation-and-cloning.md` — extending, `combineAsVariants`, resizing/1×1 screenshot, variant-name errors, cloning in, text autonaming.
- `~/workspace/custom-skills/figma-plugin-api-rules/references/components-properties-and-references.md` — keys/definitions/references, INSTANCE_SWAP, slot swaps, fresh-instance defaults, `isExposedInstance`.
- `~/workspace/custom-skills/figma-plugin-api-rules/references/components-setproperties-side-effects.md` — silent variant-switch side effects; orphaned/nested/mega-component props that write but don't render.
- `~/workspace/custom-skills/figma-plugin-api-rules/references/components-import-conversion-deletion.md` — import-by-key, wrong-set resolution, promotion, conversion, connectors, deletion/dissolving.

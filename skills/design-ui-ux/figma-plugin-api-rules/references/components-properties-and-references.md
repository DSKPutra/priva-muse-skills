# Component properties, keys and references — full rules

Open for property keys/definitions/references, INSTANCE_SWAP, variant-slot swaps, fresh-instance defaults, and `isExposedInstance`, with code.

Detail for `components-and-variants.md`; rule slugs match that document.

### variantoptions-ceiling-check-first
**Principle:** Before designing for N slots/states check the real ceiling of the DS component's variants via `componentPropertyDefinitions[prop].variantOptions` — the needed variant may not exist, and the compromise (what to drop) must be chosen BEFORE assembly, not after.
```js
// Before designing N icons in a cell — check the real variant ceiling
const defs = cellComponentSet.componentPropertyDefinitions;
return defs['type'].variantOptions; // ['Text','Status',...,'3-actions','2-actions','1-action',...]
// 4-actions is absent — find the compromise (which icon to drop) BEFORE assembly, not after
```

### variant-swap-reveals-extra-slots-avoids-instance-insertion
**Principle:** When one more element (a button/field) must be added inside an INSTANCE boundary and a direct structural insertion (`insertChild`/`appendChild`) fails with `Cannot move node. New parent is an instance or is inside of an instance` — before detaching (see `nested-instance-boundaries-need-individual-detach` in `instances.md`), check the `componentPropertyDefinitions` of the nearest variant component for an axis with MORE slots (e.g. `Actions: Single|Double|Triple` on the wrapper over the buttons). If such a variant exists, `instance.setProperties({Actions:'Double'})` gives 2 ready button slots (initially with the master's placeholder content — `Label`/`Icon/asterisk`) WITHOUT a single structural mutation inside the instance — all that remains is configuring each slot (`setProperties` on Style/Size/Type + retext + INSTANCE_SWAP icons).
**Symptom:** the first instinct — detach the component to insert the button by hand — works, but loses the DS link and requires manual layout/spacing from scratch.
**Pattern:** before a detach — `(await instance.getMainComponentAsync()).parent` (if a `COMPONENT_SET`) → `.componentPropertyDefinitions` → look for a VARIANT axis with numeric/count-like values (`Single/Double/Triple`, `1-action/2-action/3-action`, etc.). If found — swap, don't detach.
```js
const actionsGroup = navBar.findOne(n => n.name === 'actions group');
const mainComp = await actionsGroup.getMainComponentAsync();
const compSet = mainComp.parent; // COMPONENT_SET, componentPropertyDefinitions.Actions.variantOptions = ['Double','Single','Triple']
actionsGroup.setProperties({ Actions: 'Double' }); // now 2 ready button slots, not 1
const buttons = actionsGroup.children.filter(c => c.name === 'button');
buttons[1].setProperties({ Style: 'Fill', Size: 'XS', Type: 'Primary', State: 'Default' }); // configure the new slot
```

### fresh-createinstance-boolean-props-default-to-master-not-to-known-good-usage
**Principle:** `variantComponent.createInstance()` yields an instance with its boolean component properties (`Show X`, `Show Y`) in the master component's DEFAULT state — if somewhere in the file a "canonical" instance of the same variant combination already exists with those properties overridden (e.g. `Show Title=false` to show only the secondary text slot), a fresh `createInstance` doesn't inherit that and renders both text slots visible (or another default combination), even if the component is in practice meant to have one active text slot.
**Symptom:** a new clone of a component with 2+ text children (e.g. `Title`+`Subtitle`) shows an extra text/label that the existing "exemplary" instances of the same component on the page don't have.
**Pattern:** before writing text into such a component — compare the fresh instance's boolean component properties with ANY existing reference instance of the same variant combination (`referenceInstance.componentProperties`), and explicitly duplicate the same `setProperties({...})`, rather than relying on the master's default. Don't guess which text child is "primary" by layer name (`Title` is often not the visible one — see `references/text-and-styles.md` about the hidden `Title` vs the visible `Subtitle` of a `Hint` component).
```js
const reference = await figma.getNodeByIdAsync(knownGoodInstanceId);
const refProps = Object.fromEntries(Object.entries(reference.componentProperties).map(([k,v]) => [k, v.value]));
const fresh = variantComponent.createInstance();
fresh.setProperties({ 'Show Title#1371:9': refProps['Show Title#1371:9'] }); // don't trust the master's default
```

### addcomponentproperty-lookup-real-key
**Principle:** `addComponentProperty` doesn't return the final prop ID — after the call read `componentPropertyDefinitions` and find the real key by name prefix: `Object.keys(defs).find(k => k.startsWith('PropName'))`.

### setproperties-key-formats
**Principle:** `setProperties` accepts shorthand keys only for VARIANT properties (`'Status': 'active'`); TEXT and BOOLEAN require the full key with a suffix (`'Title#191:0'`).
**Pattern:** the reliable pattern: first read `componentPropertyDefinitions` and find the current key by prefix (`Object.keys(defs).find(k => k.startsWith('Title'))`).
```js
// Inspection first → get the current keys
const defs = set.componentPropertyDefinitions;
const titleKey = Object.keys(defs).find(k => k.startsWith('Title'));
inst.setProperties({ [titleKey]: 'Heading', 'Status': 'active' });
```

### setproperties-variant-value-case-sensitive
**Principle:** VARIANT prop values in `setProperties` are case-sensitive and must literally match the CS variant names — before a write read `componentPropertyDefinitions[*].variantOptions` and use exactly those strings, without assumptions about case.
**Symptom:** the error "Unable to find a variant with those property values" on a wrong-case value (e.g. `'default'` instead of `'Default'`).
**Pattern:** the verify pattern: filter `componentPropertyDefinitions` by `type === 'VARIANT'` and take `variantOptions` as the only source of allowed values.
```js
// ❌ WRONG — fails silently/throws
btnInst.setProperties({
  'Variant': 'clear',
  'Color': 'neutral',
  'Size': 'sm',
  'State': 'default'  // lowercase — will NOT find the variant with State=Default
});
// Error: "Unable to find a variant with those property values"

// ✅ RIGHT — exact case match
btnInst.setProperties({
  'Variant': 'clear',
  'Color': 'neutral',
  'Size': 'sm',
  'State': 'Default'  // capitalised as in the CS variant names
});

// Verify pattern (mandatory before a write):
Object.entries(cs.componentPropertyDefinitions)
  .filter(([k, v]) => v.type === 'VARIANT')
  .map(([k, v]) => ({ prop: k, options: v.variantOptions }));
// → { prop: 'State', options: ['Default', 'Hover', 'Pressed', 'Disabled', 'Loading'] }
// Use EXACTLY these strings in setProperties.
```

### setproperties-partial-axis-combination-missing
**Principle:** A multi-axis component set defines only the actually needed axis combinations (not the full Cartesian product) — `setProperties` changing one VARIANT axis fails with `Unable to find a variant with those property values` if the resulting combination with the current values of the other axes doesn't exist.
**Symptom:** `Unable to find a variant with those property values` with a valid value of the axis itself.
**Pattern:** before `setProperties` read `set.children.map(v => v.name)` (the really existing combinations), find a variant with the needed value of the sought axis, and pass ALL its axes in one call rather than changing one at a time.
```js
// ❌ fails — "Expanded=No, Sub-items=1" doesn't exist as a combination in this CS
item.setProperties({ Expanded: 'No' }); // Sub-items stays '1' from the previous state

// ✅ first check the really existing variants
const existing = set.children.filter(v => v.name.includes('Expanded=No')).map(v => v.name);
// → ["Expanded=No, Sub-items=3, State=Default", "Expanded=No, Sub-items=3, State=Selected"]
// Sub-items=3 is the only valid value at Expanded=No for this CS

// ✅ pass all matching axes in one call
item.setProperties({ Expanded: 'No', 'Sub-items': '3', State: 'Default' });
```

### numeric-variant-prop-position-mismatch
**Principle:** A numeric VARIANT prop value (e.g. `Selected: '7'`) needn't correspond 1:1 to the element's visual position in a list — after `setProperties` find the real child with the needed value in its own `componentProperties` (e.g. `State.value === 'Selected'`) and check its text label by fact, rather than counting by the order of text nodes.
**Symptom:** setting a number counted by the order of labels in the tree highlights the wrong item (hidden/duplicated labels give a deceptive traversal order).

### componentpropertydefinitions-throws-on-variant-component-use-parent-set
**Principle:** `variantComponent.componentPropertyDefinitions` throws if called on a SPECIFIC variant component (a child inside a COMPONENT_SET) — definitions are read only from the COMPONENT_SET itself (the parent) or from a non-variant COMPONENT.
**Symptom:** `Error: in get_componentPropertyDefinitions: Can only get component property definitions of a component set or non-variant component` — fails atomically, rolling back the whole script (including mutations already made in the same call).
**Pattern:** `const defs = variantComponent.parent.componentPropertyDefinitions;` (when `variantComponent.parent.type === 'COMPONENT_SET'`), not `variantComponent.componentPropertyDefinitions` directly. Practically — keep the imported SET itself at hand (not only the chosen variant), precisely for this field.

### componentpropertyreferences-visible-no-negation
**Principle:** `componentPropertyReferences.visible` doesn't support negation — for inverted visibility create two separate boolean props.

### componentpropertyreferences-scope-limited-to-visible-characters-instance-swap
**Principle:** `componentPropertyReferences` supports binding only for `visible` / `characters` / instance-swap — effects like a font swap, a transparent background, opacity are NOT bindable through this mechanism, even if a boolean component property was created for them.
**Symptom:** a boolean-toggled effect is needed (e.g. "Mono" / "Grouped" / "Apply Disabled" — a font change, a transparent background), but it can't be bound via `componentPropertyReferences` directly.
**Pattern:** implement such effects as a VARIANT axis (`false`/`true` as variant values), not as a native BOOLEAN component property with a direct `componentPropertyReferences` binding.

### api-created-frames-block-component-property-references
**Principle:** `componentPropertyReferences` can't be set on frames created via the API (`createFrame`/`createAutoLayout`) — the attempt throws "Can only set component property references on symbol sublayer".
**Pattern:** keep the binding on the component's original child node (the symbol sublayer), and control visibility/structure by hand (e.g. collapsing a HUG frame — see `createautolayout-default-size-hug-collapse` in the core SKILL.md), not via `componentPropertyReferences` on an API-created container.

### instance-swap-property-syntax
**Principle:** An INSTANCE_SWAP prop is created as `addComponentProperty(name, 'INSTANCE_SWAP', defaultNodeId, { preferredValues: [{type:'COMPONENT', key:'…'}] })` and bound via `inst.componentPropertyReferences = { mainComponent: 'Prop#xx:y' }`.
```js
set.addComponentProperty('mainComponent', 'INSTANCE_SWAP', defaultNodeId, {
  preferredValues: [{ type: 'COMPONENT', key: '...' }]
});
inst.componentPropertyReferences = { mainComponent: 'Prop#xx:y' };
```

### exposedinstance-does-not-surface-nested-props-to-parent-componentproperties
**Principle:** `nestedInstance.isExposedInstance = true` (the documented official API for "Nested instances" — the component properties of a nested instance are "surfaced" to the containing instance's level) **does not make** the prop available via `parentInstance.componentProperties`/`setProperties` on a freshly created instance of the parent — tested empirically: after setting the flag on a nested instance inside a master component, `parentComponent.componentPropertyDefinitions` doesn't change, and `freshInstance.componentProperties` contains the nested instance's prop neither under its original key nor under any new one.
**Symptom:** the official docs and the d.ts state outright "these nested instances' component properties will be visible at the top level" — yet a programmatic check (`createInstance` → `.componentProperties`) shows no new prop; the feature probably concerns only the display in Figma's UI properties panel on MANUAL selection of an instance, not the programmatic API contract.
**Pattern:** don't rely on `isExposedInstance` as a way to surface a nested instance's TEXT/BOOLEAN prop as a top-level prop of the parent programmatically. The working substitute — find the needed nested instance directly (`parentInstance.findOne(n => n.name === 'NestedName' && n.type === 'INSTANCE')`) and call `.setProperties({...})` ON IT, using its OWN property key (the same one visible in `nestedInstance.componentProperties` on inspection) — this works reliably regardless of `isExposedInstance`. Nor can `componentPropertyReferences` be set directly on the nested instance itself (`Unrecognized key(s) in object` when trying to map it straight onto a foreign key), let alone on a TEXT sublayer INSIDE the instance (`Cannot set component property references on instance sublayer`) — the only working way to "parameterise a nested instance from outside" is a pointwise `setProperties` on the instance itself at every place of use, not a single prop binding on the parent.
```js
// ❌ doesn't work as expected — the prop doesn't appear on parentInstance
nestedClearButtonInstance.isExposedInstance = true;
// parentComponent.componentPropertyDefinitions — unchanged
// freshParentInstance.componentProperties — no new key

// ✅ the working pattern — find and configure the nested instance pointwise in every Tests/composition case
const clearInst = filterFooterInstance.findOne(n => n.name === 'Clear' && n.type === 'INSTANCE');
clearInst.setProperties({ 'Label#4074:0': 'Cancel' }); // the nested Button instance's own native key
```

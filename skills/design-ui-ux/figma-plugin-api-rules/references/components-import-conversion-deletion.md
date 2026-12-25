# Importing, converting, deleting and dissolving — full rules

Open for import-by-key failures, wrong-set key resolution, component/frame conversion, connectors to instances, deleted variants/properties, and dissolving a set.

Detail for `components-and-variants.md`; rule slugs match that document.

### promotion-local-master-to-library-manual-step
**Principle:** Copying a component master (with variants/props/nested library instances) into another file is possible ONLY by manual copy-paste in the Figma UI (preserves the structure + relinks the subscribed nested instances) + a manual Publish — the Plugin API neither copies masters between files nor publishes (`clone` — same-file only; `importComponentByKeyAsync` — only a read-only reference to an already published component). Pattern: the user pastes + Publishes → the agent verifies (the source library of nested instances — see `resolved-instance-not-guarantee-correct-source-library` in `instances.md`; 0 local-token duplicates) → the agent rebinds by keys.

### local-unpublished-component-importbykeyasync-not-found-despite-matching-key
**Principle:** `figma.importComponentByKeyAsync(key)` / `importComponentSetByKeyAsync(key)` resolve ONLY components published to a team library — on a component living locally in the current file (never published as a library one) they throw `Error: Component with key "..." not found`, even if the passed `key` literally matches the live node's `node.key` (Figma assigns a `key` to every component regardless of publication, but the import-by-key method ignores that fact). For local components the right access is a direct `figma.getNodeByIdAsync(componentId)` (the id, not the key) or `instance.getMainComponentAsync()` from an existing instance.
**Symptom:** a read-only sanity check ("verify that all needed DS keys still import") fails on specific keys, although the same keys, re-obtained via `chipInstance.getMainComponentAsync()` on a live instance of the same component, match the expected ones 1:1 — creating a false impression of "the key went stale/drifted", while the key is right; it's the import method that's unsuitable for unpublished components.
**Pattern:** before treating a key-based sanity check as a failure (drift / a plan error) — determine whether the component is local or library: if it's used somewhere on the canvas as an INSTANCE, obtain it via `existingInstance.getMainComponentAsync()` and compare `.key`/`.id` directly instead of retrying the import by key.
```js
// ❌ throws "Component with key ... not found" — the component is local, unpublished
const chipComp = await figma.importComponentByKeyAsync('component-key-placeholder');

// ✅ the same component, accessed directly by the live node's id (or via an existing instance)
const chipComp = await figma.getNodeByIdAsync('116:790');
// or: (await existingChipInstance.getMainComponentAsync()).key === 'component-key-placeholder' // confirms the match
```

### importcomponentsetbykeyasync-required-for-set-level-key
**Principle:** `search_design_system` for assets with `assetType: "component_set"` returns the `componentKey` of the SET itself — that key doesn't resolve via `figma.importComponentByKeyAsync` (which expects the key of a specific variant component); a separate `figma.importComponentSetByKeyAsync(key)` is needed.
**Symptom:** `Error: Component with key "..." not found` — while the same key is visible in `search_design_system` as a valid existing asset with `assetType: "component_set"`.
**Pattern:**
```js
// ❌ fails — this is a COMPONENT_SET key, not a single variant's
const comp = await figma.importComponentByKeyAsync(setKeyFromSearch);

// ✅ for component_set assets — a separate method; returns a ComponentSetNode with all variant children
const set = await figma.importComponentSetByKeyAsync(setKeyFromSearch);
const target = set.children.find(c => c.variantProperties.State === 'Default'); // pick the needed variant from the set
```

### componentset-key-string-can-resolve-to-wrong-set-verify-via-live-instance
**Principle:** A `componentSetKey` read from ONE live instance (`instance.mainComponent.parent.key`) and then passed into `figma.importComponentSetByKeyAsync(key)` in the NEXT call may resolve to a DIFFERENT component set with a different property schema — not the one the key was read from. The same class of problem as `verify-variable-ids-before-write` in the core SKILL.md (for variables), but here confirmed for component keys too: two different components with similar naming ("Input") in one file can return indistinguishable-looking keys in different read contexts, and `importComponentSetByKeyAsync` on such a key silently gives the "neighbouring" set with a different `componentPropertyDefinitions` (different variant axes, the expected TEXT property missing).
**Symptom:** `instance.setProperties({'Text in field#3533:0': '...'})` on an instance created from `importComponentSetByKeyAsync(key).children.find(...)` fails with `Could not find a component property with name: 'Text in field#3533:0'` — while THE SAME key, read from an instance of that needed component already on the canvas, shows exactly that property in `componentPropertyDefinitions`. Digging shows different `componentSetId`s / different `variantOptions` (e.g. an extra `label` axis or a missing `Error` State variant) with a formally identical key string.
**Pattern:** for a component already used somewhere in the file (almost always the case for form fields/inputs/buttons) — don't trust a key obtained in a previous call; instead of `importComponentSetByKeyAsync(key)` resolve the set directly from a LIVE instance in the CURRENT script: `(await figma.getNodeByIdAsync(knownGoodInstanceId)).mainComponent.parent` (the synchronous `.mainComponent` sometimes returns `null` for not-yet-loaded nodes — then `await instance.getMainComponentAsync()`). Even more reliable, when a neighbouring instance of the same component is cloned/used in the current script anyway — just `.clone()` it instead of `master.createInstance()`: cloning an instance doesn't depend on key resolution at all.
```js
// ❌ a key inherited from a past read call — may point elsewhere
const inputSet = await figma.importComponentSetByKeyAsync('component-set-key-placeholder');
inst.setProperties({ 'Text in field#3533:0': '...' }); // Error: property not found

// ✅ resolve from a live, definitely correct instance right in this script
const knownGoodInst = await figma.getNodeByIdAsync('4059:3810'); // a known correct node on the confirmation form
const inputMaster = await figma.getNodeByIdAsync(knownGoodInst.mainComponent.id); // or .mainComponent directly
const inst2 = inputMaster.createInstance();
inst2.setProperties({ 'Text in field#3533:0': '...' }); // works
```

### create-component-from-node-changes-own-id-preserves-children-ids
**Principle:** `figma.createComponentFromNode(frame)` does NOT preserve the node's own id (despite the docs' wording "preserving all of its properties and children") — the top-level id changes to a new one (checked empirically: `idPreserved: false`), but the ids of ALL child nodes stay unchanged.
**Symptom:** existing connectors/references targeting the top-level id of the converted node stop resolving after conversion (a node with that id no longer exists) — while connectors targeting ANY child node of that frame keep working without edits.
**Pattern:** before conversion — collect the list of connectors/references targeting specifically the top-level id (not the children); after conversion — retarget only those to the new `component.id`; the child references needn't be touched.

### componenttoframe-manual-conversion-drops-visual-properties-not-just-fills
**Principle:** The Plugin API has no direct way to turn a `COMPONENT` into an ordinary `FRAME` — the working pattern: create a new `figma.createFrame`, copy the needed properties, move the children (`appendChild` in a loop), delete the old `COMPONENT`. Copying "the needed properties" is intuitively limited to the auto-layout config (`layoutMode` / sizing modes / padding / spacing) and `fills` — but `cornerRadius` / `topLeftRadius` & co / `effects` (shadows) / `strokes` / `clipsContent` stay on the OLD node and are **silently lost** unless copied explicitly: the new `FRAME` is created with defaults (`cornerRadius:0`, `effects:[]`); no warning or error occurs.
**Symptom:** the script runs without errors; `get_metadata` / `get_screenshot` right after the conversion look "broadly similar" (auto-layout, sizes, children — all in place), so the bug isn't caught by the usual post-mutation check — it's found only on a FRESH visual comparison with a reference, usually by a person noticing unprompted that the modals lost their radii and shadows. The same failure recurred INDEPENDENTLY on an adjacent technique — creating a new auto-layout `FRAME` wrapper (`figma.createAutoLayout`) around existing content (e.g. a "modal column" when splitting a frame into two columns) also requires manually carrying `cornerRadius` / `effects` / `clipsContent` over from the old container if the new wrapper MUST visually look like the former integral block — here too the default "transparent, no shadows, no radius" is silently substituted for the source's real style.
**Pattern:** on ANY manual rebuild of a container (component→frame conversion, wrapping existing content in a new auto-layout wrapper) — check not only the layout properties but the full visual set: `cornerRadius` (or the 4 corners if mixed), `effects` (shadows/blurs, including `boundVariables` inside — copy the object whole with `JSON.parse(JSON.stringify(...))`; the variable binding survives), `strokes` + `strokeWeight`, `clipsContent`. If a definitely correct NEIGHBOURING example of the same visual pattern (untouched by the conversion) is at hand — treat it as the source of truth and compare line by line, rather than relying on memory of what "should have been copied".
```js
// ❌ incomplete — only auto-layout + fills; the shadow/radius are lost silently
const frame = figma.createFrame();
frame.fills = comp.fills;
frame.layoutMode = comp.layoutMode; /* ...sizing modes... */

// ✅ the full set of visual properties — checked against a reference neighbouring node
frame.cornerRadius = reference.cornerRadius;
frame.effects = JSON.parse(JSON.stringify(reference.effects)); // boundVariables inside survive the cloning
frame.strokes = JSON.parse(JSON.stringify(reference.strokes));
frame.clipsContent = reference.clipsContent;
```

### connector-endpoint-rejects-virtual-instance-descendant-node
**Principle:** `connectorStart`/`connectorEnd` does NOT accept the id of a node that is a virtual descendant of an INSTANCE (a composite id of the form `I<instanceId>;<masterChildId>`, generated by instantiation) — even though the node really exists and resolves via `getNodeByIdAsync`/`findOne`. The setter throws `Error: in set_connectorEnd: Invalid endpointNodeId`, although exactly the same id reads without errors.
**Symptom:** a connector that used to target a child node of a FRAME (e.g. a "modal header" inside a flat FRAME, where the node was first-class — not virtual) breaks after the FRAME is replaced with an INSTANCE of the same component when trying to retarget to "the same" child node — because inside the INSTANCE it's now a virtual descendant, not a first-class node.
**Pattern:** a connector to an INSTANCE — target the root id of the INSTANCE itself (`instance.id`), not its inner child nodes. Visually the arrow points at the edge of the whole instance rather than a specific inner element (e.g. the header) — an expected limitation, not a script bug.
```js
// ❌ WRONG — a virtual descendant of the instance as the endpoint
const modalHeader = instance.findOne(n => n.name === 'modal header'); // resolves fine
connector.connectorEnd = { endpointNodeId: modalHeader.id, magnet: 'TOP' }; // Error: Invalid endpointNodeId

// ✅ RIGHT — the instance root as the endpoint
connector.connectorEnd = { endpointNodeId: instance.id, magnet: 'TOP' };
```

### decorative-instance-siblings-break-type-only-filter
**Principle:** A list container (e.g. the action menu with the menu-item component items) may contain decorative INSTANCE siblings (a pointer cursor for a screenshot, a hover illustration, etc.) that pass the `n.type === 'INSTANCE'` filter but aren't logical list elements — accessing their nested structure (`item.findOne(n => n.name === 'item-action')`) returns `null` and crashes the script on an attempt to read `componentProperties`. Filter by type **AND** by the specific component name (`n.type === 'INSTANCE' && n.name === 'item-action+divider'`), not by type alone.
**Symptom:** `TypeError: cannot read property 'componentProperties' of null` while walking a supposedly homogeneous list of INSTANCE children; the number of found "elements" is 1 more than expected.
**Pattern:** diagnosis — compare the actual `children.map(c => ({name, type}))` with the expectation BEFORE filtering; decoy nodes are usually named descriptively ("Cursors / Pointer", "Tooltips") and sit in the tree next to the real elements of the same type.
```js
// ❌ WRONG — catches the decoy instance "Cursors / Pointer" along with the 3 real items
const items = menu.children.filter(n => n.type === 'INSTANCE');
// items.length === 4; one of them holds no 'item-action' → null.componentProperties on the walk

// ✅ RIGHT — filter by type AND by name
const items = menu.children.filter(n => n.type === 'INSTANCE' && n.name === 'item-action+divider');
```

### accessing-property-on-removed-node-throws
**Principle:** After `node.remove()` the node ceases to exist in the document — any subsequent access to its properties (`.parent`, `.x`, `.children`, etc.) in the same script throws `get_parent: The node with id "..." does not exist` (or the analogous error for another property), rather than returning `null`/`undefined`. If after a conditional `remove` you need to return a flag/data about what was removed — save the needed value (id, name, a factory flag) into a variable BEFORE calling `remove`; don't read it off the already-removed node in the `return`.
**Symptom:** the script fails not at the `remove` itself but later — on an innocent-looking `return`/logging line where the script tries to read `.parent` or another property of a node removed conditionally a few lines earlier.
```js
// ❌ WRONG — remove() ran, then return reads .parent of the removed node
let wrapperRemoved = false;
if (wrapperParent.children.length === 0) {
  wrapperParent.remove();
  wrapperRemoved = true;
}
return { wrapperRemoved: wrapperParent.parent === null }; // Error: node does not exist

// ✅ RIGHT — the boolean flag computed once, before remove(); the node isn't touched again
let wrapperRemoved = false;
if (wrapperParent.children.length === 0) {
  wrapperParent.remove();
  wrapperRemoved = true;
}
return { wrapperRemoved }; // just a variable, not a repeat access to the node
```

### deleted-variant-lives-on-as-parentless-master-while-any-instance-points-at-it
**Principle:** Deleting a variant from a COMPONENT_SET doesn't destroy the master while at least one instance points at it — the node stays alive but **parentless**: `getMainComponentAsync` returns a valid COMPONENT, `m.remote === false`, while walking `m.parent` immediately gives `null`, and it's on no page. Its name meanwhile flattens (`control/Input/Loading` instead of `Loading` inside the set), so in logs and dumps it looks like a separate component, not a deleted variant.
**Symptom:** after a variant cleanup the set shows N states while a showcase/spread keeps rendering N+1 — the extra cell looks perfectly normal. The reverse of the same: a "find the component by name" script finds `control/Input/Loading` through an instance but finds it on no page, and it's easy to conclude "the variant was pulled out of the set by hand", while it was deleted. Another consequence: `set.children.length` and the actual number of live masters diverge, and there is no `getLocalTextStyles`-like summary for components, so the discrepancy isn't highlighted by anything.
**Pattern:** distinguish "pulled out of the set" from "deleted" by the parent, not the name: walk up from the master to the root and check that the top node is a `DOCUMENT`. Check showcases by reading the master's name for every cell, not by screenshot. To kill the phantom — remove the last instance (after that the node is collected by the garbage collector by itself).
```js
// a live master vs the phantom of a deleted variant
const m = await inst.getMainComponentAsync();
let root = m; while (root.parent) root = root.parent;
const phantom = root.type !== 'DOCUMENT';   // the master is deleted; only this instance holds it
```

### deleting-a-component-property-resets-every-instance-override
**Principle:** Deleting a component property resets every instance's override to the component default. Removing 26 TEXT and BOOLEAN properties across three components rewrote 21 instances: a mandatory notice started reading "Unanswered letters", a per-day chart tooltip started showing per-pair figures, hidden rows and switched-off swatches became visible again. The override was *stored as the property value*, so deleting the property deleted the value with it.
**Pattern:** snapshot every instance's content before deleting a property, then re-apply it by editing the nested nodes.
```js
// Snapshot BEFORE any deleteComponentProperty call — after it, the values are gone.
const snap = [];
for (const i of await comp.getInstancesAsync())
  snap.push({ inst: i, texts: i.findAll(n => n.type === 'TEXT').map(t => t.characters),
              hidden: i.findAll(n => n.visible === false).map(n => n.name) });
```

### component-properties-are-owned-by-the-set-dissolving-it-drops-them
**Principle:** Properties are owned by the `COMPONENT_SET`, not by the variant. Dissolving a set — moving the last variant out to the page so the empty set auto-deletes — drops all of its properties; `componentPropertyDefinitions` on the surviving component comes back `{}`. Instance *content* survives this one (overrides degrade into plain node overrides), which makes the two traps easy to confuse with `deleting-a-component-property-resets-every-instance-override`: one keeps the content and loses the API, the other loses the content.
**Pattern:** re-create the properties on the standalone component and re-wire `componentPropertyReferences`.

### emptied-component-set-deletes-itself-mid-script
**Principle:** An emptied `COMPONENT_SET` deletes itself mid-script. Read `description`, `x`, `y` and anything else you need off the set *before* moving variants out; touching it afterwards throws `The node with id "…" does not exist`. The same mechanism as a GROUP losing its last child (see `group-auto-dissolves-on-last-child-removal-remove-call-throws` in `layout-and-geometry.md`).

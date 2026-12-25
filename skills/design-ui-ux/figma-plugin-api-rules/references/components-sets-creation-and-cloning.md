# Creating, combining and cloning component sets — full rules

Open for combineAsVariants, variant grid/resizing, cloning a variant into a set, inconsistent variant names, or deciding boolean overlay vs variant axis.

Detail for `components-and-variants.md`; rule slugs match that document.

### convention-discovery-before-extending-component
**Principle:** Before extending a component or adding a variant — check how it's already done in the DS file (variant properties of neighbouring components, the naming convention of inner nodes, which semantic variables are used, the format of the Tests block). The file's convention outranks general best practices; 30 seconds of read-only inspection save hours of rework.

### pattern-a-overlay-vs-pattern-b-variant-axis
**Principle:** A state that changes only decoration (a badge, a checkmark, a highlight) — a BOOLEAN property + an ABSOLUTE overlay layer (Pattern A); start a new VARIANT axis only when the state changes the structure/layout of the children (Pattern B). Fewer axes — less COMPONENT_SET combinatorics.
**Pattern:** before adding an axis: "does the children's structure change?" No → BOOLEAN + overlay; yes → VARIANT.

### file-wide-component-search-via-root-children
**Principle:** Do the "does the component exist in the file" check via `search_design_system` + a loop over `figma.root.children` (all pages), not `page.findAll` — the component may live on another page; a single-page search gives a false "no".

### combineasvariants-requires-component-not-frame
**Principle:** `figma.combineAsVariants(nodes, parent)` throws `Cannot move node. A COMPONENT_SET node cannot have children of type other than COMPONENT` if the passed nodes are ordinary FRAMEs (e.g. assembled by hand via `figma.createAutoLayout`) rather than COMPONENTs. Before combining, convert each FRAME candidate via `figma.createComponentFromNode(frame)` — after which combineAsVariants accepts the result (the converted node's own id changes; see `create-component-from-node-changes-own-id-preserves-children-ids`).
**Symptom:** `Error: in combineAsVariants: Cannot move node. A COMPONENT_SET node cannot have children of type other than COMPONENT` — fails even when the nodes' structure/content is fully ready.
```js
// ❌ WRONG — c1..c4 are FRAMEs (from figma.createAutoLayout())
const set = figma.combineAsVariants([c1, c2, c3, c4], page); // Error

// ✅ RIGHT — convert to COMPONENT before combining
const comp1 = figma.createComponentFromNode(c1);
const comp2 = figma.createComponentFromNode(c2);
const comp3 = figma.createComponentFromNode(c3);
const comp4 = figma.createComponentFromNode(c4);
const set = figma.combineAsVariants([comp1, comp2, comp3, comp4], page);
```

### combineasvariants-reapply-hug
**Principle:** After `combineAsVariants` you must re-set `layoutSizingVertical = 'HUG'` on every variant and on all nested auto-layout containers.
**Symptom:** the variants get a height of ≈ 0.

### combineasvariants-auto-positions-siblings-side-by-side
**Principle:** `figma.combineAsVariants([comp1, comp2,...], parent)` automatically lays the passed COMPONENT nodes out side by side along x (in array order, without overlap) inside the resulting COMPONENT_SET — it doesn't leave them at their original/overlapping coordinates. Hence, per `component-set-no-autoresize`: the set's `resize` must be computed from the actual bounding box of ALL children (`Math.max(...children.map(v => v.x + v.width))`), not from the width of one (e.g. the first/original) variant — otherwise the set's frame clips all variants but the first on render, although structurally (`get_metadata`) everything is correct.
**Symptom:** `get_screenshot` on a COMPONENT_SET after `resize(singleVariantWidth, maxHeight)` shows only the first (leftmost) variant — the second/third physically exist per `get_metadata` (correct x/y/width, e.g. x=378 for the second with a first-variant width of 338), but are visually clipped by the set's own boundary.
**Pattern:**
```js
const set = figma.combineAsVariants([comp1, comp2], parent);
// ✅ compute the resize from fact, not from one variant's width
const maxRight = Math.max(...set.children.map(v => v.x + v.width));
const maxBottom = Math.max(...set.children.map(v => v.y + v.height));
set.resize(maxRight, maxBottom);
```

### component-set-no-autoresize
**Principle:** A COMPONENT_SET doesn't auto-resize to its children after manual positioning of variants — after combine call `set.resize(W, H)` explicitly.

### component-set-appendchild-manual-grid
**Principle:** Adding variants to an existing COMPONENT_SET via `set.appendChild(clone)` triggers no auto-reflow and no auto-resize of the parent — compute the grid by hand, set `child.x/y`, then `set.resize(W, H)`.

### component-set-none-layout-appendchild-stale-bounds-1x1-screenshot
**Principle:** `component-set-no-autoresize` applies not only after `combineAsVariants` but also to a plain `cs.appendChild(newVariant)` on an existing `COMPONENT_SET` with `layoutMode='NONE'` — if the new variant is positioned (x/y) outside the current `cs.width`/`cs.height`, the CS doesn't recompute its bounds by itself. The symptom is far more serious than simple visual clipping: `get_screenshot` on the NEW child node ITSELF (not the CS) returns a **degenerate 1×1 px PNG without a single error**, while `get_metadata` / a direct property read of the node (`visible:true`, correct `x/y/width/height`, a correct children structure) looks perfectly normal — the bug can't be caught by a structural read, only by a screenshot.
**Symptom:** a just-created, correctly filled (checked via `get_metadata`) variant returns `{"width":1,"height":1}` on `get_screenshot`, although its real `width`/`height` (e.g. 60×60) is correct in the structure.
**Pattern:** right after `cs.appendChild(newVariant)` on a CS with `layoutMode==='NONE'` — recompute and apply the actual bbox BEFORE the first screenshot attempt:
```js
const maxRight = Math.max(...cs.children.map(v => v.x + v.width));
const maxBottom = Math.max(...cs.children.map(v => v.y + v.height));
cs.resizeWithoutConstraints(maxRight + pad, maxBottom + pad);
```

### componentset-no-fills-strokes
**Principle:** A COMPONENT_SET is a structural container for variants and should have no fills/strokes: a hard-coded fill or stroke on it is visually covered by the variants but pollutes the component and can give unexpected rendering in edge cases.
**Pattern:** on inspection check `cs.fills.length` and `cs.strokes.length`; fix — `cs.fills = []; cs.strokes = [];`

### variant-size-unstable-between-sessions
**Principle:** The sizes of HUG variants are unstable between sessions — Figma recomputes HUG on the next file open; what was "fitted" by eye isn't to be considered pinned.
**Symptom:** the COMPONENT_SET aligned yesterday came apart today without anyone's edits.

### componentpropertydefinitions-existing-errors
**Principle:** `componentPropertyDefinitions` / `componentProperties` fail with "Component set has existing errors" if the variant matrix is inconsistent — all variants of a CS must declare the same set of `Key=Value` properties in their names.
**Symptom:** the error "Component set has existing errors" when reading `componentPropertyDefinitions`; the typical case — a new variant added with a new dimension absent from the old variants' names.
**Pattern:** diagnosis — compare the key sets in all variants' names; fix — rename the "old" variants, adding the missing dimension.
```js
// Diagnosis: find the variants missing the needed dimension
const cs = await figma.getNodeByIdAsync('SET_ID');
const allKeys = new Set();
cs.children.forEach(v => v.name.split(', ').forEach(p => allKeys.add(p.split('=')[0])));
const broken = cs.children.filter(v => {
  const keys = v.name.split(', ').map(p => p.split('=')[0]);
  return [...allKeys].some(k => !keys.includes(k));
});
// broken[] — the variants lacking dimensions

// Fix: add the missing dimension to the name
for (const v of broken) v.name = 'Variant=field, ' + v.name;
// After the rename componentPropertyDefinitions works again
```

### clone-variant-lands-on-page
**Principle:** `clone` of a variant inside a COMPONENT_SET creates the copy as a sibling at the set's parent level (usually the PAGE), not inside the CS — the clone becomes a variant only after an explicit `cs.appendChild(clone)`, after which the variantOptions update automatically from the clone's name.
**Symptom:** after `clone` `cs.children.length` doesn't change; the clone hangs on the page as a standalone COMPONENT.
**Pattern:** clone → set a name by the `Prop=Value,...` convention → `cs.appendChild(clone)` → set x/y inside the set.
```js
// ❌ WRONG — the clone is on the PAGE, not in the CS
const clone = accentVariant.clone();
clone.name = 'Size=md, Variant=theme, State=Off';
// cs.children.length → unchanged!

// ✅ RIGHT — explicit addition to the CS
const clone = accentVariant.clone();
clone.name = 'Size=md, Variant=theme, State=Off';
cs.appendChild(clone);   // ← mandatory
clone.x = targetX;
clone.y = targetY;
// cs.componentPropertyDefinitions['Variant'].variantOptions → now includes 'theme'
```

### componentpropertyreferences-lost-on-variant-copy
**Principle:** `componentPropertyReferences` aren't copied when duplicating a variant inside an existing COMPONENT_SET — the copy's nodes lose their binding to the properties, and `setProperties` on instances updates `componentProperties` while the render stays at the default.
**Symptom:** the API shows updated `componentProperties` while the rendered text doesn't change — the bug is visible only visually; the copied nodes' `componentPropertyReferences === {}`.
**Pattern:** restore by hand on every copied node: `node.componentPropertyReferences = { characters: 'Prop#id', visible: 'Prop#id' }`.
```js
// For a text node with a characters prop:
msgNode.componentPropertyReferences = { characters: 'Message#796:0' };

// For any node with a visible prop:
actionNode.componentPropertyReferences = { visible: 'Has Action#796:1', characters: 'Action#796:2' };
dismissNode.componentPropertyReferences = { visible: 'Has Dismiss#796:3' };
```

### componentpropertyreferences-after-appendchild
**Principle:** `componentPropertyReferences` on the sublayer nodes of a cloned variant become available only after `cs.appendChild(clone)` — before the clone is registered in the COMPONENT_SET the assignment fails, although the refs aren't lost, just not yet registered.
**Symptom:** the error "Could not find a component property with name: '...#N:M'" when setting refs before appendChild.
**Pattern:** the order is strict: clone → `cs.appendChild(clone)` → `componentPropertyReferences = {...}`.
```js
// ❌ WRONG — setting refs before appendChild
const clone = variant.clone();
clone.name = 'Size=sm, Variant=theme, State=Off';
const titleNode = clone.findOne(n => n.name === 'Title' && n.type === 'TEXT');
titleNode.componentPropertyReferences = { visible: 'Has Title#89:0' }; // ERROR!

// ✅ RIGHT — appendChild first, refs after
const clone = variant.clone();
clone.name = 'Size=sm, Variant=theme, State=Off';
cs.appendChild(clone);   // this first
const titleNode = clone.findOne(n => n.name === 'Title' && n.type === 'TEXT');
titleNode.componentPropertyReferences = { visible: 'Has Title#89:0' }; // works
```

### createtext-autoname-breaks-name-wiring
**Principle:** A TEXT node without an explicitly set `name` is auto-named from its `characters` content, so subsequent wiring of `componentPropertyReferences` via `findOne(n => n.name === '...')` silently misses — set `name` right at master creation, before `clone`/`combineAsVariants` (only TEXT is affected; ELLIPSE/INSTANCE aren't).
**Symptom:** `setProperties` writes the value into `componentProperties` (visible in the API), but the render stays at the default — the symptom is identical to an orphaned prop; the cause differs.
**Pattern:** fallback when wiring clones — look up the node by `n.type === 'TEXT'`, not by name, then set `name` and `componentPropertyReferences`.
```js
// ❌ WRONG — the node gets the name 'Label text', wiring by name='Label' returns null
const t = figma.createText();
t.characters = 'Label text';
// ... later: variant.findOne(n => n.name === 'Label')  → null, the ref isn't set

// ✅ RIGHT — set name BEFORE cloning/binding, OR look up by type
const t = figma.createText();
t.name = 'Label';
t.characters = 'Label text';
// Fallback when wiring clones: take by type, not by name —
const txt = variant.findAll(n => n.type === 'TEXT')[0];
txt.name = 'Label';
txt.componentPropertyReferences = { characters: 'Label#xx:y' };
```

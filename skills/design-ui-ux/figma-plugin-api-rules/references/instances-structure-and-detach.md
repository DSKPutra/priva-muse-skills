---
name: figma-plugin-api-rules/instances-structure-and-detach
description: Detail for instances.md — structural blocks inside instances, detachInstance scope/cascade/order, repurposing slots, remote component sets, silent resize failures
---

# instances detail — structure and detach

## The structural block
`appendChild`/`insertChild` into any node at ANY depth inside an instance boundary — even an ordinary FRAME descendant — throws `Cannot move node. New parent is an instance or is inside of an instance`. The test is "is there an INSTANCE up the ancestor chain", not the target node's type; a master describing an inner slot as a FRAME doesn't make it writable. Likewise `.remove()` on a node inside an instance subtree throws `Error: in remove: Removing this node is not allowed`. Only property overrides on already-existing children are allowed. Reading, resizing (sometimes — see below) and recolouring existing children work, which masks the block until the first structural write. A script copied from a donor where the analogous node was already a FRAME (detached by hand at first assembly) fails on a fresh clone — the FRAME-vs-INSTANCE difference isn't visible in a screenshot, only in `node.type`. Check it before `appendChild`. A failed structural write fails the whole script atomically — none of the call's other mutations apply.

Workarounds, least destructive first:
- Hide instead of remove: `node.visible = false` is a normal supported override; auto-layout collapses invisible children as if absent. Keep `.remove()` for nodes whose direct parent is a plain hand-assembled FRAME.
- Replace instead of remove+create: `oldNode.swapComponent(newComponent)` on the nested node itself throws nothing and preserves `x`/`y`/`width`/`height` even if the new master has different defaults. Don't re-set geometry after — on some layers `x =` throws `This property cannot be overridden in an instance`.
- Repurpose a spare slot (below) when detach would lose the DS link.
- Detach (below) when structure must actually change: injecting children into a slot, a decorative overlay absent from the master (loader dots), reordering, real removal.

## Repurposing a slot without detaching
When insert/remove fail and detach is undesirable, repurpose an existing irrelevant/duplicate child through overrides: text via `label.characters`, icon via an INSTANCE_SWAP prop (`setProperties({'<propName>#<id>': value})`, value read from a reference instance's `componentProperties` — note the id-not-key rule in `instances-swap-and-overrides.md`), superfluous details via `visible = false`. Limitation: child order inside an instance is immutable — the repurposed item stays at its slot's position. If position is critical, only detach or a new variant from the DS owner.

```js
const extraSlot = navItems.children.find(c => c.id.endsWith(';857:9771')); // duplicate "Settings"
extraSlot.findOne(n => n.type === 'TEXT').characters = 'Profiles';
const iconMaster = extraSlot.findOne(n => n.name === 'icon master component');
const refIcon = referenceItem.findOne(n => n.name === 'icon master component');
iconMaster.setProperties({ 'Icon library#786:2': refIcon.componentProperties['Icon library#786:2'].value });
const chevron = extraSlot.findOne(n => n.name === 'Icon placeholder');
if (chevron) chevron.visible = false;
```

After detaching and repurposing a cell for new content, hiding the old TEXT leaves is not enough: if they sit in an intermediate wrapper FRAME (the usual Title+Subtitle stack), the empty visible wrapper still participates in auto-layout (padding/itemSpacing) and shifts the new content off-centre. `.remove()` the outermost emptied wrapper; walk `cell.children` in full and check each direct child for "visible but carrying no visible content" before adding content.

## detachInstance: scope
- Detaching converts only that node INSTANCE → FRAME. Nested sub-components remain live INSTANCEs; `appendChild`/`remove` inside them still fail. Before a structural mutation, check every intermediate container on the path, not just the root, and detach each INSTANCE individually, keeping the returned node in place of the old reference. Editing `.characters` inside nested instances needs no detach.
- Detaching only the OUTER wrapper is often the right amount: nested instances (breadcrumb, tabs, actions) stay DS-linked, and `appendChild`/`insertChild` on descendants then works. This is also how to reorder two button instances inside a wrapper: detach the wrapper only, find buttons by their text, `insertChild(0, targetButton)` — swapping button contents/icons instead is riskier (vector bindings reset). Corollary for audits: a "detached header" in a file is sometimes the only way a non-standard slot (badge, toggle, CTA) could be added — don't treat it as a regression without checking whether it carries exactly such a custom composition.
- Detach loses the link to the master for that node (future component updates won't reach it) — agree with the DS file owner where that matters. After detach, text nodes change `id` and often `name` (service names like `#2`/`Title` become the current `characters`): find children afresh by name/type, don't reuse pre-detach ids/names. Continue with the returned frame, not the original variable (it points at a removed node).

```js
let navBar = clonedRootInstance.detachInstance();          // root only
let textHeader = navBar.findOne(n => n.name === 'text header');
if (textHeader.type === 'INSTANCE') textHeader = textHeader.detachInstance(); // needed separately
textHeader.findOne(n => n.name === 'text layout').appendChild(newNode);
```

## detachInstance: cascade up, and order of operations
Detaching a deeply nested instance also detaches ALL instance ancestors up to the first non-instance container — not just the immediate parent. Previously saved IDs of any intermediate ancestor become invalid (`getNodeByIdAsync(parentId)` next call returns `null` though the node is on canvas; INSTANCE → FRAME is a new identity). Before detaching deep, keep the ID of a stable NON-instance ancestor (your own FRAME wrapper or a SECTION) and rediscover the subtree through it (`wrapper.findOne(...)` / `wrapper.children`); "parent not found" after a child detach means re-read `child.parent.id`, not hunt for an ID bug.

Order matters when one plan includes both toggling a boolean/variant prop on a shell instance (e.g. `Show tabs`) and detaching a nested child: do all `setProperties` on the instance FIRST. Once the cascade turns the parent into a FRAME it has no `componentProperties` and the toggle is unavailable.

```js
header.setProperties({ 'Show tabs#244:13': true }); // while still an INSTANCE
let actionsGroup = header.findOne(n => n.name === 'actions group');
actionsGroup = actionsGroup.detachInstance(); // header cascades to FRAME — toggle already applied
```

## Remote component sets can't gain variants
A `COMPONENT_SET` with `remote: true` (published from a library, `parentId: null` here) rejects `componentSet.appendChild(clone)` with `Cannot move node. New parent is a internal, read-only node`, even though its instances can be resized/setProperties/detached. A real new variant can only be added in the library's source file and republished. For a variant needed in a couple of places, build a local pseudo-variant on those instances: detach → clone an existing slot of the same type → `swapComponent` on the leaf swappable instance (main component via `existingWorkingInstance.getMainComponentAsync()`, no key import) → position → `resize` the container. Record explicitly that this is not a reusable DS variant. Find the leaf by structure (descend while single-child INSTANCE whose child isn't a VECTOR), not by name — after a `swapComponent` the instance's name changes and string matching stops working.

```js
let cell = (await figma.getNodeByIdAsync(cellInstanceId)).detachInstance();
const templateSlot = cell.children[1];
const newSlot = templateSlot.clone();
newSlot.x = templateSlot.x + 48;
cell.appendChild(newSlot);
let leaf = newSlot.children[0];
while (leaf.type === 'INSTANCE' && leaf.children.length === 1 && leaf.children[0].type !== 'VECTOR') leaf = leaf.children[0];
leaf.swapComponent(await someWorkingIconInstance.getMainComponentAsync());
cell.resize(cell.width + 48, cell.height);
```

## Geometry edits inside a live instance silently fail
- `resize` on a node inside a live instance (FILL-sized nested TEXT, or a non-text node like an icon INSTANCE even with `FIXED` sizing) throws nothing and changes nothing — `.width` read back, even in a fresh later call, shows the old value. The `constraints` workaround for ordinary auto-layout doesn't help inside an instance. Detaching the outer wrapper isn't enough if the node sits inside a still-live nested instance; an immediate readback may even momentarily show the set value before it rolls back.
- Diagnosis: `node.rescale(factor)` on the same node throws `Error: in rescale: This property cannot be overridden in an instance`, naming the cause. Or walk the parent chain before editing: `let n = target; while (n) { if (n.type === 'INSTANCE') return 'blocked by: ' + n.name; n = n.parent; }`.
- Fix: detach exactly the instance the node lives inside (cascade applies; rediscover descendants), then resize.
- `minHeight`/`maxHeight` on an auto-layout frame inside a live instance throw `Error: in set_minHeight: This property cannot be overridden in an instance`. Set component properties first while live, then detach, then set the constraints on the detached copy. (The API may return an array or a node from `detachInstance` in some paths — normalise with `Array.isArray(detached) ? detached[0] : detached`.)

**Open discrepancy, unresolved:** one recipe fakes a missing textarea variant by cloning a single-line input instance and `resize`-ing its inner FIXED-height box child directly on the live clone (instance itself stays `layoutSizingVertical='HUG'` so total height recomputes; label/paddings don't distort; static mockup only — no cursor/wrapping), claiming success without detach. That sits against the silent-resize and minHeight rules above. A possible explanation: ordinary `width`/`height` via `.resize` vs the constraint properties `minHeight`/`maxHeight` behave differently on instance children — not re-verified live. Before relying on "resize works without detach", re-check in a real file (the box may be a FRAME, not an instance child) and don't conflate the two scopes.

```js
const field = sourceInputInstance.clone();
parent.appendChild(field);
field.layoutSizingHorizontal = 'FILL';
const box = field.findOne(n => n.name === 'Search Bar'); // inner FIXED-height child
box.resize(box.width, 96); // was 48 — verify it took; see discrepancy above
```

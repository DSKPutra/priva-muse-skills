---
name: figma-plugin-api-rules/instances-import-and-create
description: Detail for instances.md — importing published vs local components, createInstance vs clone, source-library verification, mixed-locale assembly
---

# instances detail — import and create

## Published library: search, then import by key, then swap
`figma.teamLibrary` can't search components by name, but `importComponentByKeyAsync(key)` + `instance.swapComponent(comp)` works for published libraries. Workflow: `search_design_system` MCP → filter by the wanted library's `libraryName` → key → `importComponentByKeyAsync` → `swapComponent`. Results with `libraryName: null` are other people's design systems — don't use them.

## Local components don't import by key
`importComponentByKeyAsync` is for components published to a team library. For a local (unpublished, same-file) component it throws `Component with key "..." not found` even though the component exists and is instantiated in the file, and even though `mainComp.key` resolves fine via `getMainComponentAsync`. The same error appears when a key recorded in a design spec/plan as "confirmed importable" is stale because the component was never a library component. The symptom mimics a library access problem; the asymmetry is the tell — genuinely external components from another file import fine with the same method while this one fails.

Don't retry the key. Instead:
- Instantiate same-file atoms via `getNodeByIdAsync(id)` — more reliable than key import.
- Or find an existing on-canvas instance (by name/visual match in a neighbouring assembled scenario), then `await instance.getMainComponentAsync()`; use `.parent` if it's a `COMPONENT_SET` (pick the variant child by name) or the component's `.id` directly.
- Or clone the existing instance: `const clone = src.clone(); targetParent.appendChild(clone);` — works cross-page within one file (see `cross-page-appendchild-moves-node` / `clone-reparents-to-currentpage-if-source-not-on-currentpage` in the core SKILL.md).

```js
const sample = await figma.getNodeByIdAsync('I6047:17249;3451:30901'); // known-good instance
const main = await sample.getMainComponentAsync();
const set = main.parent; // COMPONENT_SET, local to this file
const target = set.children.find(c => c.name === 'Type=Neutral, Size=S, Paddings=Yes');
// use target.id via getNodeByIdAsync; no key import
```

## INSTANCE_SWAP preferredValues may point at an unavailable library
`componentPropertyDefinitions`/`componentProperties` for an INSTANCE_SWAP property may list `preferredValues` keys from an external library not connected in this session — every key fails `importComponentByKeyAsync` with "not found" (systematically, in batches), although the file uses these icons somewhere. Setting the property then silently does nothing; the socket stays at the default. Don't bang on the closed library: find an already-working local instance of the needed icon (even inserted via a simpler pattern) and `brokenInstance.swapComponent(await figma.getNodeByIdAsync(workingRef.mainComponent.id))`, bypassing the property. Matching width/height before and after signals the same weight class.

## Resolution doesn't prove the right source library
`getMainComponentAsync` resolves the master regardless of which library it came from — "0 missing nested components" does NOT mean nested instances are from the canonical library; some may be from a deprecated/foreign one. Verify by the master's key against the canonical library's whitelist, not by resolution. Swapping a component on the page doesn't reach instances sitting inside masters on other pages.

## createInstance is called on the master, and drops donor overrides
- `.createInstance()` exists only on a COMPONENT, not an INSTANCE (`TypeError: no such property 'createInstance' on INSTANCE node`). With only a donor instance at hand: `const main = await donorInstance.getMainComponentAsync(); const fresh = main.createInstance();`
- A fresh instance shows the master's DEFAULTS, not the donor's per-instance overrides — text reads "Title"/"Label", a swapped nested icon returns to its placeholder. `getMainComponentAsync()` returns the master without the donor's overrides, so `master.createInstance()` is not a clone of a configured neighbour. To copy a configured instance use `existingInstance.clone()`. If cloning isn't possible, repeat every override by hand after `createInstance` (nested `swapComponent` + glyph recolour).
- Don't search the fresh instance for donor text (`findAll(n => n.characters === 'Selected: 24')` → `undefined`). Read the real texts first — `findAll(n => n.type === 'TEXT').map(t => t.characters)` — and address edits by what is actually there or by a stable descendant path.

## Cloning a deep sublayer out of a live instance works
`.clone()` on a deeply nested instance-sublayer node (3+ INSTANCE levels) succeeds without a structural-mutation error, even where `appendChild` into the same subtree is blocked. The clone is reparented onto `figma.currentPage`, not placed as a sibling. Useful for an exact visual duplicate without detaching the tree. Mandatory follow-ups: `parentForFlow.appendChild(clone)` immediately, and `clone.layoutPositioning = 'AUTO'` if the target is auto-layout (the clone may inherit `ABSOLUTE`; see `clone-into-autolayout-inherits-stale-layoutpositioning` in `layout-and-geometry.md`).

```js
const originalChevron = master.findOne(n => n.name === 'icon-button'); // 3 levels deep
const chevronClone = originalChevron.clone(); // ok; lands on page root
originalChevron.visible = false;
rowCard.appendChild(chevronClone);
chevronClone.layoutPositioning = 'AUTO';
```

## Mixed-locale assembly: shell plus sub-block, not a full patch
If the only instance with the right nested structure exists in another locale, don't clone it whole and patch every text pointwise — nodes outside the focus area (e.g. the toolbar row's own labels) get missed, and only a screenshot catches it. Clone a structurally equivalent shell already in the right locale, and from the other-locale source clone only the needed sub-block, positioned at its authentic offset (`blockSrc.y` read before cloning).

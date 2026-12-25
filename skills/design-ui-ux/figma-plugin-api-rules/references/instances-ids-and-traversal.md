---
name: figma-plugin-api-rules/instances-ids-and-traversal
description: Detail for instances.md — composite sublayer ids, hidden children, findOne crashes, lookup predicates, cascade vs clone, screen-wide sweeps, CSS hatch tiles
---

# instances detail — ids and traversal

## Composite sublayer ids are unreliable; traverse instead
Instance-sublayer ids look like `I<instanceId>;<suffix>;...`. Three failure modes, one fix:
- **Flaky within a call:** `getNodeByIdAsync` on a deeply nested composite id may return `null` on first access at script start, with no preceding mutations, unpredictably by depth (a 3-level id fails in one run, a 1-level in another); a separate read-only call right after works.
- **Invalid across calls (remote instances):** composite ids from a read-only call resolve in that call but systematically return `null`/"not found" in the next `use_figma` call if the node is inside a remote/shared-library instance (shared Sidebar, Navigation bar, language selector, pagination). Local components aren't affected — neighbouring non-remote ids from the same list write fine, which masks the pattern.
- **Deep ids not addressable:** at five–six segments, `getNodeByIdAsync` may return `null` for an id copied verbatim from traversal output a minute earlier, while two–three-segment ids resolve.

Fix: resolve only a stable top-level/simple parent via `getNodeByIdAsync`, then descend via `.findOne`/`.children`/`query` traversal (JS references) within the same call. For bulk text edits on remote instances, carry a `{current_text: new_text}` dictionary instead of ids: in one write call, re-obtain the stable parent, `parent.query('TEXT')`, match by current content (reliable while the source isn't translated yet), load fonts, assign. For targeted edits, search by the property the edit is about (e.g. a glyph whose stroke is bound to variable X) — this also makes the script idempotent.

```js
const translations = { "Teams": "Команды", "Disputes": "Споры" };
const sidebar = await figma.getNodeByIdAsync('7093:270879'); // stable parent
for (const t of sidebar.query('TEXT')) {
  if (translations.hasOwnProperty(t.characters)) {
    for (const f of t.getStyledTextSegments(['fontName']).map(s => s.fontName)) await figma.loadFontAsync(f);
    t.characters = translations[t.characters];
  }
}
```

Related id traps:
- `get_metadata` XML may show short ordinary-looking ids (`0:8`) for children inside an `<instance>` — placeholders, not addressable; `getNodeByIdAsync('0:8')` returns `null` silently. Trust only the `<instance id="...">` itself, then descend with a live walk matching type + text fragment.
- Connector magnet endpoints reject composite sublayer ids (`Error: in set_connectorStart: Invalid endpointNodeId`) though the same id resolves for reading. Anchor both ends via `position` on `section.id` (or `page.id`), coordinates from `node.absoluteTransform` minus the section offset (see `connector-section-pageid-anchoring-rollback` in `connectors.md`).
- On repeatedly cloned/rebound trees (4+ INSTANCE levels), reading `.visible`/`.name` on a child may throw `The node with id "X" does not exist` for an unrelated phantom id, on first read with no preceding writes; retry/backoff doesn't help. If the task is cosmetic and a screenshot shows the element absent, treat the finding as non-reproducible (a stale note isn't current state). If the fix is mandatory, work at the nearest stable container via `setProperties`, or delete/rebuild the top-level instance. Degenerate 1×1px `get_screenshot` results on such instances may be the same file instability.

## Hidden children don't show up in walks
The sandbox behaves as if `figma.skipInvisibleInstanceChildren` were `true` (Plugin API default is `false`). An instance whose `visible` is driven by a BOOLEAN component property (`componentPropertyReferences.visible`) at `false` returns `children.length === 0`; hidden descendants generally are missing from `children`/`findAll`. So an instance's children are not an inventory — read the main component (`await inst.getMainComponentAsync()`) to learn what it contains. It's one-way: you can set `visible = false` on a nested node, then can't find it to set it back without the flag. Before walking possibly-invisible instances, put `figma.skipInvisibleInstanceChildren = false;` as the first line — read-only, safe whenever hidden instances may participate.

## findOne can crash on deep instance subtrees
Built-in `node.findOne(predicate)` can stably crash (reproduced 3× on the same node) with `"findOne" callback crashed: Error: in get_name: Node with id "..." not found` when traversal reaches a deeply nested node inside a large INSTANCE subtree (e.g. a logo with ~8 VECTOR paths), though that id resolves directly via `getNodeByIdAsync`. When the nodes of interest are FRAME/GROUP/SECTION wrappers and the rotting branch is inside an INSTANCE, write a BFS/DFS that doesn't descend into INSTANCE nodes, treating them as leaves. This also handles semantically identical rows with unequal nesting depth, where fixed `.children[N]` isn't universal.

```js
const CONTAINER_TYPES = new Set(['FRAME','GROUP','SECTION','BOOLEAN_OPERATION','COMPONENT','COMPONENT_SET']); // no 'INSTANCE'
function findByName(root, name) {
  const queue = [...root.children];
  while (queue.length) {
    const n = queue.shift();
    if (n.name === name) return n;
    if (CONTAINER_TYPES.has(n.type)) queue.push(...n.children);
  }
  return null;
}
```

## Lookup predicates that break
- **By text content:** `n.characters === 'Filters'` silently finds nothing if the source instance is localised differently; the error surfaces on the next line (`cannot read property 'findOne' of undefined`). For fixed structures look up by position (`row.children[1]`) or layer name. Text matching is safe only when the source is guaranteed already in the target locale (the dictionary technique above relies on exactly that).
- **By child index across clones:** clones of one component on different frames can differ in child order/composition despite looking identical. An index verified on the first detached clone isn't guaranteed for the rest; a wrong-row fix passes the script and is caught only by screenshot QA. Address by stable feature (name/text/`setProperties` value); verify each clone separately.
- **By bare socket name:** an instance-swap "socket" component may share its name with its own unfilled default stub (both `design-plug`), so name search matches filled and empty slots alike — 100% false positives on a healthy UI kit. The real sign of unfilled is nesting: a socket whose immediate child is again the same socket. A socket containing a meaningfully named component (`Icons/Send`) is filled.

## Cascade: instances inherit master edits, clones don't — and fills may not
If a reused result's source is a COMPONENT, cascade copies are live INSTANCEs and structural master edits propagate automatically. If the source is a plain FRAME, copies are manual CLONEs that never receive later edits — repeat every mutation on each. Before a mass edit of "all copies", check each copy's `node.type` (or name suffix if the file records it).

Even for live instances, cascade is property-dependent: master `strokes` edits (and `textStyleId`) cascade to nested copies, but master `fills` edits — especially `opacity` — don't reliably. Probable cause: fills written directly onto every generated copy at build time count as local overrides blocking cascade, while untouched strokes stay inherited. After a master fills/opacity edit, always re-read at least one downstream copy; if it didn't cascade, apply the mutation at every place of use.

Before editing a shared master that has a live instance inside a protected/read-only node, check whether the affected property already has a local override on that instance (compare e.g. `instance.fills[0].boundVariables.color.id` vs the master's). Override present → the master fix provably won't change the protected instance; no detach needed. No override → the instance inherits and will change with the master; for a read-only node, confirm with the user.

## Screen-wide sweeps: exclude device chrome; read icon paint from strokes
Mobile/web mockups contain device-chrome instances (status bar, browser address bar, gesture bar) whose fonts (`SF Pro`, system `Roboto`) and colours belong to the OS. Blanket passes ("all text to product font", "all white fills to the white token") hit them via recursion into instances, silently claiming the status bar is product-set; the reverse cleanup also strips a deliberately tokenised instance-root background. Before a sweep, collect chrome instance ids plus their whole subtrees and exclude them; decide separately about the root, whose background is often the product's. Restoring a migrated system font may be impossible (`loadFontAsync` fails on uninstalled `SF Pro Text` / `SF Compact Display`; the nearest installed family goes back, so rollback is inexact) — cheaper not to hit it.

In Lucide-family (outline) icons the colour lives in `strokes`; `fills` is empty. Reading only fills returns null and reads as "unpainted". Capture `paintVar(v.strokes) || paintVar(v.fills)`, strokes first, and rebind the same collection you read from.

Recreating a CSS `repeating-linear-gradient` hatch via a cloned tile grid (PatternPaint is rejected at runtime — see `mcp-and-environment.md`) must copy the exact colour stops: two tones of one colour at different opacities, e.g. `var(--accent) 0 4px, color-mix(accent 30%, transparent) 4px 8px` — tile background accent at 0.3 opacity, stripe vector accent at 100%, `vector.strokes = []`. Approximating with solid fill + thin outline reads as noisy crosshatch/moiré on export. Read the CSS source (`grep -rn "repeating-linear-gradient\|hatch\|stripe" src/`) rather than assuming "just a hatch".

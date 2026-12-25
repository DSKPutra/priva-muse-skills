---
name: figma-plugin-api-rules/mcp-and-environment
description: Read when actively orchestrating use_figma and the MCP read tools — node lookup (query/findOne), pages, rate limits, subagents, screenshots/export, response truncation, verification recipes, visual regression
---

# mcp-and-environment — use_figma rules

Core rules in full in `../SKILL.md`: `node-query-no-spaces-in-names`, `page-ids-unstable-refind-by-name`, `appendchild-returns-void`, `node-children-throws-non-container`, `findone-type-guard-first-operand`, `findone-first-match-traversal-order`, `currentpage-resets-to-first-page`, `findone-object-identity-indexof`. Annotation rules (`annotations-color-enum-violet`, `annotations-label-escapes-angle-brackets`) live in `annotations.md`.

## Rate limits, subagents, pages

### mcp-read-tools-subagent-propagation
The Figma MCP read tools (`get_screenshot`, `get_metadata`, `get_design_context`, `get_variable_defs`) propagate into subagents' context and work there. The shared rate limit of a Professional plan is ~70–100 calls/day aggregate, reset at 00:00 UTC — budget screenshots and page dumps against it.

### setcurrentpageasync-edit-vs-createinstance
`getNodeByIdAsync` works cross-page for `createInstance` but not for editing: `setCurrentPageAsync` is needed only before changing a component's properties, while when inserting an instance the target page must be the active one.

### page-loadasync-reads-many-pages-in-one-call
`await page.loadAsync()` loads a page without switching to it, so reading many pages is one `use_figma` call (verified: 13 pages in one call). The one-`setCurrentPageAsync`-per-call rule concerns changing the current page, not reading; writing still needs it (see `currentpage-resets-to-first-page` in the core).

```js
const out = [];
for (const id of pageIds) {
  const p = await figma.getNodeByIdAsync(id);
  await p.loadAsync();  // no setCurrentPageAsync
  out.push({ page: p.name, top: p.children.map(c => ({ id: c.id, t: c.type, name: c.name })) });
}
```

### get-variable-defs-needs-a-node-id-not-a-page-id
`get_variable_defs` doesn't accept a page id — pass a node or frame id, or it fails with `You currently have nothing selected`.

### search-whole-page-before-external-donor
Before seeking a donor in another file, search the whole current page (`figma.currentPage.children.map(n => ({id, name, x, y, width, height}))`), not only catalogued sections: orphaned nodes (forgotten html-to-figma imports — `div.xxx` names, generic `Background`/`Container`/`SVG`, `Helvetica Neue` traces) sit outside the registry and may already be exact, reuse-ready material.

## get_metadata reliability

### get-metadata-without-nodeid-returns-partial-page-list
Without a `nodeId` it returns only a subset of pages — apparently those loaded in the desktop app (4 of 71 seen; a page just dumped by explicit `nodeId` was absent). For page inventory use `figma.root.children.map(p => ({id: p.id, name: p.name}))` via `use_figma`; use `get_metadata` only with an explicit `nodeId`.

### get-metadata-no-nodeid-timeout-on-huge-pages
Without a `nodeId`, or with a whole page's id, `get_metadata` recursively dumps the subtree: large pages time out, moderately large ones (~800 lines/85K chars) return `exceeds maximum allowed tokens`. Don't repeat it — list `page.children` only via `use_figma`, address deeper nodes by `nodeId`, or use a one-line-per-node dumper skipping instance internals (200-node page stays under the ceiling). Code in `mcp-metadata-and-screenshot-artefacts.md`.

### get-metadata-zero-children-on-raster-fill-frame
`childCount: 0` can mean the content is a flat raster IMAGE fill on the frame itself, invisible to the tree (confirmed on 4 nodes, two servers). Re-check with `get_screenshot` before calling it empty; `get_design_context` extracts nothing from a raster. Record raster-vs-live per frame in audits — a raster is editable only by replacing the image.

### get-metadata-hides-real-children-on-some-frame-nodes-not-just-raster-fills
`get_metadata` can also show `<frame ... />` self-closing for a node with real live children (trigger unknown, systematic on the same nodes, any depth). Before calling a node clean/empty from a dump, re-check `(await figma.getNodeByIdAsync(id)).children.length`.

### get-metadata-xml-frame-tag-does-not-reflect-real-node-type
Some nodes (in particular `GROUP`) are tagged `<frame>` in the XML — a serialisation simplification, not `node.type`. Type filters built on the tag miss nodes and throw on `null`; search by name without a type check, or re-read `.type` via `use_figma`.

## Traversal and counts

### skip-invisible-instance-children-defaults-true-in-use-figma
Defaults to **`true`** in the sandbox: invisible INSTANCE-subtree nodes are absent from `children`, and an invisible INSTANCE returns `children: []` on cold access even if sublayers are visible — plugin walks undercount vs REST, concentrated in hidden branches. Set `figma.skipInvisibleInstanceChildren = false` for a full walk. Also: REST gives **authored** visibility, the plugin **effective** (instance boolean applied); REST omits `cornerRadius` for SECTION/CONNECTOR and `primaryAxisSizingMode` at `layoutMode: NONE` (`counterAxisSizingMode` then always `FIXED`).

### findall-returns-a-partial-subtree-count-with-an-explicit-dfs
`findAll` can return an **incomplete subtree**, silently: same SECTION, `findAll(() => true)` → 104 vs explicit walk → **801**; fewer than its own child FRAME (104 vs 188); `'Nav item'` → 0 vs 13 in a nested instance. Not `skipInvisibleInstanceChildren` (lifted) or a cold page. Freshly assembled nodes return the full tree, so it surfaces on others' pages, not yours. For any **number** in an artefact use an explicit walk; `findAll` only to find one node, with a re-check. Record the method beside the value.

```js
const CONT = new Set(['FRAME','COMPONENT','COMPONENT_SET','INSTANCE','GROUP','SECTION','BOOLEAN_OPERATION']);
function dfs(n, acc) {
  acc.nodes++; if (n.type === 'INSTANCE') acc.inst++;
  if (!CONT.has(n.type)) return;
  let kids = []; try { kids = n.children; } catch (e) { return; }
  for (const c of kids) dfs(c, acc);
}
```

### never-walk-a-whole-production-page-with-findallwithcriteria
A single read-only pass over a large interface page (collecting `effects` per node) hung the plugin until the MCP client gave up after 928 s. Scope every traversal to a specific frame or component; when you need one design-system fact — a shadow, a radius, a padding — read it off one known node instead of surveying for it.

## Response size, transport errors, timeouts

### use-figma-result-hard-truncated-at-20kb-plan-recursive-capture
Hard-cut at **20 KB**, deterministically — retry never cures it (unlike SSE below). A real screen serialises to hundreds of kilobytes; escaping (≈×1.2) makes the safe budget **~14,000 raw JSON characters/call**. Return objects, not pre-made `JSON.stringify`; batch bulk payloads (~13 icon SVGs/call, not 40) and check the last element arrived whole. Symptom: cut mid-string, sometimes `// truncated to 20kb`, trailing checksums lost, no error.

Recurse with a budget: if it doesn't fit, return own fields + child ids and descend, assembling on disk; always return expected length and compare with what was saved. For huge nodes REST `/v1/files/{key}/nodes?ids=…&geometry=paths` is cheaper — prove equivalence by reproducing a finished fixture byte for byte.

```js
const nodeJson = await serialize(node, depth), size = JSON.stringify(nodeJson).length;
if (size <= 14000) return { mode: 'full', node: nodeJson, size };
return { mode: 'split', own: await own(node), childIds: node.children.map(c => c.id), size };
```

### transient-sse-parse-error-on-read-retry-not-payload-size
`Failed to parse SSE message... EOF while parsing a string` on reads is transport instability, not script or size (seen at ~800–4,300 chars; shrinking didn't help; same script passes after 2–3 failures). Repeat the read; writes in the same window ran stably.

**Distinguish by column:** `column N` in the tens of thousands (33,000–35,000 seen) means answer size — fails every time, compact return (counts/ids) passes at once; shrink, don't retry. Either way the script already ran and a write has landed: re-read state before retrying any write, or it applies twice.

### use-figma-timeout-may-have-partially-or-fully-executed
A `use_figma` timeout ("Plugin execution failed due to internal timeout") doesn't mean no mutation happened — the script runs sequentially and may time out after early lines (including heavy ops like `.clone()` of a remote-linked instance) already applied. After any timeout, read-only check the expected state before rerunning (duplicate risk); continue from the diagnosed point, not the start.

### infinite-loop-in-plugin-script-surfaces-as-mcp-connection-lost-not-timeout
A non-terminating loop returns no timeout: the single-threaded sandbox hangs, the MCP session degrades, and the proxy reports a "MCP server connection lost"-style error — infrastructure-looking, but the bug is in the script. Signature: deterministic for one specific script (6/6), absent for trivial scripts on the same connection, heavy calls passed earlier in the session. Don't retry or shrink the payload; re-read for a loop whose continuation depends on generated data, and give such loops a literal iteration ceiling plus a `throw` on exhaustion (never a silent `break`) — or a closed form instead of a search. Full analysis (the LCG low-bits trap, caveats, and a narrow PreToolUse loop-guard hook) is in `mcp-parallel-sections-and-loop-guard.md`.

## Screenshots: what they can and can't prove

Saving to disk, pixel/hash acceptance, and visual regression: `mcp-screenshots-export-visual-regression.md`.

### get-screenshot-maxdimension-caps-never-upscales
`maxDimension` only caps, never upscales (1104×712 and 375×812 came back 1x under 2048). Compare `width`/`height` with `original_*` to see if it downscaled. Above natural size: `exportAsync({format:'PNG', constraint:{type:'SCALE', value:2}})` or enlarge the node. URLs are short-lived: batch by ~6, `curl` each batch at once (18 = 3×6).

### screenshot-clipscontent-scroll-crop
A descendant inside a clip-scroll container (`clipsContent:true`, narrower than content) renders only the visible area, even the widest child itself. Verify beyond-visible content by properties (`componentProperties`, x/width, INSTANCE_SWAP), not repeat shots. For TEXT, `get_design_context` returns exact nested text as code, clip-immune (TABLE shot at container's 1152 vs 4984+ px; design context gave all 24 columns).

Unclipping + resizing ancestors in a *previous* call may not take (shot still returns container width 1152/1176, as if render-cached). In the shooting pass, disable **all** `clipsContent:true` ancestors at once, then restore all — nearest-only failed when 4 independent clip ancestors nested (only all 4 gave full 2328 px). `contentsOnly:true` doesn't help; it isolates from neighbours, not clips.

```js
let p = targetNode.parent, clips = [];
while (p) { if ('clipsContent' in p && p.clipsContent) clips.push(p); p = p.parent; }
clips.forEach(c => c.clipsContent = false);
const shot = await targetNode.screenshot({ scale: 0.5 });
clips.forEach(c => c.clipsContent = true);
```

### clipscontent-true-with-stale-height-hides-content-from-canvas-and-export
A top frame with `clipsContent:true` and a height not recomputed after content was added below really clips it from canvas and export, though structure looks normal. Check every ancestor's clip and height; compute the true bottom cumulatively and `resize(width, trueBottom)` — `MAX`-pinned children follow. Detail and code in `mcp-metadata-and-screenshot-artefacts.md`.

### get-screenshot-degenerate-1x1-when-clipped
A node outside an ancestor's clipped area screenshots as `width:1, height:1` with honest `original_*` — suspect ancestor `clipsContent` first. Same signature without any clip = server render failure (next entry); the ancestor walk distinguishes them.

### get-screenshot-returns-1x1-placeholder-fall-back-to-rest-images
`get_screenshot` can return correct `original_*` and a live URL yet a 149-byte 1×1 PNG (inline shot empty too). Check the downloaded file, not response fields; don't tweak parameters. Fall back to REST `/v1/images` (per-project `.env` token; hyphen in query id, colon in response; render FRAMEs, some SECTIONs return `null`). Command in `mcp-metadata-and-screenshot-artefacts.md`.

### rest-image-render-can-come-back-cold-without-image-fills
REST `/v1/images` can return an under-loaded frame — vector/text drawn, IMAGE fills missing, no error; before/after diffs then differ everywhere. Re-render and compare pixel by pixel before declaring a defect: identical = real, different = cold frame, redo conclusions.

### get-screenshot-stale-immediately-after-use-figma-mutation-in-same-turn
`get_screenshot` after a mutation can serve a cached old render (its own cache, separate from stale `use_figma` reads), surviving repeat shots, the next turn, and >1 minute (17px titles shown, readback 34px). Re-ask once; **the readback decides, never the picture** — don't edit the file to match the shot, don't save a disagreeing shot as reference, and a Look check counts only on a frame agreeing with Read on a changed property.

### inline-node-screenshot-more-stale-than-standalone-get-screenshot-for-fresh-text
Inline `node.screenshot()` can show stale colour for fresh/rebound TEXT across separate later calls, outliving the `get_screenshot` cache, while fills/boundVariables read correctly. Verify text colour with standalone `get_screenshot`; if that looks wrong, re-ask it once.

### inline-node-screenshot-may-not-resolve-explicit-mode-pin-use-get_screenshot-to-verify
Inline `node.screenshot()` may not resolve an ancestor's `setExplicitVariableModeForCollection` pin (light/faded instead of dark/full); `get_screenshot` resolves it. Verify mode-pinned frames with `get_screenshot`, inline only for rough structure.

### clipscontent-plus-fixed-height-plus-shadow-child-renders-phantom-box-in-get-screenshot
FIXED height + `clipsContent:true` + a `DROP_SHADOW` child near the boundary can render a phantom white box below the content, matching no node, stably. Lifting `clipsContent` makes it vanish — that's the diagnosis; don't hunt a node to delete. Leave clip off if nothing needs clipping, or keep it and tell the user it's the screenshot service.

### scaled-isolated-screenshot-can-misread-component-identity
A magnified isolated shot of a ~20×20 instance misleads identity (ticked checkbox reads as a copy glyph). Check `instance.name`/`mainComponent.name` and native-size context next to text before trusting it; if names contradict the expected meaning, clarify with the user.

### screenshot-raster-before-asserting-what-it-contains
Before asserting what a flat raster node contains — let alone deleting it — screenshot it and look. Name, Y position and resemblance are insufficient: one 'payment method' raster carried three sections, and replacing the assumed part dropped the rest.

### group-for-combined-screenshot-empty-group-self-deletes
Combined shot via `figma.group([...], page)`: after `appendChild`-ing children back, the empty GROUP has already self-deleted; `grp.remove()` throws and rolls back the script. Don't call it. (See also `layout-and-geometry.md`.)

## Asset upload

### upload-assets-async-crop-race
Auto-placement sets `scaleMode:'CROP'` asynchronously **after** the POST, overwriting your `FILL` on that node: only the image top shows, `imageTransform` identity, back to CROP. Take only `imageHash`, place it in your own frame with `{type:'IMAGE', scaleMode:'FILL'}`, delete the auto-placed node (`placedOnNodeId`) after ~4 s.

### upload-assets-4096px-render-limit
Long side >~4096 px is accepted (`success:true`, valid hash) but not rendered as an IMAGE fill: fill reads `FILL`, frame looks empty, ultra-wide only. Downscale first (`sips --resampleWidth 4096`); the frame may stay wider (4808) — FILL upscales, text stays readable.

## Libraries and cross-file work

### search-design-system-libraryname-filter
In `search_design_system`, filter results by the target library's `libraryName`, and remember component names in the library may have been renamed — check the actual name, not the expected one.

### library-import-key-format-lk-hash
Keys are `lk-<hash>`; never hand-build them — get them via `search_design_system` + `libraryName`. Same component, different files, different keys; cache only (libraryName + componentName → key), per session. (Rename rule above is about names; this is key format/caching.)

### use_figma-single-filekey-per-call-no-cross-file-clone
One `fileKey` per call; foreign node ids return `null` silently, and `clone()`/`appendChild` work only within a file (between its pages is fine). Donor workflow: read it read-only under its `fileKey`, recreate by hand under the target's, numbers as constants. Programmatic transfer (`SVG_STRING` + `createNodeFromSvg`) costs ~15 call pairs/~1 hour for 199 icons vs 10 s of Cmd+C/V preserving vectors, names, component status — offer manual paste first, then take over collecting/renaming/publishing.

## Parallel agents, constraints, plugin data

### parallel-workflow-agents-growing-sibling-sections-need-a-page-level-coordination-pass
Agents fixing their own SECTIONs don't see neighbours; a grown section eats the gap to a flush neighbour, creating overlap invisible in isolated shots. Mandatory sequential final pass: all bboxes by one method in one script (mixing `use_figma` with `get_metadata` XML gives falsely clean results), pairwise intersections, fix by shifting `section.x`/`.y` (children are section-local), X conflicts left-to-right, 100–200 px gap, Y-overlapping pairs only. Detail in `mcp-parallel-sections-and-loop-guard.md`.

### new-node-default-constraints-not-center-drifts-on-later-ancestor-resize
Hand-centring (`x = (parent.width - node.width)/2`) holds only with `constraints:{horizontal:'CENTER',vertical:'CENTER'}`; new nodes default `MIN/MIN`, identical at birth but glued to left/top on any later parent/ancestor resize. Symptom: rows of identical nodes (table checkmarks) systematically edge-shifted, isolated repro fine, `x` reads 0. Set `CENTER/CENTER` at positioning; fix drift with constraints + x/y together.

### sharedplugindata-namespace-is-not-enumerable
No enumeration API: `getSharedPluginData(namespace, key)` needs the namespace known in advance, so undocumented data is findable only by guessing (fourth/fifth guess in the observed case). At first write, record namespace, keys and the value's algorithm in the repo beside the requiring rule. No hyphens in namespace (breaks `setSharedPluginData`); camelCase keys; an unrecorded computation is unverifiable forever.

```js
node.setSharedPluginData('admin_canon', 'sourceFingerprint', sha256);
node.setSharedPluginData('admin_canon', 'fingerprintAlgo', 'sha256/v1 <script path>');
```

## Detail Files

- `~/workspace/custom-skills/figma-plugin-api-rules/references/mcp-screenshots-export-visual-regression.md` — saving to disk, pixel/hash acceptance, visual-regression pipeline. Open with `muse.read` when exporting frames or verifying an edit pixel-for-pixel.
- `~/workspace/custom-skills/figma-plugin-api-rules/references/mcp-metadata-and-screenshot-artefacts.md` — `get_metadata` failure modes and screenshot artefacts in full, with code. Open with `muse.read` when a dump or screenshot disagrees with structure.
- `~/workspace/custom-skills/figma-plugin-api-rules/references/mcp-parallel-sections-and-loop-guard.md` — parallel-section coordination; infinite-loop/LCG/loop-guard analysis. Open with `muse.read` after parallel section work or on a connection-loss error.

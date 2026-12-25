---
name: figma-plugin-api-rules/mcp-metadata-and-screenshot-artefacts
description: Detail for mcp-and-environment — get_metadata failure modes and screenshot artefacts (clips, 1x1, stale renders, phantom boxes) in full
---

# get_metadata and screenshot artefacts — detail

### get-metadata-no-nodeid-timeout-on-huge-pages

`get_metadata` without a `nodeId`, or with a whole top-level page's id, does a full recursive XML dump of the subtree. On a large/draft page it can time out (`Tool call timed out waiting for server response`); on a moderately large page (2 SECTIONs, ~800 lines, ~85K characters) it instead returns `Error: result (N characters) exceeds maximum allowed tokens`. The no-`nodeId` page-list call itself doesn't time out; the drill-down into a huge page does, and the token-limit error returns at once. Either way: don't repeat the call. List only `page.children` (id/name/type/x/y/w/h, no recursion) via read-only `use_figma`, address deeper nodes by `nodeId` directly (specific-node `get_metadata`/`get_screenshot` don't have this problem), or use a compact one-line-per-node dumper that doesn't descend into instance internals — even a 200-node page stays well under the token ceiling.

```js
const p = figma.root.children.find(pg => pg.id === 'PAGE_ID');
await figma.setCurrentPageAsync(p);
return p.children.map(c => ({ id: c.id, name: c.name, type: c.type, x: c.x, y: c.y, w: c.width, h: c.height }));

function dump(n, depth = 0) {          // page overview without instance internals
  console.log('  '.repeat(depth) + `${n.type} "${n.name}" ${n.id}`);
  if (n.type === 'INSTANCE') return;
  for (const c of n.children ?? []) dump(c, depth + 1);
}
```

### get-metadata-zero-children-on-raster-fill-frame

`get_metadata` returns `childCount: 0` for a frame whose rich content (modal, bottom sheet with text and buttons) is a **flat raster image fill on the frame itself**, not live child nodes — the tree can't see inside a fill. Confirmed on 4 nodes via two independent servers. Don't read `childCount: 0` as "nothing here": re-check with `get_screenshot`. Content in the screenshot + zero children = raster fill; `get_design_context` extracts nothing useful either. In an audit/catalogue record raster-vs-live per frame — a raster can't be edited except by replacing the image.

### get-metadata-hides-real-children-on-some-frame-nodes-not-just-raster-fills

Separately, `get_metadata` can show `<frame ... />` (self-closing) for a node that a direct `use_figma` walk shows has real live children (vectors, nested frames). Trigger not established (not predictable by depth; seen top-level and 3–4 levels deep), but systematic on the same nodes across repeat calls. A neighbour in the same pattern showing children normally gives it away (seen: an `icon-logo-mark` of two Vector paths, and a profile card's "Photo" placeholder hiding an `online status dot` icon). Before classifying a node "already clean" / "nothing to convert" from a dump alone, re-check `(await figma.getNodeByIdAsync(id)).children.length`.

### get-metadata-xml-frame-tag-does-not-reflect-real-node-type

`get_metadata` tags some atypical nodes (in particular `GROUP`) as `<frame>` — a serialisation simplification, not the real `node.type`. A filter like `n.type === 'FRAME' && n.name === 'Icon'` then misses the node and the next `.findOne` throws on `null`. For type-sensitive traversal over nodes seen via `get_metadata`, search by name without a type check, or re-read the real `.type` via `use_figma` first.

### clipscontent-true-with-stale-height-hides-content-from-canvas-and-export

A top-level frame with `clipsContent: true` and a height not recomputed after content was added below its boundary is a real visual clip: clipped nodes show in neither `get_screenshot` nor export, though structurally they look normal (child containers may honestly have `clipsContent: false` and correct sizes — the top frame clips). It can persist for years behind a Dev Mode annotation ("clipped by the frame edge") with no automatic check. Before declaring a section/table "under-drawn" or "empty", check `clipsContent` and height of every ancestor to the top frame; if content sits below, compute the true bottom (`parent.y + child.y + child.height`, cumulatively along the chain) and `resize(width, trueBottom)`. Bottom-pinned children (`constraints.vertical: 'MAX'`) follow by themselves (see `bottom-pinned-constraint-follows-parent-resize` in `layout-and-geometry.md`).

```js
async function clipsChain(id) {
  const results = [];
  let n = await figma.getNodeByIdAsync(id);
  while (n) {
    results.push({ id: n.id, name: n.name, clipsContent: 'clipsContent' in n ? n.clipsContent : null, height: n.height });
    n = n.parent;
    if (n && (n.type === 'PAGE' || n.type === 'DOCUMENT')) break;
  }
  return results;
}
```

### get-screenshot-degenerate-1x1-when-clipped

`get_screenshot` of a node physically outside an ancestor's clipped area returns "success" with `width:1, height:1` while `original_*` honestly shows the true size — a reliable signal of a hidden clip, distinct from an empty/white node (normal size, flat fill). First suspect an ancestor's `clipsContent`, not invisible text — the text nodes' `fills`/`characters` typically read perfectly correct via `get_metadata`. **But** the same 1×1 signature occurs without any clip as a server render failure (next entry): walk the ancestor chain — if nothing clips the node and 1×1 still comes back, it's the service, and the REST fallback applies.

### get-screenshot-returns-1x1-placeholder-fall-back-to-rest-images

`get_screenshot` can return a correct-looking response (real `original_*`, live `image_url`) and yet a **149-byte 1×1 PNG**; inline `node.screenshot()` in the same window returns an empty frame. The response says `"width":1,"height":1`, `curl` gets 149 bytes, `file` says `PNG image data, 1 x 1`, and the inline shot is a tiny white rectangle — easy to misread as an empty node or clip damage. Check the downloaded file, not the response fields; don't tweak `maxDimension`/`scale`/node type. Fall back to REST `/v1/images` — the token usually lives in the project's own repo as a separate `.env` (record exact path and variable names in per-project notes; seen as `FIGMA_REST_API_TOKEN`/`FIGMA_FILE_KEY` in its own credentials directory):

```bash
curl -s -H "X-Figma-Token: $FIGMA_REST_API_TOKEN" \
  "https://api.figma.com/v1/images/$KEY?ids=9259-3575,9277-4702&format=png&scale=2"
# → {"images":{"9259:3575":"https://…"}}; id in query uses a hyphen, in response a colon
```

For some **SECTION** nodes REST stably returns `null` in `images` (three times, `err: null`) while nested FRAMEs render at once — render frames, not the section.

### rest-image-render-can-come-back-cold-without-image-fills

REST `/v1/images` can return an under-loaded frame: vector and text drawn, raster fills (flags, avatars, any IMAGE fill) missing, no error. A before/after diff then shows differences across the whole frame (text "doubling" with a 1 px shift, a whole element surfacing). Before declaring a visual finding a defect, re-render the node and compare pixel by pixel: byte-for-byte match = finding is real; mismatch = cold frame, redo conclusions drawn from it.

```python
from PIL import Image, ImageChops
a, b = Image.open('pass1.png').convert('RGB'), Image.open('pass2.png').convert('RGB')
print(ImageChops.difference(a, b).getbbox())   # None → the frame is stable
```

### get-screenshot-stale-immediately-after-use-figma-mutation-in-same-turn

`get_screenshot` right after a `use_figma` mutation can return a cached render of the old state — its own render-service cache, separate from stale `use_figma` reads (`use-figma-stale-reads-after-mutation` in the core). Structure confirms the mutation; the picture shows the old state. Re-ask `get_screenshot` once with the same nodeId (no repeat mutation); the second call usually returns fresh.

It is not only the same turn: the stale render can survive a second shot in the next turn and over a minute of real time (two shots 80 s apart showed 17px titles while readback said 34px; a later shot showed 34px). **The readback decides, never the picture.** (1) Don't edit the file to match the screenshot — the "fix" lands on an already-correct node and breaks layout for real. (2) Don't save a disagreeing screenshot as the reference frame; verify agreement on one changed property first. (3) A Look-based check (`references/checks.md` in a design skill, or eyeballing) counts only on a frame that agrees with Read — until then it's a check of the cache.

```js
const t = await figma.getNodeByIdAsync('TITLE_ID');
return { fontSize: t.fontSize, chars: t.characters };   // 34 → the shot must show a 34px title, or it's stale
```

### inline-node-screenshot-more-stale-than-standalone-get-screenshot-for-fresh-text

Inline `await node.screenshot()` can show a stale (invisible/wrong) colour of a freshly created or just-rebound TEXT node not only right after the mutation but in a separate later `use_figma` call — it outlives the `get_screenshot` cache above, while `node.fills[0].color`/`boundVariables` read back correctly. To verify a text colour after a rebind, use the separate `get_screenshot` tool (correct first time in the observed case while both inline shots lied); if that also looks wrong, re-ask it once per the entry above.

### inline-node-screenshot-may-not-resolve-explicit-mode-pin-use-get_screenshot-to-verify

Inline `node.screenshot()` doesn't always resolve an explicit variable-mode override pinned on an ancestor via `setExplicitVariableModeForCollection` (Tests/composition frames pinned to a brand mode): same node, two shots in a row, inline gives a light background and faded/empty content, `get_screenshot` gives the correct dark background and full icon. Verify fixes on mode-pinned frames with `get_screenshot`; inline is fine for rough structure, not colour on explicit-mode frames.

### clipscontent-plus-fixed-height-plus-shadow-child-renders-phantom-box-in-get-screenshot

`get_screenshot` on a FRAME with `primaryAxisSizingMode: 'FIXED'` (height larger than content) **and** `clipsContent: true` **and** a child with a visible `DROP_SHADOW` near the content boundary can draw an extra floating white rounded rectangle in the empty area below — resembling a duplicate of the shadow-bearing child, corresponding to no node. Checked `absoluteRenderBounds`, `layoutSizingVertical` and candidate fills — nothing is there. It reproduces stably across requests (a plain repeat shot keeps it) but vanishes instantly if `clipsContent: false` is set (height unchanged). Don't hunt for a node to remove; diagnose by checking the tree, then lifting `clipsContent` and reshooting. If content is shorter than the frame, `clipsContent:false` can stay without functional loss, or keep `true` for consistency and tell the user the artefact belongs to the screenshot service, not the file.

### scaled-isolated-screenshot-can-misread-component-identity

`node.screenshot({scale: N})` on a small (~20×20) isolated instance magnified N times can mislead about what the component is — a checkbox with a tick (`Selected=Yes`) reads as a decorative "copy/duplicate" glyph without surrounding context. Before trusting a zoomed isolated shot of a reference icon, check `instance.name` (`Checkbox`) and `mainComponent.name` (`Selected=Yes`), or embed the reference at native size next to text. If name/properties suggest a different meaning than expected, stop and clarify with the user. (Identical `componentProperties`/`mainComponent.id` between copy and original confirm it's a perception bug, not an instantiation bug.)

### screenshot-raster-before-asserting-what-it-contains

Before asserting what a flat raster node contains (`fills:[{type:'IMAGE'}]`, no children — `get_metadata` can't see inside), let alone deleting/replacing it, `get_screenshot` that node and look. Indirect evidence (Y coordinates matching a neighbour, resemblance to a reference, a fitting name) is systematically insufficient: one raster named for a payment method in fact was the entire bottom half of the page (payment method + consent checkbox + comparison table), and replacing only the assumed part silently dropped the rest. The node's name is not a source of truth.

### group-for-combined-screenshot-empty-group-self-deletes

For a combined screenshot of several page-level nodes: `figma.group([...], page)` → screenshot → `appendChild` the children back. An empty GROUP deletes itself when it loses its last child; calling `grp.remove()` after the return loop throws ("node does not exist") and atomically rolls back the whole script. Don't call it — the GROUP is already gone. (Same mechanism: `group-auto-dissolves-on-last-child-removal-remove-call-throws` in `layout-and-geometry.md`.)

```js
for (const c of grp.children) page.appendChild(c);
return { restoredIds: grp.children.map(c => c.id) }; // ✅ grp no longer exists; delete nothing
```


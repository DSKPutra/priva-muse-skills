---
name: figma-plugin-api-rules/layout-vectors-and-rotation
description: Read when creating vector paths, SVG imports, rotated geometry, pattern fills, or ellipse arcs — full detail for layout-and-geometry.md §8.
---

# layout-vectors-and-rotation — use_figma rules (detail)

Full symptom, diagnosis and code for the rules summarised in `layout-and-geometry.md`. Rule slugs are the original headings, so cross-references by slug resolve here.

### vector-rotation-bbox-swap

**Principle:** Rotating a VECTOR by 90°/270° swaps the axis-aligned bounding box dimensions (8×4 becomes 4×8 in the parent's coordinates) — compute x/y knowing that rotation is applied AFTER.

### rotated-rectangle-rotation-property-wrong-pivot-use-relativetransform

**Principle:** `rectangle.rotation = deg` does NOT rotate around the node's centre, contrary to expectation and docs — empirically the pivot is displaced (neither top-left nor the centre in any obvious place), so the rotated rectangle ends up in an arbitrary position instead of on the expected diagonal through the given point. Workaround: compute `relativeTransform` by hand as a rotation matrix around an explicit point (cx, cy) — `a=cos, b=sin, c=-sin, d=cos` (Figma format `[[a,c,tx],[b,d,ty]]`), with `tx/ty` chosen so that the node's LOCAL centre (w/2, h/2) maps exactly onto (cx, cy).
**Symptom:** `rect.resize(L,T); rect.x=…; rect.y=…; rect.rotation=45` — numerically everything looks consistent (width/height/rotation correct), but the render shows the rotated rectangle displaced / not through the canvas centre.
**Pattern:**
```js
function centeredRotatedTransform(w, h, cx, cy, angleDeg) {
  const rad = (angleDeg * Math.PI) / 180;
  const cos = Math.cos(rad), sin = Math.sin(rad);
  const localCx = w / 2, localCy = h / 2;
  const tx = cx - (cos * localCx - sin * localCy);
  const ty = cy - (sin * localCx + cos * localCy);
  return [[cos, -sin, tx], [sin, cos, ty]];
}
rect.resize(w, h);
rect.relativeTransform = centeredRotatedTransform(w, h, cx, cy, angleDeg);
```

### mixed-orientation-content-in-clipped-frame-renders-blank

**Principle:** If ANY descendant of a frame with `clipsContent=true` (usually together with `cornerRadius` — a round mask) contains both axis-aligned geometry (0°/90°: ordinary RECTANGLEs or unrotated VECTOR rectangles) AND rotated geometry (45°, via `relativeTransform` OR via `vectorPaths` with explicitly computed rotated points) — the whole clip-masked subtree renders EMPTY (transparent/white), including the clip frame's own fill, regardless of the nesting level of the conflicting nodes (even when axis-aligned and rotated content sit in DIFFERENT child FRAMEs, both branches under one clip ancestor still trigger the bug). It does NOT depend on node type (RECTANGLE vs VECTOR), sibling count, use of `figma.union`/BOOLEAN_OPERATION (reproduces on the union result too), or colour mixing — reproduced solely by the combination "has 0° content" + "has 45° content" + "has a clip ancestor". A single orientation family (only 0° OR only rotated, any count) renders correctly.
**Symptom:** `use_figma` throws no error at any step; `node.fills` / `node.children` / `absoluteBoundingBox` after the mutation show COMPLETELY correct data (checked repeatedly), but `node.screenshot()` / `get_screenshot` renders emptiness — sometimes with a partial artefact (the last-added / topmost layer is visible, earlier layers and the clip frame's background are not). Cheap false lead: looks like "stale read after mutation" (see `use-figma-stale-reads-after-mutation` in `../SKILL.md`) — but a repeat screenshot in a separate call (even after several read calls) gives the same empty result; this is NOT staleness.
**Pattern (workaround):** temporarily set `clipsContent=false` / `cornerRadius=0` on the frame — the mixed axis+rotated content then renders correctly (confirming the bug is in the clip pipeline, not the geometry). For the final round/rounded result either (a) don't mix 0° and 45° geometry inside a clip subtree at all (simplify the design to one orientation family — e.g. a GB flag built as an axis-aligned white+red cross only, without the diagonal saltire, instead of the full Union Jack), or (b) for shapes without diagonals, plain ELLIPSE/STAR (without custom rotation via vectorPaths) inside the clip frame render fine (e.g. a TR flag as a red circle + white crescent from two overlaid ELLIPSEs + `figma.createStar`, not a single rotated rectangle — worked first try).
**Symptom when trying to prove it via `figma.union`:** merging axis+rotated shapes into ONE `BOOLEAN_OPERATION` node (hoping to dodge a "sibling conflict") does NOT help — the union result itself renders empty inside a clip ancestor; hiding one of the two union nodes (white/red) doesn't restore the other's visibility — the whole clip subtree breaks together, not layer by layer.

### vectorpaths-data-requires-spaces

**Principle:** `vectorPaths.data` requires a space between the SVG command and its coordinates (`'M 0 90 L 60 70'`, not `'M0 90 L60 70'`) — the SVG standard allows both, but the Figma Plugin API fails; applies to all commands (M, L, C, Q, Z, H, V, …).
**Symptom:** error `Invalid command at M0`.
```js
// ❌ WRONG — fails with Invalid command
vector.vectorPaths = [{ windingRule: 'NONZERO', data: 'M0 90 L60 70 L120 80 L180 50 L240 60 L300 30' }];

// ✅ RIGHT — spaces between commands and numbers
vector.vectorPaths = [{ windingRule: 'NONZERO', data: 'M 0 90 L 60 70 L 120 80 L 180 50 L 240 60 L 300 30' }];
```

### vector-fills-overwrite-per-region

**Principle:** `vector.fills = [...]` is a global setter — it applies to all regions and destroys per-region fills of a multi-region VectorNetwork (several paths with different colours via `vectorNetwork.regions[i].fills`).
**Symptom:** a two-colour (or more) Vector becomes single-colour after an API fill edit.
**Pattern:** to keep multi-region colours, clone the Vector with `.clone()` (preserves per-region fills), then override selectively via `vectorNetwork.regions[i].fills`; or work with `vectorNetwork.regions` directly as a whole, not via `.fills`.
```js
// Discovery
const v = await figma.getNodeByIdAsync(vectorId);
console.log('paths:', v.vectorPaths?.length);         // >1 = multi-path
console.log('regions:', v.vectorNetwork?.regions?.length); // >1 = multi-region with own fills

// ❌ WRONG — overwrites per-region fills with one colour
vector.fills = [{ type: 'SOLID', color: { r: 1, g: 0, b: 0 } }];

// ✅ RIGHT — clone, then override regions selectively
const clone = vector.clone();
clone.vectorNetwork = { ...clone.vectorNetwork, regions: newRegionsArray };
```

### svg-viewbox-vs-node-composition

**Principle:** Web code often uses one SVG viewBox canvas with several `<path>`s at different x positions (viewBox overlay); in Figma every path becomes a separate Vector node, and side-by-side placement via cumulative x offsets duplicates the viewBox width and creates empty space between the parts.
**Symptom:** e.g. "Ex....... ample" — a giant gap between parts of a wordmark after placing the paths separately, each at its original viewBox position.
**Pattern:** before an SVG rebuild check overlay vs concatenation in the source. If the viewBox is shared — either merge all paths into one Vector with per-region fills (see `vector-fills-overwrite-per-region` above), or overlap-position them in a shared frame (NOT an auto-layout HORIZONTAL), or take a fundamentally different approach (TEXT nodes).

### patternpaint-type-exists-in-dts-but-runtime-rejects-it

**Principle:** `PatternPaint` (`{type:'PATTERN', sourceNodeId, tileType, scalingFactor, spacing, horizontalAlignment}`) exists as a full interface in `plugin-api-standalone.d.ts` (Figma documented pattern fills in the Plugin API), but assigning `node.fills = [{type:'PATTERN',...}]` in the `use_figma` runtime fails validation — the `PATTERN` type is missing from the actually accepted discriminator list.
**Symptom:** `Error: in set_fills: Property "fills" failed validation: Invalid discriminator value. Expected 'SOLID' | 'SHADER' | 'GRADIENT_LINEAR' | 'GRADIENT_RADIAL' | 'GRADIENT_ANGULAR' | 'GRADIENT_DIAMOND' | 'IMAGE' | 'VIDEO' at [0].type` — `PATTERN` is literally not in the accepted list despite the type being in the `.d.ts`.
**Pattern (working substitute for repeating patterns such as 45° hatching):** instead of paint-level tiling — build one small tile node (a FRAME with a base fill + overlay geometry of the pattern) once, then **clone it into a grid** (`Math.ceil(width/tileSize)+1` columns × `Math.ceil(height/tileSize)+1` rows) inside a container with `clipsContent=true`. For a 45° / period P / width W two-colour diagonal hatch (the equivalent of CSS `repeating-linear-gradient(45deg, …)`) — a `P×P` tile (where `P=2W`), base fill = colour B over the whole tile, on top — ONE vector polygon (not two separate triangles + a parallelogram — they form one continuous band): for W=4, P=8 the polygon is `M 0 0 L 4 0 L 8 4 L 8 8 L 4 4 Z` (a pentagon from (0,0) to (8,8) through the midpoints of the side edges) — with RECTANGULAR tiling of the clones this geometry joins without a visible seam.
```js
// tile source: 8x8, base=accent@30%, overlay pentagon=accent@100% (45°/period 8/width 4 stripe)
const tile = figma.createFrame();
tile.resize(8, 8); tile.clipsContent = true;
tile.fills = [{ type: 'SOLID', color: accentRGB, opacity: 0.3 }];
const stripe = figma.createVector();
stripe.resize(8, 8);
stripe.vectorPaths = [{ windingRule: 'NONZERO', data: 'M 0 0 L 4 0 L 8 4 L 8 8 L 4 4 Z' }]; // note the spaces — see vectorpaths-data-requires-spaces
stripe.fills = [{ type: 'SOLID', color: accentRGB }];
tile.appendChild(stripe);

// application: clone the tile into a grid inside a clipsContent container of any size
const cols = Math.ceil(targetWidth / 8) + 1, rows = Math.ceil(targetHeight / 8) + 1;
for (let r = 0; r < rows; r++) for (let c = 0; c < cols; c++) {
  const clone = tile.clone();
  container.appendChild(clone);
  clone.x = c * 8; clone.y = r * 8;
}
tile.remove(); // the master tile is no longer needed after cloning unless reuse is planned
```

### vector-resize-after-setvectornetwork-distorts-non-square-geometry

**Principle:** `vector.resize(w, h)` called AFTER `setVectorNetworkAsync` on hand-built geometry with a non-square natural bbox (e.g. a path wider than tall — 12×6) may not just scale the points proportionally but visually rotate the shape by 90° — while the `vectorNetwork.vertices` read back CORRECTLY correspond to a proportional scale arithmetically (in the observed case the local points (4,7)/(10,13)/(16,7) with a 12×6 bbox correctly recomputed to (0,0)/(10,20)/(20,0) with a 20×20 bbox — the numbers are right), yet the render shows not a "V" but a "<" — i.e. the bug is not in the data but in the render pipeline after resizing a non-proportional network.
**Symptom:** a simple hand-made chevron/tick/arrow assembled via `createVector` + `setVectorNetworkAsync` renders rotated 90° after `.resize` — while `node.vectorNetwork.vertices` read by the same script look geometrically right (a down-chevron stays a down-chevron on paper).
**Pattern:** don't build the network at an arbitrary scale counting on `.resize` — set the `vertices` directly in target pixel coordinates inside the desired bbox (`setVectorNetworkAsync` without a subsequent `.resize`). An isolated test on an empty page (a plain node without an auto-layout parent) is a cheap way to tell "a bug in my geometry" from "a bug in the resize pipeline" BEFORE spending time debugging in the context of a complex tree.
```js
// ❌ build at an arbitrary scale, then resize — risk of flipping a non-proportional network
await v.setVectorNetworkAsync({ vertices: [{x:4,y:7},{x:10,y:13},{x:16,y:7}], segments: [...] }); // bbox 12×6
v.resize(20, 20); // may visually rotate the shape 90°, although vertices read "right"

// ✅ straight in target coordinates inside the desired bbox — no resize needed
await v.setVectorNetworkAsync({ vertices: [{x:4,y:7},{x:10,y:13},{x:16,y:7}], segments: [...] }); // already 12×6, final scale
```

### ancestor-rotation-silently-flips-locally-correct-geometry

**Principle:** Checking `node.rotation` on the node alone is not enough — a parent (not necessarily the direct one; could be 2–3 levels up) may carry its own non-zero `rotation` inherited from an earlier design (e.g. an old icon was drawn in a rotated orientation and the wrapper compensated by rotating the container rather than the geometry). Any NEW node inserted into such a container and built geometrically correct in its local coordinate system inherits the parent rotation and renders turned — a standard `get_metadata`/XML dump does NOT show rotation (only x/y/width/height), so the bug can't be caught without an explicit walk up the parent chain.
**Symptom:** locally built geometry (verified by an isolated test on an empty page — renders correctly) suddenly renders rotated by a specific angle after insertion into the existing tree; structural checks of the node itself (`node.rotation===0`, `vectorNetwork` coordinates) show nothing.
**Pattern:** before building/inserting a directional icon (chevron, arrow, any asymmetric shape) into an EXISTING tree node — walk the `node.parent.parent...` chain up to PAGE and read every ancestor's `rotation`. If a non-zero one is found — either (a) compensate with an equivalent rotation on your node (`node.rotation = -parentRotation`, if the ancestor is a plain auto-layout frame without its own children-driven auto-resize — risk of conflict with auto-layout HUG measurement, see `vector-rotation-bbox-swap`), or (b) more robustly — draw the target geometry DIRECTLY in the rotated (pre-compensated) local coordinate system, without assigning `rotation` at all.
```js
// before inserting a directional icon — walk the ancestors and collect all rotations
let n = targetParent, chain = [];
while (n && n.type !== 'PAGE') { chain.push({ id: n.id, rotation: n.rotation ?? 0 }); n = n.parent; }
// a non-zero rotation somewhere in chain → either compensate via node.rotation, or
// pre-rotate the vertices by hand and insert them without .rotation at all (more robust — see `rotated-rectangle-rotation-property-wrong-pivot-use-relativetransform` above)
```

### vectorpaths-node-box-normalizes-to-path-bbox

**Principle:** A node's `vectorPaths` don't position it at `(0, 0)` — Figma normalises the node's box to the path's bounding box, so `x`/`y` come out equal to the bbox minimum, not zero. If the node must be planted at a specific origin, either author the path with that bbox minimum already baked in, or — when overwriting `vectorPaths` on an existing vector — delete the node and create a fresh one rather than reusing it (the stale box otherwise persists).
**Symptom:** a vector authored "from (0,0)" sits offset inside its parent by exactly the path's minimum x/y; re-assigning `vectorPaths` on the same node keeps the old box.

### ellipse-arcdata-inner-radius-zero-renders-a-pie-sector

**Principle:** `arcData` on an ELLIPSE with `innerRadius: 0` is a pie sector whatever the stroke: the stroke follows the sector's outline, both radii included, so a thick stroke never turns a sector into a progress arc. A ring segment is `innerRadius = 1 - thickness / radius` with a fill and no strokes; the track behind it is the same shape with `startingAngle: 0, endingAngle: 2π`.
**Symptom:** a progress ring renders as a wedge toward the centre while the full-circle track behind it looks right — a closed circle hides the radii.
**Pattern:** build track and progress with the same `innerRadius`, fills bound to variables, `strokes = []`; read `arcData` back in the same call and check `innerRadius > 0`.
```js
const inner = 1 - thickness / (size / 2);
track.arcData = { startingAngle: 0, endingAngle: Math.PI * 2, innerRadius: inner };
arc.arcData = { startingAngle: -Math.PI / 2, endingAngle: -Math.PI / 2 + Math.PI * 2 * pct, innerRadius: inner };
track.strokes = []; arc.strokes = [];
return { arc: arc.arcData }; // innerRadius must be > 0
```

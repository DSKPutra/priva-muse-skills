---
name: figma-plugin-api-rules/mcp-screenshots-export-visual-regression
description: Detail for mcp-and-environment — saving screenshots to disk, pixel/hash acceptance, and the three-layer visual-regression pipeline
---

# Screenshots, export, and visual regression — detail

## Saving a screenshot to disk

1. `get_screenshot(nodeId, fileKey)` is for viewing in the dialogue. By default it returns a **short-lived URL, not image bytes** — treat anything not consumed immediately as already expired. Either pass `enableBase64Response: true` for the image inline, or `curl` the URL to disk right away and read it from there.
2. The only other reliable way to save a node's screenshot to disk is a manual Export via Figma Desktop: select the node → Inspector → Export section → `+` → "Export [name]" → Save As dialogue → folder → Save.

Dead ends — don't spend calls on these:

- A desktop-screenshot tool with save-to-disk (e.g. a computer-use MCP) — saves the wrong window, not the one visible in the dialogue.
- `screencapture -D N` + `sips` — works only if you know the exact display number AND Figma hasn't moved to another file; unstable.
- `use_figma` + `exportAsync` → hex/bytes — the response is truncated at ~20 KB; a full PNG is never transferred.
- Chunked `exportAsync` — needs 10–15 `use_figma` calls per screenshot; burns the daily limit.
- `node.screenshot()` in `use_figma` — inline viewing only; doesn't save to disk.

## Pixel acceptance against a saved screenshot

Once both PNGs are on disk, use ImageMagick's `compare` outside the MCP call:

```bash
compare -metric AE approved.png now.png diff.png          # raw count of mismatched pixels
compare -metric AE -fuzz 2% approved.png now.png d2.png   # 0 = PASS (tolerates anti-aliasing noise)
```

## Hash-based proof an edit didn't move a pixel

Cheaper than a visual diff when the claim is "this changed structure but not appearance":

```js
// FNV-1a-style hash: no deps, fast enough before/after in the same call,
// good enough to catch "this export changed" without a full image diff.
function h(b) { let a = 0x811c9dc5; for (let i = 0; i < b.length; i++) { a ^= b[i]; a = (a * 16777619) >>> 0; } return b.length + ':' + a.toString(16); }
const before = h(await master.exportAsync({format: 'PNG'}));
/* edits */
return {identical: before === h(await master.exportAsync({format: 'PNG'}))};
```

## Visual regression via MCP

Checking a design edit (DS migration, rebind, refactor) for regressions by agents, without manually viewing screens. Three layers, cheap → expensive:

1. **Structural diff (free, no render).** `use_figma` dumps every document-level node of the page (w/h, position, mainComponent set key, variant, text) in both files (current vs backup) → comparison by id → categories: expected swap (key changed, geometry stable) vs flags (layout_shift / text / vis / removed / added). Catches the regression signal across the whole file without rate-limit cost.
2. **Pixel diff only on flagged screens.** `get_screenshot` in both files, `pixelmatch` (includeAA=false) → diff + ratio. Budget it against the daily MCP limit in `mcp-and-environment.md`.
3. **AI triage** of the flags: a vision agent separates real regressions from anti-aliasing noise.

Key facts:

- Figma duplicates preserve node ids → match by id; exclude synthetic `;` ids (instance-internal — they spawn phantom removed/added on swaps).
- Paginate structural dumps to the `use_figma` return budget in `mcp-and-environment.md`: `LIMIT≈80` (recompute for the actual budget, not for 25k).
- The diff mixes migration effects with the designer's intentional edits → user triage is always needed, never an automatic reject.
- Keep the implementation in your own tooling notes — it is reusable across files, unlike the node ids it runs on.

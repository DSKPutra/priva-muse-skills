# text-and-styles detail — bulk dictionary text localization

Read when translating/replacing text scattered over a page (tens to hundreds of TEXT nodes, including inside INSTANCEs).

Do it in ONE atomic `use_figma` script: recursive tree walk (descending into INSTANCE children — `node.children` works on instances too) → look up `node.characters` in a JS source→target dictionary → on a match, `getStyledTextSegments(['fontName'])` + `loadFontAsync` per segment → `node.characters = target`. Atomicity means even 200+ mutations in one call either all apply or, on an error midway, none do; nothing to roll back. A dictionary of identical strings (e.g. "Section name" occurring 12 times in different instances) covers all occurrences with one `DICT[chars]` lookup, instead of finding each node in dozens of calls.

```js
// Step 1 (read-only): collect a DEDUPLICATED text inventory — TSV/a compact format
// (not JSON with a full id array per entry — on pages with 150+ unique strings
// that exceeds the response token limit; see get-metadata-no-nodeid-timeout-on-huge-pages in mcp-and-environment.md).
figma.skipInvisibleInstanceChildren = true;
const CONTAINER_TYPES = new Set(['FRAME','COMPONENT','COMPONENT_SET','INSTANCE','GROUP','SECTION','PAGE','BOOLEAN_OPERATION']);
const dedup = new Map();
function walk(node) {
  if (node.visible === false) return;
  if (node.type === 'TEXT') {
    if (!dedup.has(node.characters)) dedup.set(node.characters, { count: 0, id: node.id });
    dedup.get(node.characters).count++;
    return;
  }
  if (CONTAINER_TYPES.has(node.type) && node.children) node.children.forEach(walk);
}
page.children.forEach(walk);
return { total: dedup.size, tsv: Array.from(dedup.entries()).map(([c, v]) => `${c}\t${v.count}\t${v.id}`).join('\n') };

// Step 2 (offline, not in use_figma): build the source→target dictionary from the found strings,
// checking each against the source of truth (the project's i18n JSON / a live staging) — don't translate "by eye".
// Data strings (slugs, IDs, dates, phones, enum codes like "STATUS_A"/"STATUS_B") — do NOT include
// in the dictionary; they stay unchanged automatically (a lookup miss = skip).

// Step 3 (write, one atomic call): the same walk, now with a mutation by dictionary.
const DICT = { "Source label": "Target translation", /* ... */ };
const fontCache = new Set();
async function apply(node) {
  if (node.visible === false) return;
  if (node.type === 'TEXT') {
    const t = DICT[node.characters];
    if (t && t !== node.characters) {
      for (const seg of node.getStyledTextSegments(['fontName'])) {
        const key = `${seg.fontName.family}|${seg.fontName.style}`;
        if (!fontCache.has(key)) { await figma.loadFontAsync(seg.fontName); fontCache.add(key); }
      }
      node.characters = t;
    }
    return;
  }
  if (CONTAINER_TYPES.has(node.type) && node.children) for (const c of node.children) await apply(c);
}
for (const c of page.children) await apply(c);

// Step 4 (read-only verify): a repeat walk with a regex filter (e.g. /[A-Za-z]/) —
// what remains must be ONLY the expected data (slugs/enum/dates), not forgotten UI text.
```

`fontCache` matters for throughput, not correctness: without it `loadFontAsync` runs once per mutated node (200+ calls instead of a handful of unique `family|style` pairs).

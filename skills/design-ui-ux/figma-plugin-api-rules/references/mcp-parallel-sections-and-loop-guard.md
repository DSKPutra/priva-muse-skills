---
name: figma-plugin-api-rules/mcp-parallel-sections-and-loop-guard
description: Detail for mcp-and-environment — page-level coordination after parallel section growth, and the infinite-loop / LCG / PreToolUse loop-guard analysis
---

# Parallel sections and loop guard — detail

## Parallel agents growing sibling sections

When several parallel workflow agents independently fix/re-lay content inside their own SECTION nodes (each in isolation — the right pattern to avoid write conflicts) and at least one agent **grows its section** (`resizeWithoutConstraints`), none of them sees neighbouring sections. If sections originally stood flush, growth eats the gap and the page acquires a new section-on-section overlap that didn't exist before the parallel pass. Each section alone screenshots perfectly tidy; the overlap is only visible page-level, where later z-order neighbours cover/clip earlier ones.

A separate trap: the final checking agent may read different sections' bboxes with different methods (a `use_figma` direct read of `node.x` vs a `get_metadata` XML dump). If those coordinate spaces diverge even slightly, the check gives a falsely clean result for some pairs. Don't trust bbox comparisons of mixed provenance.

Pattern:

1. After a parallel pass in which any agent may have grown its section, run a separate sequential (not parallel) final pass reading `x/y/width/height` of all affected top-level SECTION nodes in one script (`node.x`/`node.y`/`node.width`/`node.height` directly, no mixed sources) and compute pairwise bbox intersections arithmetically.
2. Fix intersections by shifting `.x`/`.y` of the SECTION itself, without touching content inside: a section's children are stored in coordinates local to the section's origin (like a FRAME), so shifting `section.x` moves the whole section with its content as one.
3. Build the "who can collide with whom" graph from actual Y-range intersection (non-overlapping Y is automatically safe at any X) and resolve remaining X conflicts by a sequential left-to-right shift with a constant gap (100–200 px, by the file's convention).

```js
// Final check with ONE method on ALL sections — don't mix use_figma and get_metadata
const ids = ['id1', 'id2', 'id3'];
const boxes = [];
for (const id of ids) {
  const n = await figma.getNodeByIdAsync(id);
  boxes.push({ id, x: n.x, y: n.y, right: n.x + n.width, bottom: n.y + n.height });
}
// pairwise intersections arithmetically, then fix by shifting section.x (not the content inside)
```

## Infinite loop in a plugin script

A non-terminating loop in a `use_figma` script does **not** return a timeout error — the plugin sandbox is single-threaded, the hung script stops responding, the MCP session degrades with it, and the proxy reports a "MCP server connection lost"-style error. All symptoms point at infrastructure; the bug is in the authored script. Distinct from `get_metadata` timing out on a huge page (`Tool call timed out waiting for server response`, server-side heavy dump, live transport).

Diagnostic signature: a transport-looking error **deterministic for one specific script** (6 of 6 attempts) and **absent for trivial scripts** on the same connection, while earlier in the same session definitely heavy calls passed (80 text mutations, multi-kilobyte recursive dumps). Payload size is not a variable — don't spend attempts shrinking it.

Pattern: don't retry. Re-read the script for a loop whose continuation depends on generated data (`while`, `do-while`, `for(;;)`, recursive retry, rejection sampling). Such a loop must carry (1) a literal iteration ceiling checked every pass and (2) a `throw` on exhaustion with the loop's state in the message — never a silent `break`. Better still, a closed form instead of a search.

```js
// ❌ hangs dead if the predicate is unsatisfiable — and looks like infrastructure failure
while (out.length < N) { const v = gen(seed++); if (!used.has(v)) out.push(v); }

// ✅ a search with a ceiling and a loud failure
for (let seed = 0, guard = 0; out.length < N; seed++) {
  if (++guard > 10000) throw new Error('search exhausted after ' + guard + ' tries, found ' + out.length + '/' + N);
  const v = gen(seed); if (!used.has(v)) out.push(v);
}
// ✅✅ better: a closed form, injective by construction — nothing to search for
```

### The adjacent LCG trap

A generator `s = (Math.imul(s, 1103515245) + 12345) >>> 0; out += hex[s % 16]` takes the low 4 bits. The low k bits of an LCG modulo 2^32 have period ≤ 2^k, because `(a·s + c) mod 16` depends only on `s mod 16`. Result: the whole output is a function of `seed % 16` — **exactly 16 distinct values over the whole 32-bit seed space**, each a rotation of one cycle (`674d2309efc5ab81`). So "unique" values silently duplicate every 16 seeds, and a search for an unused value becomes unsatisfiable once 16 are used.

For pseudo-random mock data take an avalanche mixer (murmur3 `fmix32` — a composition of bijections on Z/2^32, injective by construction) and render the uniqueness-bearing field from the full 32 bits without truncation; uniqueness is then proven, not searched for. Cheap safeguard at the script's start: `if ((Math.imul(0x85ebca6b, 3) >>> 0) !== 2445500225) throw...` — the injectivity proof relies on a spec-correct `Math.imul`, and sandbox behaviour isn't directly observable.

### Honest caveats

The link "hang → precisely this error string" is a plausible reconstruction, not an observation: proxy/session internals are inaccessible, and the "connection lost" string hadn't appeared before this case. One trivial ping without any loops also failed (1 of 4) — most likely the teardown window after the hang (~65–70%), but an independent transient (~30–35%) isn't ruled out. Don't automatically attribute a failure of a loop-free call to a second bug in the script. Raw call timestamps would have separated these hypotheses — keep them in the next such investigation.

### Mechanical rail: a PreToolUse loop guard

Worth building once rather than relying on memory. A PreToolUse hook on `use_figma` calls (matcher `use_figma`, in the agent's hook configuration) reads the code before sending and **blocks** (`permissionDecision: deny`) two provably dangerous forms: (1) a search with a membership check (`.has`/`.includes`/`.indexOf`) inside a loop with no `throw` anywhere in the script (the literal form of the incident; caught in both `while` and `for` spellings); (2) `while(true)`/`for(;;)` without a single `break`/`return`/`throw`. Everything else is a warning, not a block.

Deliberately narrow: the first version blocked any `while` without a "hint word" and, on measurement, rejected 9 of 11 loops taken verbatim from this pack (8 of which provably terminate) — the standard `while (stack.length)` tree walk and the parent-chain pass. A tool with that false-positive rate gets disabled and stops catching anything. Opt-out is a comment `// LOOP-GUARD: <why it terminates>` — specifically a comment; a marker inside a string literal deliberately doesn't count.

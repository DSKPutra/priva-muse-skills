# Models C detail: test prompts and quant benchmark results

Detail for `llms-full-models-c.md`, from the docs.unsloth.ai snapshot (pages 48–55). These are Unsloth's own qualitative tests, not independent benchmarks; the verbatim generated code from the snapshot is not kept.

## The two test prompts (reused across model pages)

Flappy Bird (introduced with the DeepSeek-R1 1.58-bit quants): "Create a Flappy Bird game in Python. You must include these things: 1. You must use pygame. 2. The background color should be randomly chosen and is a light shade. Start with a light blue color. 3. Pressing SPACE multiple times will accelerate the bird. 4. The bird's shape should be randomly chosen as a square, circle or triangle. The color should be randomly chosen as a dark color. 5. Place on the bottom some land colored as dark brown or yellow chosen randomly. 6. Make a score shown on the top right side. Increment if you pass pipes and don't hit them. 7. Make randomly spaced pipes with enough space. Color them randomly as dark green or light brown or a dark gray shade. 8. When you lose, show the best score. Make the text inside the screen. Pressing q or Esc will quit the game. Restarting is pressing SPACE again. The final game should be inside a markdown section in Python. Check your code for errors and fix them before the final markdown section."

Heptagon (from r/LocalLLaMA): 20 numbered balls (same radius; colours #f8b862, #f6ad49, #f39800, #f08300, #ec6d51, #ee7948, #ed6d3d, #ec6800, #ec6800, #ee7800, #eb6238, #ea5506, #ea5506, #eb6101, #e49e61, #e45e32, #e17b34, #dd7a56, #db8449, #d66a35) drop from the centre of a heptagon spinning 360° per 5 seconds; gravity, friction, realistic wall bounces, ball-ball collisions, spin shown by the numbers; bounce height capped below heptagon radius but above ball radius; no pygame — only tkinter, math, numpy, dataclasses, typing, sys; single Python file; collision detection implemented from scratch.

## DeepSeek-R1 Dynamic vs basic imatrix quants (Flappy Bird, seeds 3407–3409)

Scored out of ~10 across the prompt requirements plus runnable. Full write-up: unsloth.ai/blog/deepseekr1-dynamic.

| Quant | Dynamic size / avg | Basic size / avg | Notes |
|---|---|---|---|
| IQ1_S (1.58-bit) | 131 GB / 6.92 | 133 GB / 0 | Dynamic: near-complete games but syntax errors (`score =!inc`, `score =B4`, `score =3D 0`), not runnable. Basic: no code, repeats phrases forever. |
| IQ1_M | 158 GB / 9.08 | 149 GB / 1.67 | Dynamic: all runnable, minor issues (fast/hard, land unclear, background not changing). Basic: black screen / no code / syntax errors. |
| IQ2_XXS | 183 GB / 9.17 | 175 GB / 6.17 | Dynamic: one 10/10 ("extremely good"), one global-declaration syntax error. Basic: bracket/NameErrors, quit/score failures. |

## Other snapshot test outcomes

- Llama 4: even full BF16 could not complete Flappy Bird or the heptagon test appropriately in Unsloth's testing (multiple inference providers, imatrix or not, other quants, HF inference). Multiple runs plus asking the model to find/fix bugs resolved most issues.
- Kimi K2: described as one of the only models to one-shot Flappy Bird, heptagon, and other tests even at 2-bit.
- DeepSeek-V3-0324: dynamic 2-bit produced a playable Flappy Bird and solved the heptagon; standard 2-bit failed both (background, collision). Dynamic 2.7-bit (230 GB) solved the heptagon; float8 output also shown for comparison.
- DeepSeek-R1 1.58-bit dynamic quant produced a working Flappy Bird in the blog demo, vs the original R1.
- QwQ-32B: with the sampler-order fix, Q4_K_M produced a runnable Flappy Bird; without it, looping and subtly wrong Python (e.g. `pipes.clear()` before definition); repeat-penalty 1.5 produced obviously broken syntax; BF16 also failed without the fix.

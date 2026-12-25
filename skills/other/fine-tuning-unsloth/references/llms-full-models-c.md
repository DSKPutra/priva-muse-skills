# Unsloth models C: Llama 4, Kimi K2, Grok 2, Devstral, DeepSeek-V3-0324, DeepSeek-R1, QwQ-32B

Curated from pages 48–55 of the docs.unsloth.ai snapshot installed with this skill. Model/version/"latest" claims, sizes, and repo names are as of that snapshot — verify upstream before relying on them; snapshot contradictions are flagged where they occur. The snapshot contains **no Phi-4 Reasoning page** — nothing here covers Phi-4. Quant tables, full run commands, templates/system prompts, and test results are in the detail files at the end.

## Shared patterns

- **Dynamic GGUFs** (`UD-` prefix): MoE layers quantized selectively to lower bits, attention/other layers left at 4–6 bit, using calibration data (conversational/coding/reasoning); imatrix quants work in llama.cpp and Open WebUI. Later pages call this Dynamic 2.0 and claim best 5-shot MMLU/KL-divergence for the size. Non-UD uploads still use the calibration dataset.
- **MoE CPU offload** for the big MoE models: `-ot ".ffn_.*_exps.=CPU"` puts all expert layers in RAM so the rest fits one GPU; offload only `(up|down)` or `(up)` projections as VRAM allows. Best speed when RAM+VRAM ≥ quant size; below that llama.cpp mmaps from disk and slows sharply.
- llama.cpp defaults `min_p` to 0.1; nearly every page here overrides it to 0.01 or lower. `--seed 3407` throughout the examples. Build/download recipes and per-model commands: detail file.

## Llama 4 (Scout 109B, Maverick 402B)

Text and vision, improved tool calling. Scout (17B-16E): full 113 GB, 1.78-bit 33.8 GB, fits 24 GB VRAM at ~20 tok/s; use 2.42-bit IQ2_XXS (38.6 GB) or larger for best results. Maverick (17B-128E): full 422 GB, 1.78-bit 122 GB, ~40 tok/s on 2×48 GB (tutorial also runs it on 2×24 GB with MoE offload). Calibration ~250K tokens (Scout) / ~1M (Maverick). Context up to 10M (examples use 16384).

Settings (Meta): temperature 0.6, min_p 0.01, top_p 0.9. Template `<|header_start|>user<|header_end|>\n\n...<|eot|><|header_start|>assistant<|header_end|>\n\n`; BOS `<|begin_of_text|>` auto-added, never add manually. Optional Meta system prompt in the templates detail file.

Quantization notes: Scout vision layers, MoE router, and some layers left unquantized (see `...-unsloth-dynamic-bnb-4bit`; also plain bnb-4bit/8bit repos); MoE `nn.Parameter` had to become `nn.Linear` for 4-bit quantization, patching the HF implementation. Maverick interleaves dense/MoE layers; MoE layers 1, 3, 45 would not calibrate and stayed 3/4-bit. Chunked attention: no attending past the 8192 boundary. Even full BF16 failed Unsloth's Flappy Bird/heptagon tests; multiple runs plus asking the model to fix its bugs resolved most issues.

## Kimi K2 (1T, Moonshot AI)

Kimi-K2-Instruct plus the September 2025 K2-Instruct-0905 update (same settings, rename the repo: `unsloth/Kimi-K2-Instruct-0905-GGUF`). Full/Q8 is 1.09 TB (~8×H200); smallest dynamic quant 245 GB. Needs ≥250 GB disk; the real requirement is disk+RAM+VRAM ≥250 GB — 1×24 GB GPU works with MoE offload (~5 tok/s with 256 GB RAM), and below 250 GB combined memory disk offloading drops speed under 1 tok/s. Recommended balance: UD-Q2_K_XL, 381 GB. (Snapshot inconsistency: intro calls 245 GB "1.8-bit", a download comment calls UD-TQ1_0 281 GB; the quant table in the detail file is the consistent source.)

Settings (Moonshot): temperature 0.6, min_p 0.01 recommended. System prompt `You are a helpful assistant` (or `You are Kimi, an AI assistant created by Moonshot AI.`). Template wraps roles as `<|im_system|>system<|im_middle|>...<|im_end|>`, likewise `im_user`/`im_assistant`. Examples use `--cache-type-k q4_0`, ctx 16384.

Tokenizer: near-identical to GPT-4o's regex (numbers in 1–3 digit groups) plus extra Han-character handling; correct EOS is `<|im_end|>`, not `[EOS]`, fixed in Unsloth conversions. 16 Jul 2025: tokenizer update for multiple tool calls. 18 Jul 2025: system-prompt/template fix — old checkpoints need the first GGUF split redownloaded or a standalone `chat_template.jinja`. Claimed to one-shot the Flappy Bird and heptagon tests even at 2-bit.

## Grok 2 (270B, xAI; aka Grok 2.5)

Full precision 539 GB; dynamic 3-bit Q3_K_XL runs on a 128 GB Mac or 24 GB VRAM + 128 GB RAM at 5+ tok/s, with at least 120 GB RAM recommended (snapshot gives its size as both 118 and 126 GB — check the repo). 8-bit ~300 GB fits 1×80 GB with MoE offload (~5 tok/s with 200 GB RAM). Recommended UD-Q2_K_XL (2.71-bit) or above. Repo `unsloth/grok-2-GGUF`.

**Must use `--jinja`** or results are wrong. Context max 128K (131072). No official sampling parameters; snapshot uses temperature 1.0, min_p 0.01, top_p 0.95. Snapshot-era caveat: running it required building llama.cpp from PR 15539 — check if merged before repeating that. Long context: quantize KV cache (`--cache-type-k/v`, `_1` variants more accurate but slower; V-cache needs a Flash Attention build); `llama-parallel` for high throughput.

## Devstral (Mistral, agentic coding)

Devstral-Small-2507 ("1.1", July 2025; original 2505 May 2025), fine-tuned from Mistral-Small-3.1-24B, 128K context, text-only (vision encoder removed). 53.6% SWE-bench verified, claimed #1 open model there at 10 Jul 2025. Unsloth GGUFs add tool-calling support and chat-template fixes; use Mistral's official or Unsloth downloads to get the correct system prompt/template, and **`--jinja`** to enable the system prompt. Remove `<bos>` from raw prompts (auto-added).

Settings (Mistral): temperature 0.0–0.15, min_p 0.01; examples add top_k 64, top_p 0.95, repeat-penalty 1.0, `--cache-type-k q8_0`, ctx 131072, quant UD-Q4_K_XL. System prompt is an OpenHands derivative (full text linked from the templates detail file). Ollama: `OLLAMA_KV_CACHE_TYPE=q8_0 ollama run hf.co/unsloth/Devstral-Small-2507-GGUF:UD-Q4_K_XL`. Experimental vision: grafted Mistral 3.1 encoder via `mmproj-F16.gguf` + `llama-mtmd-cli`.

Fine-tuning: supported like Mistral Small 3.1 (snapshot claims 2× faster, 70% less VRAM, 8× longer context); fits a 24 GB L4 but exceeds 16 GB, so no free Colab — Kaggle dual-GPU was the free route. Update first if local/old: `pip install --upgrade --force-reinstall --no-cache-dir unsloth unsloth_zoo`.

## DeepSeek-V3-0324 (671B, March 2025 update)

DeepSeek's claimed gains over V3: MMLU-Pro 81.2% (+5.3), GPQA +9.3, AIME +19.8, LiveCodeBench +10.0. Float8 original 715 GB; suggested dynamic quant 2.71-bit Q2_K_XL (231 GB), 2.42-bit also good. Snapshot inconsistencies: 1.78-bit size given as both ~151 and 173 GB, and the download snippet's repo (`...-GGUF-UD`) differs from the table links (`unsloth/DeepSeek-V3-0324-GGUF`) — verify before downloading. For faster running, the snapshot points to the DeepSeek-R1-0528 guide (models B).

Settings (DeepSeek): temperature 0.3 (0.0 for coding), min_p 0.00 official / 0.01 works. Template `<｜User｜>...<｜Assistant｜>`; BOS `<｜begin▁of▁sentence｜>` auto-added, don't add manually; optional Chinese system prompt in the snapshot is dated 24 March — update it if used. **KV cache: q8_0, not q4_0** (4-bit noticeably worse). 61 layers; `--n-gpu-layers` ~2 on 24 GB, ~19 on 80 GB for the 2.51-bit-class quant (full table in detail file); 128 GB Mac ~59 layers. The snapshot's Mac example contradicts its own advice (q4_0, temp 0.6) — follow the guidance, not the example.

Findings: `down_proj` is extremely quantization-sensitive (dynamic quants redone with 3-bit minimum there); Flash Attention build speeds decoding; set `CMAKE_CUDA_ARCHITECTURES` to cut compile time. Dynamic 2-bit passed Flappy Bird and heptagon where standard 2-bit failed.

## DeepSeek-R1 (671B) and 1.58-bit Dynamic quants

Original R1 guide; snapshot points to the R1-0528 (28 May 2025) guide as the update. Smallest dynamic quant UD-IQ1_S is 131 GB (1.58-bit); table up to UD-Q2_K_XL 212 GB in the detail file.

Settings: temperature 0.6, **`--min-p 0.05`** especially for the 1.58-bit model (counters rare-token predictions). Examples use `--cache-type-k q4_0` (unlike V3-0324's q8_0 advice), ctx 8192, `-no-cnv` with raw `<｜User｜>...<｜Assistant｜>` prompts. 61 layers: 1.58-bit offloads 7 layers on 24 GB, 33 on 80 GB, all on 2×80 GB; 128 GB Mac ~59. Merge GGUF splits with `llama-gguf-split --merge` for Ollama/Open WebUI.

Template/tokenizer: BOS forcibly added and EOS separates turns — use `add_special_tokens=False` to avoid double BOS, skip BOS in GGUF prompts. `<think>`/`</think>` are dedicated tokens; ID mappings for R1 and the Qwen/Llama distills are in the templates detail file. Padding bug: R1 and distills set pad = EOS, causing endless generation when fine-tuning (EOS masked as -100); Unsloth uploads fix the pad token per family.

1.58-bit evidence (Flappy Bird, seeds 3407–3409, blog: unsloth.ai/blog/deepseekr1-dynamic): dynamic vs basic imatrix averages — IQ1_S 6.92 vs 0, IQ1_M 9.08 vs 1.67, IQ2_XXS 9.17 vs 6.17. Basic 1-bit produced no code at all; dynamic IQ1_S was near-complete but not runnable (syntax errors), IQ1_M/IQ2_XXS mostly runnable.

## QwQ-32B (Qwen reasoning model)

Known problems: infinite generations, repetition, `<think>` display, fine-tuning token bugs. Unsloth uploads (`QwQ-32B-GGUF`, dynamic 4-bit `QwQ-32B-unsloth-bnb-4bit`, `QwQ-32B-bnb-4bit`, 16-bit `QwQ-32B`) carry fixes for fine-tuning/vLLM/Transformers; vLLM ≥0.7.3 (20 Feb 2025) loads dynamic 4-bit quants.

Official settings: temperature 0.6, top_k 40, top_p 0.95, min_p 0.00, repetition penalty 1.0. Template `<|im_start|>user\n...<|im_end|>\n<|im_start|>assistant\n<think>\n`. Force min_p down from llama.cpp's 0.1 default (tutorial uses 0.01 despite the "force 0.0" warning).

**Endless-generation fix (llama.cpp):** if using repetition penalty >1.0, reorder samplers to `--samplers "top_k;top_p;min_p;temperature;dry;typ_p;xtc"` (default puts dry/temperature differently). Without it, output loops and Python syntax breaks — even at BF16; repeat-penalty 1.5 is far worse. Tutorial: repeat-penalty 1.1, `--dry-multiplier 0.5`; raise repeat-penalty to 1.2–1.3 if still looping. Dry penalty 0.8 caused coding syntax issues in their tests. Fallbacks: temperature 1.5 / min_p 0.1 / top_k 0 / top_p 1.0, or plain settings with min_p 0.0. Ruled out as causes: YaRN context handling (32K native, ×4 to 128K), RMS-norm epsilon, tokenizer ID mismatch.

Other fixes: if `<think>` traces don't show, remove `<think>\n` from the Jinja generation prompt (model must then emit it itself — exact edit in templates detail). Fine-tuning tokenizer: EOS `<|im_end|>` correct; snapshot text says pad should be `<|vision_pad|>` but its snippet shows `<|endoftext|>` — check the repo's tokenizer_config.json.

## Detail Files

All under `~/workspace/custom-skills/fine-tuning-unsloth/references/`. Open with `muse.read` only the file matching the task.

- `models-c-quant-tables.md` — every GGUF quant table (Llama 4 Scout/Maverick, Kimi K2, Grok 2, DeepSeek-V3-0324/R1), Devstral/QwQ upload repos, and 61-layer GPU offload tables. Open when choosing a quant or sizing hardware.
- `models-c-run-commands.md` — shared llama.cpp build/download recipes, MoE offload and KV-cache options, and per-model llama.cpp/Ollama commands. Open when actually running one of these models.
- `models-c-templates-tokens.md` — Llama 4 system prompt, Kimi/Devstral/DeepSeek/QwQ templates and system prompts, DeepSeek token-ID mappings and padding fix, QwQ Jinja edit. Open for prompt-format or tokenizer questions.
- `models-c-tests-benchmarks.md` — Flappy Bird and heptagon test prompts, R1 dynamic-vs-basic scores, and other snapshot test outcomes. Open when citing quant-quality evidence.

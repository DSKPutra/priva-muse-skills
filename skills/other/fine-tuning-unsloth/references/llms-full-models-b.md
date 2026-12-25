# Unsloth models B: Gemma 3, Gemma 3n, Qwen3, Qwen3-2507, DeepSeek-R1-0528, Magistral

Curated from pages 41–47 of the former `llms-full.md` dump (docs.unsloth.ai snapshot; signed image-token parameters were stripped). Model, size and "new/latest" claims are as of that snapshot — verify upstream/Hugging Face before relying on them. Repeated llama.cpp/Ollama/download boilerplate is stated once under Shared patterns; upload inventories, quant tables, system prompts and technical analyses are in the detail files at the end. The snapshot's model-tutorials index is in the Qwen/DeepSeek detail file.

## Shared patterns (all models below)

Build llama.cpp (use `-DGGML_CUDA=OFF` for CPU-only; Gemma tutorials use `-DBUILD_SHARED_LIBS=ON` and add `llama-quantize llama-mtmd-cli` targets, Qwen/DeepSeek/Magistral use `OFF`):

```bash
apt-get update
apt-get install pciutils build-essential cmake curl libcurl4-openssl-dev -y
git clone https://github.com/ggml-org/llama.cpp
cmake llama.cpp -B llama.cpp/build -DBUILD_SHARED_LIBS=OFF -DGGML_CUDA=ON -DLLAMA_CURL=ON
cmake --build llama.cpp/build --config Release -j --clean-first --target llama-cli llama-gguf-split
cp llama.cpp/build/bin/llama-* llama.cpp
```

Download a quant (or pull directly with llama.cpp `-hf <repo>:<quant>`; set `HF_HUB_ENABLE_HF_TRANSFER=0` if rate-limited, as the 235B guides do; `export LLAMA_CACHE="folder"` forces `-hf` downloads to a chosen folder):

```python
# pip install huggingface_hub hf_transfer
import os
os.environ["HF_HUB_ENABLE_HF_TRANSFER"] = "1"
from huggingface_hub import snapshot_download
snapshot_download(repo_id="unsloth/<repo>-GGUF", local_dir="unsloth/<repo>-GGUF",
                  allow_patterns=["*UD-Q4_K_XL*"])  # quant glob of choice; add "mmproj-BF16.gguf" for vision
```

- Ollama: `curl -fsSL https://ollama.com/install.sh | sh` (after `apt-get install pciutils -y`), then `ollama run hf.co/unsloth/<repo>-GGUF:<quant>`; call `ollama serve` in another terminal if it fails. Unsloth HF uploads carry fixes and suggested parameters in `params`. Ollama in these guides runs models up to 32B; the big MoE models are llama.cpp-only except single-file TQ1_0 quants.
- Memory rule: for full speed (roughly 5–6+ tok/s in these guides) combined VRAM+RAM should meet or exceed the quant size; less still runs, slower. `--n-gpu-layers 99` offloads all layers; lower it on OOM, drop it for CPU-only. `--threads` sets CPU threads (`-1` = maximum).
- MoE CPU offload: `-ot ".ffn_.*_exps.=CPU"` puts all MoE experts on CPU so non-MoE layers fit one GPU. With more VRAM, offload less: `-ot ".ffn_(up|down)_exps.=CPU"`, then `-ot ".ffn_(up)_exps.=CPU"`. Layer-range example, gate/up/down from layer 6 on: `-ot "\.(6|7|8|9|[0-9][0-9]|[0-9][0-9][0-9])\.ffn_(gate|up|down)_exps.=CPU"`.
- Long context / speed: quantize the KV cache, `--cache-type-k`/`--cache-type-v` in `f32 f16 bf16 q8_0 q4_0 q4_1 iq4_nl q5_0 q5_1` (default f16; `_1` variants slightly slower, more accurate — try `--cache-type-k q4_1`). V-cache quantization needs llama.cpp built with `-DGGML_CUDA_FA_ALL_QUANTS=ON` and `--flash-attn`. `llama-parallel` is the high-throughput mode.
- Unsloth Dynamic 2.0 GGUFs use a calibration dataset tuned for conversational, coding and language tasks; `UD` in a quant name marks Dynamic. Update Unsloth before fine-tuning a new model: `pip install --upgrade --force-reinstall --no-cache-dir unsloth unsloth_zoo`.
- The guides' smoke test is a "Flappy Bird in pygame" prompt run in `-no-cnv` mode.

## Gemma 3

Sizes 270M (added 14 Aug 2025), 1B, 4B, 12B, 27B; 270M and 1B are text-only, larger models handle text and vision; 128K context. GGUF, Dynamic 4-bit and 16-bit uploads per size are inventoried in the Gemma detail file. Unsloth claims to be the only framework working for Gemma 3 inference and training on float16 machines, so free Colab Tesla T4s work; the float16-overflow analysis and fix are in the detail file.

Settings (Gemma team): temperature 1.0, top_k 64, top_p 0.95, min_p 0.0 (0.01 works well; llama.cpp default is 0.1), repetition penalty 1.0 (disabled). Chat template: `<bos><start_of_turn>user\nHello!<end_of_turn>\n<start_of_turn>model\nHey there!<end_of_turn>\n<start_of_turn>user\nWhat is 1+1?<end_of_turn>\n<start_of_turn>model\n`. Inference engines auto-add `<bos>` — never add a second one; ignore it when prompting.

```bash
ollama run hf.co/unsloth/gemma-3-27b-it-GGUF:Q4_K_XL   # swap size/quant, e.g. gemma-3-270m-it-GGUF:Q8_K_XL
./llama.cpp/llama-mtmd-cli -hf unsloth/gemma-3-4b-it-GGUF:Q4_K_XL
./llama.cpp/llama-mtmd-cli \
    --model unsloth/gemma-3-27b-it-GGUF/gemma-3-27b-it-Q4_K_XL.gguf \
    --mmproj unsloth/gemma-3-27b-it-GGUF/mmproj-BF16.gguf \
    --threads 32 --ctx-size 16384 --n-gpu-layers 99 --seed 3407 --prio 2 \
    --temp 1.0 --repeat-penalty 1.0 --min-p 0.01 --top-k 64 --top-p 0.95
```

On a phone, use a GGUF app (AnythingLLM mobile on Android, ChatterUI); watch RAM/heat and prefer Gemma 3 270M or Gemma 3n. Fine-tuning notebooks: 270M (teaches chess-move prediction) https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Gemma3_\(270M\).ipynb, 4B text `Gemma3_(4B).ipynb` and 4B vision `Gemma3_(4B)-Vision.ipynb` in the same repo; RL is also supported. Full fine-tuning warning: on float16 devices all layers default to float32 while Unsloth expects float16 and upcasts dynamically — run `model.to(torch.float16)` after loading, or use a bfloat16 GPU.

## Gemma 3n

Multimodal (image, audio, video, text) E2B and E4B, 140 languages, 32K context, 30s audio input, OCR, speech recognition and speech translation via prompts; inference was text-only at snapshot. Uploads and the MatFormer architecture are in the Gemma detail file. Settings, chat template and the double-`<bos>` warning are identical to Gemma 3. Ollama GGUF bugs were fixed — delete and redownload old quants (`ollama rm hf.co/unsloth/gemma-3n-E4B-it-GGUF:UD-Q4_K_XL`, then run it again).

```bash
ollama run hf.co/unsloth/gemma-3n-E4B-it-GGUF:UD-Q4_K_XL
./llama.cpp/llama-cli -hf unsloth/gemma-3n-E4B-it-GGUF:UD-Q4_K_XL -ngl 99 --jinja
./llama.cpp/llama-cli \
    --model unsloth/gemma-3n-E4B-it-GGUF/gemma-3n-E4B-it-UD-Q4_K_XL.gguf \
    --ctx-size 32768 --n-gpu-layers 99 --seed 3407 --prio 2 \
    --temp 1.0 --repeat-penalty 1.0 --min-p 0.00 --top-k 64 --top-p 0.95
```

Fine-tuning: like Gemma 3, unpatched Gemma 3n gives NaNs/infinities on float16 GPUs such as Colab T4s (Conv2D-weight cause and fix in detail file); Unsloth claims 1.5x faster, 50% less VRAM, 4x longer context. E4B notebooks: conversational `Gemma3N_(4B)-Conversational.ipynb`, `Gemma3N_(4B)-Audio.ipynb`, `Gemma3N_(4B)-Vision.ipynb`. Notebooks default to fine-tuning text layers; vision/audio layers need far more than free Colab/Kaggle's 15GB, but any subset can be selected:

```python
model = FastVisionModel.get_peft_model(
    model,
    finetune_vision_layers=False, finetune_language_layers=True,
    finetune_attention_modules=True, finetune_mlp_modules=True)
```

## Qwen3

Reasoning/instruction/agent models with thinking and non-thinking modes; Dynamic 2.0 GGUFs, native 128K context via YaRN from 40K, fine-tuning and RL including MoE (snapshot claims 2x faster, 70% less VRAM, 8x context; 14B fits a 16GB T4). Upload inventory (0.6B–235B-A22B) is in the Qwen/DeepSeek detail file; the 4B, 30B and 235B sizes were updated as Qwen3-2507 below.

Settings: non-thinking temperature 0.7, top_p 0.8; thinking temperature 0.6, top_p 0.95; both min_p 0.0 (0.01 works), top_k 20. Never use greedy decoding in thinking mode (degradation, endless repetition). ChatML template `<|im_start|>user\nWhat is 2+2?<|im_end|>\n<|im_start|>assistant\n`; non-thinking encloses an empty `<think>\n\n</think>\n\n`. Switch per turn with `/think` and `/no_think` in user/system prompts on llama.cpp/Ollama (the Ollama section writes `/nothink` — the guides are inconsistent); on transformers/vLLM use `enable_thinking=True` (default) or `False` in `tokenizer.apply_chat_template`.

```bash
ollama run hf.co/unsloth/Qwen3-8B-GGUF:UD-Q4_K_XL   # if looping, Ollama may have set ctx 2048 — bump to 32000
./llama.cpp/llama-cli \
    --model unsloth/Qwen3-14B-GGUF/Qwen3-14B-UD-Q2_K_XL.gguf \
    --threads 32 --ctx-size 16384 --n-gpu-layers 99 -ot ".ffn_.*_exps.=CPU" \
    --seed 3407 --prio 3 --temp 0.6 --min-p 0.0 --top-p 0.95 --top-k 20 -no-cnv
```

235B-A22B is llama.cpp-only: download `unsloth/Qwen3-235B-A22B-GGUF` `*UD-Q2_K_XL*` and run as above with that file.

Fine-tuning: to retain reasoning, mix 75% reasoning / 25% non-reasoning data (the conversational notebook uses NVIDIA open-math-reasoning + FineTome). Notebooks: 14B reasoning+conversational (recommended) `Qwen3_(14B)-Reasoning-Conversational.ipynb`, 4B GRPO `Qwen3_(4B)-GRPO.ipynb` (detail file), 14B Alpaca for base models. Notebook knobs: `max_seq_length=2048` for testing (model supports 40960), `load_in_4bit=True`, `full_finetuning=True` / `load_in_8bit=True` for those modes. MoE fine-tuning covers 30B-A3B (17.5GB VRAM in this guide) and 235B-A22B; the router layer is not fine-tuned (disabled by default), and the full 16-bit model must download and convert to 4-bit on the fly because 4-bit BnB MoE imports are broken, so RAM/disk matter. Use `FastModel`, not `FastLanguageModel`:

```python
from unsloth import FastModel
model, tokenizer = FastModel.from_pretrained(
    model_name="unsloth/Qwen3-30B-A3B", max_seq_length=2048,
    load_in_4bit=True, load_in_8bit=False, full_finetuning=False)
```

## Qwen3-2507

July 2025 update: separate Instruct (non-thinking, no `<think>` blocks, no `thinking=False` needed) and Thinking (thinking-only; template auto-adds `<think>`, so output may show only `</think>`) variants at 4B, 30B-A3B and 235B-A22B, with 256K (262,144) native context. GGUF repos are in the detail file.

Settings: Instruct temperature 0.7, top_p 0.8; Thinking temperature 0.6, top_p 0.95; both top_k 20, min_p 0.00, presence_penalty 0.0–2.0 (try 1.0) against repetition. Output length 32,768 for most queries (16,384 suggested for 235B Instruct). Context can be set to 32,768 to save RAM. For benchmarking Instruct, standardize formats: math with `Please reason step by step, and put your final answer within \boxed{}.`, multiple choice with a JSON `"answer": "C"` field.

```bash
ollama run hf.co/unsloth/Qwen3-30B-A3B-Instruct-2507-GGUF:UD-Q4_K_XL   # or -Thinking-2507
./llama.cpp/llama-cli -hf unsloth/Qwen3-30B-A3B-Instruct-2507-GGUF:Q4_K_XL \
    --jinja -ngl 99 --threads -1 --ctx-size 32684 \
    --temp 0.7 --min-p 0.0 --top-p 0.80 --top-k 20 --presence-penalty 1.0
./llama.cpp/llama-cli -hf unsloth/Qwen3-235B-A22B-Thinking-2507-GGUF:Q2_K_XL \
    --threads -1 --ctx-size 16384 --n-gpu-layers 99 -ot ".ffn_.*_exps.=CPU" \
    --temp 0.6 --min-p 0.0 --top-p 0.95 --top-k 20 --presence-penalty 1.0
```

(`--ctx-size 32684` and a `--ctx-size 262114` elsewhere are as written in the snapshot, presumably 32768/262144. 235B local files are split, e.g. `UD-Q2_K_XL/Qwen3-235B-A22B-Thinking-2507-UD-Q2_K_XL-00001-of-00002.gguf`; full precision via Q8_K_XL/Q8_0/BF16. Swap temperature/top_p per variant.)

Fine-tuning and RL are supported (snapshot claims 2x faster, 70% less VRAM, 8x context). 30B-A3B fits 30GB VRAM (vs 17.5GB for Qwen3-30B-A3B above), 235B MoE is supported, and 4B notebooks exist (`Qwen3_(4B)-Thinking.ipynb`, `Qwen3_(4B)-Instruct.ipynb`); no reasoning mix is needed for the Instruct variant, and the Qwen3 14B conversational notebook can be reused with a swapped dataset. Earlier text on the same page said 2507 came only as 30B and needed a ~40GB A100 for QLoRA with no free-Colab fit — the 4B notebooks and 30GB figure supersede that. Same MoE rules as Qwen3: router frozen, 16-bit download converted on the fly, `FastModel` with e.g. `model_name="unsloth/Qwen3-30B-A3B-Instruct-2507"`.

## DeepSeek-R1-0528

671B reasoning model; full model 715GB disk (one section says 720GB), Dynamic 1.66-bit TQ1_0 quant 162GB. The Qwen3-8B distill (`unsloth/DeepSeek-R1-0528-Qwen3-8B-GGUF`) is claimed to approach Qwen3-235B performance. Quant table (162–481GB), ARM/Apple quants and snapshot inconsistencies are in the detail file. Snapshot notes tool-calling and chat-template fixes.

Settings: temperature 0.6, top_p 0.95; average multiple tests for evaluation. Template: `<｜begin▁of▁sentence｜><｜User｜>What is 1+1?<｜Assistant｜>It's 2.<｜end▁of▁sentence｜><｜User｜>Explain more!<｜Assistant｜>` — BOS is forcibly added and EOS separates turns, so encode with `add_special_tokens=False` and skip BOS in llama.cpp/GGUF (`<｜User｜>...<｜Assistant｜>`); `<think>`/`</think>` are designated tokens, forcing `<think>` is optional.

Sizing: the 8B distill fits under 20GB RAM with no prep. Full model: 1.78-bit IQ1_S fits a 24GB GPU with all layers offloaded at ~5 tok/s given 128GB RAM; at least 64GB RAM without a GPU (~1 tok/s); 180GB unified or RAM+VRAM for 5+ tok/s. Recommended balance: 2.7-bit Q2_K_XL or 2.4-bit IQ2_XXS.

```bash
ollama run hf.co/unsloth/DeepSeek-R1-0528-Qwen3-8B-GGUF:Q4_K_XL
OLLAMA_MODELS=unsloth_downloaded_models ollama serve &
ollama run hf.co/unsloth/DeepSeek-R1-0528-GGUF:TQ1_0   # full model, 162GB, suits 192GB RAM incl. Mac
./llama.cpp/llama-cli -hf unsloth/DeepSeek-R1-0528-Qwen3-8B-GGUF:Q4_K_XL --jinja
./llama.cpp/llama-cli -hf unsloth/DeepSeek-R1-0528-GGUF:IQ1_S \
    --cache-type-k q4_0 --threads -1 --n-gpu-layers 99 --prio 3 \
    --temp 0.6 --top-p 0.95 --min-p 0.01 --ctx-size 16384 --seed 3407 \
    -ot ".ffn_.*_exps.=CPU"
```

Quants larger than TQ1_0 in Ollama must first merge their GGUF splits into one file (`./llama.cpp/llama-gguf-split --merge <first-split>.gguf merged_file.gguf`) and run locally; Open WebUI walkthrough: https://docs.openwebui.com/tutorials/integrations/deepseekr1-dynamic/ (swap R1 for the 0528 quant). Fine-tuning: GRPO notebook for the 8B distill, `DeepSeek_R1_0528_Qwen3_(8B)_GRPO.ipynb`, with a customizable reward that raised desired-language (Indonesian example) response rate by over 40% with no language dataset, countering mixed-language reasoning traces.

## Magistral

Mistral reasoning model; Magistral-Small-2509 (September 2025, vision support added) fine-tuned from Mistral-Small-3.2, 128k context but performance may degrade past 40k — cap at 40k if so. Runs on a single RTX 4090 or a Mac with 16–24GB RAM. Uploads (2506/2507/2509 GGUF and 4-bit, 2509 FP8), both recommended system prompts, language list and vibe-check prompts are in the Magistral detail file. Use Mistral's official or Unsloth uploads for the correct system prompt/chat template, pass `--jinja` in llama.cpp to enable the system prompt, and do not add `<bos>` (auto-added).

Settings: temperature 0.7, top_p 0.95, min_p 0.01; llama.cpp commands use `--top-k -1 --repeat-penalty 1.0`.

```bash
export OLLAMA_KV_CACHE_TYPE="f16"          # guide text suggests q8_0 (50% saving) or q4_0; command as written
OLLAMA_CONTEXT_LENGTH=8192 ollama serve &  # Ollama default ctx is 4096; 40960 is most tested
ollama run hf.co/unsloth/Magistral-Small-2509-GGUF:UD-Q4_K_XL
./llama.cpp/llama-cli -hf unsloth/Magistral-Small-2509-GGUF:UD-Q4_K_XL \
    --jinja --temp 0.7 --top-k -1 --top-p 0.95 -ngl 99
./llama.cpp/llama-mtmd-cli \
    --model unsloth/Magistral-Small-2509-GGUF/Magistral-Small-2509-Q4_K_XL.gguf \
    --mmproj unsloth/Magistral-Small-2509-GGUF/mmproj-BF16.gguf \
    --threads -1 --ctx-size 40960 --cache-type-k f16 --n-gpu-layers 99 \
    --seed 3407 --prio 2 --temp 0.7 --repeat-penalty 1.0 --min-p 0.01 --top-k -1 --top-p 0.95 --jinja
```

Pre-September-2025 versions could graft Mistral 3.1 Instruct's vision encoder (shown for Devstral by ngxson) using Unsloth's mmproj files, as in the vision command above. Fine-tuning works like Mistral Small 3.1 (snapshot claims 2x faster, 70% less VRAM, 8x context); it fits a 24GB L4 but slightly exceeds 16GB, so free Colab does not work — use Kaggle dual T4s free or Colab L4 notebooks (`Magistral_(24B)-Reasoning-Conversational.ipynb`):

```python
!pip install --upgrade unsloth
from unsloth import FastLanguageModel
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/Magistral-Small-2509-unsloth-bnb-4bit",
    max_seq_length=2048, load_in_4bit=True, load_in_8bit=False,
    full_finetuning=False, device_map="balanced")  # 2x Tesla T4s
```

## Detail Files

- `~/workspace/custom-skills/fine-tuning-unsloth/references/models-b-gemma-detail.md` — Gemma 3/3n upload inventories, float16-overflow analysis and Unsloth's fix, Gemma 3n GGUF/Ollama fixes, Conv2D infinities, gradient-checkpointing and large-loss notes, MatFormer architecture. Open with `muse.read` when choosing a Gemma repo or debugging float16/GGUF behaviour.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/models-b-qwen-deepseek-detail.md` — Qwen3 and Qwen3-2507 upload inventories, Qwen3 GRPO notebook contents, DeepSeek-R1-0528 quant table and snapshot inconsistencies, compressed model-tutorials index. Open with `muse.read` when choosing a Qwen/DeepSeek quant or repo, or locating another model guide.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/models-b-magistral-detail.md` — Magistral uploads incl. FP8, verbatim 2509/2507 and 2506 system prompts, supported languages, Mistral vibe-check prompts and sample-output results. Open with `muse.read` when setting up Magistral prompting or evaluating it.

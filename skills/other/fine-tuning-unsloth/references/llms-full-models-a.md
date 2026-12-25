# Unsloth models A: Qwen3-VL, gpt-oss, GLM-4.6, Granite 4.0, DeepSeek-V3.1, Qwen3-Coder

Curated from pages 33–40 of the former `llms-full.md` dump (docs.unsloth.ai snapshot). Model, size and benchmark claims are as of that snapshot — verify upstream/Hugging Face before relying on them. Repeated llama.cpp/Ollama/download boilerplate is stated once under Shared patterns; long code, quant tables, benchmarks and chat templates are in the detail files at the end.

## Shared patterns (all models below)

Build llama.cpp (use `-DGGML_CUDA=OFF` for CPU-only; add targets as needed: `llama-cli llama-gguf-split llama-mtmd-cli llama-server llama-quantize`):

```bash
apt-get update
apt-get install pciutils build-essential cmake curl libcurl4-openssl-dev -y
git clone https://github.com/ggml-org/llama.cpp
cmake llama.cpp -B llama.cpp/build -DBUILD_SHARED_LIBS=OFF -DGGML_CUDA=ON -DLLAMA_CURL=ON
cmake --build llama.cpp/build --config Release -j --clean-first
cp llama.cpp/build/bin/llama-* llama.cpp
```

Download a quant (llama.cpp `-hf <repo>:<quant>` also works but can lag on large models; `HF_HUB_ENABLE_HF_TRANSFER=0` if rate-limited):

```python
# pip install huggingface_hub hf_transfer
import os
os.environ["HF_HUB_ENABLE_HF_TRANSFER"] = "1"
from huggingface_hub import snapshot_download
snapshot_download(repo_id="unsloth/<repo>-GGUF", local_dir="unsloth/<repo>-GGUF",
                  allow_patterns=["*UD-Q4_K_XL*"])  # quant glob of choice
```

- Memory rule: for full speed (roughly 5–6+ tok/s in these guides) combined VRAM+RAM should meet or exceed the quant size; less still runs, slower, via SSD offload. `--n-gpu-layers 99` offloads all layers; lower it on OOM, drop it for CPU-only.
- MoE CPU offload: `-ot ".ffn_.*_exps.=CPU"` puts all MoE experts on CPU so non-MoE layers fit one GPU. With more VRAM, offload less: `-ot ".ffn_(up|down)_exps.=CPU"`, then `-ot ".ffn_(up)_exps.=CPU"`. Layer-range example, gate/up/down from layer 6 on: `-ot "\.(6|7|8|9|[0-9][0-9]|[0-9][0-9][0-9])\.ffn_(gate|up|down)_exps.=CPU"`.
- Long context / speed: quantize KV cache, `--cache-type-k`/`--cache-type-v` in `f32 f16 bf16 q8_0 q4_0 q4_1 iq4_nl q5_0 q5_1` (default f16; `_1` variants slightly slower, more accurate). V-cache quantization needs llama.cpp built with `-DGGML_CUDA_FA_ALL_QUANTS=ON` and `--flash-attn`. `llama-parallel` is the high-throughput mode.
- `export LLAMA_CACHE="folder"` forces llama.cpp's `-hf` downloads to a chosen folder.
- Ollama: install with `curl -fsSL https://ollama.com/install.sh | sh`, then `OLLAMA_MODELS=unsloth ollama serve &` and `OLLAMA_MODELS=unsloth ollama run hf.co/unsloth/<repo>-GGUF:<quant>`. Split GGUFs must first be merged: `./llama.cpp/llama-gguf-split --merge <first-split>.gguf merged_file.gguf`, then `ollama run merged_file.gguf`. Unsloth HF uploads carry fixes and suggested parameters in `params`.
- Docker: `docker model pull hf.co/unsloth/<repo>-GGUF:<quant>`.
- Unsloth Dynamic 2.0 GGUFs use a calibration dataset tuned for conversational, coding and language tasks. Always pass `--jinja` in llama.cpp for these models — several fixes below only apply through the shipped chat template.
- Update Unsloth before fine-tuning a new model: `pip install --upgrade --force-reinstall --no-cache-dir unsloth unsloth_zoo`.

## Qwen3-VL

Vision/video/OCR models, Instruct and Thinking variants; dense 2B/4B/8B/32B, MoE 30B-A3B and 235B-A22B; 256K context, extendable to 1M. GGUF support in llama.cpp landed 30 Oct 2025. Repos follow `unsloth/Qwen3-VL-<size>-<Instruct|Thinking>` with `-GGUF`, `-unsloth-bnb-4bit` (only up to 32B) or no suffix (16-bit); full inventory in the quant-tables detail file.

Recommended settings (both top_k 20, repetition_penalty 1.0): Instruct temperature 0.7, top_p 0.8, presence_penalty 1.5, output 32768 (seed 3407); Thinking temperature 1.0, top_p 0.95, presence_penalty 0.0, output 40960 (seed 1234).

Chat-template bug: Thinking models crashed llama.cpp on the second turn (`Value is not callable: null` in the `</think>` split). Unsloth re-uploaded all Thinking quants with a fixed template; non-Unsloth quants still fail after the second conversation.

Run 8B Instruct (swap settings above for Thinking; Thinking repo/file names likewise):

```bash
./llama.cpp/llama-mtmd-cli \
    -hf unsloth/Qwen3-VL-8B-Instruct-GGUF:UD-Q4_K_XL \
    --n-gpu-layers 99 --jinja --flash-attn on --ctx-size 8192 \
    --temp 0.7 --top-p 0.8 --top-k 20 --min-p 0.0 --presence-penalty 1.5
```

In-session, load images with `/image PATH`. From a local download, pass `--model .../Qwen3-VL-8B-Instruct-UD-Q4_K_XL.gguf --mmproj .../mmproj-F16.gguf` instead of `-hf`. For 235B-A22B use UD-Q2_K_XL split files plus `--mmproj mmproj-F16.gguf` and `-ot ".ffn_.*_exps.=CPU"`; adjust `--ctx-size` (e.g. 16384) to memory. Docker: `docker model pull hf.co/unsloth/Qwen3-VL-8B-Instruct-GGUF:UD-Q4_K_XL` or `docker model run ai/qwen3-vl`.

Fine-tuning: Unsloth supports SFT and RL (GRPO/GSPO) including 32B/235B, video and object detection; snapshot claims 1.7× faster, 60% less VRAM, 8× longer context. Saving to GGUF works. Free 8B notebooks: SFT https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Qwen3_VL_(8B)-Vision.ipynb and GRPO https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Qwen3_VL_(8B)-Vision-GRPO.ipynb (swap 8B for another size). RL uses Unsloth Standby for memory-efficient training; VLM GRPO guide: https://docs.unsloth.ai/new/vision-reinforcement-learning-vlm-rl. Multi-image training: build the converted dataset with a list comprehension, `[convert_to_conversation(sample) for sample in dataset]`, instead of `ds.map(...)`, whose arrow standardization is strict.

## gpt-oss (20b / 120b)

OpenAI open models, Apache 2.0, 131072 context, reasoning effort low/medium/high, strong tool use. GGUFs: `unsloth/gpt-oss-20b-GGUF`, `unsloth/gpt-oss-120b-GGUF`, with chat-template fixes (jinja templates elsewhere mangle tool calls, add newlines, and misuse the `final` channel; Harmony details and `encode_conversations_with_harmony` are in the gpt-oss detail file).

Settings: temperature 1.0, top_p 1.0, top_k 0 (100 worth trying), minimum context 16384. Quants below F16 lose little accuracy because only some parts are low-bit (20B 2-bit 11.5 GB vs F16 14 GB in snapshot). Memory for 6+ tok/s: 20B needs 14 GB unified/RAM, 120B (1-bit) 66 GB.

```bash
./llama.cpp/llama-cli -hf unsloth/gpt-oss-20b-GGUF:F16 \
    --jinja -ngl 99 --threads -1 --ctx-size 16384 --temp 1.0 --top-p 1.0 --top-k 0
./llama.cpp/llama-cli -hf unsloth/gpt-oss-120b-GGUF:F16 \
    --jinja --threads -1 --ctx-size 16384 --n-gpu-layers 99 \
    -ot ".ffn_.*_exps.=CPU" --temp 1.0 --min-p 0.0 --top-p 1.0 --top-k 0
docker model pull hf.co/unsloth/gpt-oss-20b-GGUF:F16
```

Fine-tuning (snapshot claims 1.5× faster, 70% less VRAM, 10× context): QLoRA needs 14 GB VRAM (20b) / 65 GB (120b); BF16 LoRA 44 GB / 210 GB (tutorial text also says at least 43 GB, and 45–60 GB, for 20b BF16 — budget the high end; 16 GB recommended for stable 20b QLoRA). Load the linearized `unsloth/gpt-oss-20b` (or `-120b`, or `-unsloth-bnb-4bit` variants) with `load_in_4bit=True`; for BF16 LoRA use `unsloth/gpt-oss-20b-BF16` with `load_in_4bit=False`. Keep at least 75% reasoning data (≤25% non-reasoning) or reasoning ability degrades. Notebook: https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/gpt-oss-(20B)-Fine-tuning.ipynb — full tutorial code (install, LoRA r=8/alpha=16, Multilingual-Thinking data, SFTConfig, inference, export) is in the gpt-oss detail file.

Export: since the 28 Aug update, QLoRA fine-tunes merge and export to llama.cpp/vLLM/HF — earlier "Unsloth-only" and "no MXFP4 export" statements are superseded. `model.save_pretrained_merged(dir, tokenizer)` (bf16 via on-demand MXFP4 dequantization) or native `save_method="mxfp4"` (benefits in detail file); `push_to_hub_merged` equivalents exist. MXFP4 itself has no training backward pass; Unsloth mimics it with Bitsandbytes NF4 after converting MoE `nn.Parameter` experts to `nn.Linear`. RL/GRPO-GSPO is supported. Float16 GPUs (T4) needed fixes for infinities/diverging loss — use current Unsloth and the updated notebook.

Long context: Unsloth Flex Attention (attention sinks + sliding window 128) claims >8× context, >50% less VRAM, 1.3–2× faster vs other implementations; on an 80 GB H100, 81K context QLoRA / 60K BF16 LoRA for both sizes, vs ~9K elsewhere. Do not use Flash Attention 3 for gpt-oss training: no backward support for attention sinks. Derivation, sink code and SGLang recipes are in the gpt-oss detail file.

## GLM-4.6

Z.ai reasoning model, 355B; full model ~400 GB disk, Dynamic UD-Q2_K_XL 135 GB (`unsloth/GLM-4.6-GGUF`). No smaller Air variant existed in the snapshot. Settings: temperature 1.0, top_p 0.95, top_k 40, context up to 200K (one tutorial step says 128K — the official-settings section says 200K). Must use `--jinja`: Unsloth fixed a template bug where the second prompt broke; non-Unsloth GGUFs still break, and some tool-calling issues remained open.

UD-Q2_K_XL runs on a 24 GB GPU + 128 GB RAM with MoE offload; TQ1_0 (84 GB) works natively in Ollama (`ollama run hf.co/unsloth/GLM-4.6-GGUF:TQ1_0` with the shared-pattern serve line). 4-bit quants fit a 40 GB GPU with MoE in RAM, ~5 tok/s with 165 GB RAM; 205 GB unified recommended. Quant table (84–252 GB) is in the quant-tables detail file.

```bash
./llama.cpp/llama-cli \
    --model unsloth/GLM-4.6-GGUF/UD-Q2_K_XL/GLM-4.6-UD-Q2_K_XL-00001-of-00003.gguf \
    --jinja --threads -1 --n-gpu-layers 99 --flash-attn on \
    --temp 1.0 --top-p 0.95 --top-k 40 --ctx-size 16384 --seed 3407 \
    -ot ".ffn_.*_exps.=CPU"
```

`llama-server` + OpenAI-client serving example is in the chat-templates detail file. KV-cache quantization (shared patterns) is the route to full 200K context.

## IBM Granite 4.0

Sizes: Nano 350M/1B, Micro 3B dense, H-Tiny 7B/1B active MoE, H-Small 32B/9B active MoE; "H" is the hybrid Mamba architecture; trained on 15T tokens. Uploads (GGUF, BnB-4bit for micro variants, FP8 for h-small/h-tiny, 16-bit) are inventoried in the quant-tables detail file; collection https://huggingface.co/collections/unsloth/granite-40-68ddf64b4a8717dc22a9322d

Settings: temperature 0.0, top_p 1.0, top_k 0, context 16384 minimum, 131072 maximum. Chat template uses `<|start_of_role|>`/`<|end_of_role|>`/`<|end_of_text|>` (full example in chat-templates detail).

```bash
ollama run hf.co/unsloth/granite-4.0-h-small-GGUF:UD-Q4_K_XL
./llama.cpp/llama-cli -hf unsloth/granite-4.0-h-small-GGUF:UD-Q4_K_XL
docker model pull hf.co/unsloth/granite-4.0-h-small-GGUF:UD-Q4_K_XL
```

Fine-tuning: all sizes supported, snapshot claims 2× faster, 50% less VRAM, 6× context; micro/tiny fit a 15 GB T4. Notebooks: https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Granite4.0.ipynb (support-agent example, incl. Google Sheet data) and Granite4.0_350M in the notebooks repo. Config pattern:

```python
from unsloth import FastLanguageModel
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/granite-4.0-h-micro", max_seq_length=2048,
    load_in_4bit=True, load_in_8bit=False, full_finetuning=False)
```

## DeepSeek-V3.1 (and Terminus)

Hybrid think/non-think model, 671B; full ~715 GB, UD-Q2_K_XL 251 GB per table (intro says 245 GB), TQ1_0 170 GB. Repos `unsloth/DeepSeek-V3.1-GGUF` and `unsloth/DeepSeek-V3.1-Terminus-GGUF`; also BF16 and FP8 uploads. Dynamic 3-bit scored 75.6% on Aider Polyglot (10 Sep 2025). Quant table (170–481 GB) is in the quant-tables detail file.

Settings: temperature 0.6, top_p 0.95, context up to 128K, `--jinja` required. Reasoning via `enable_thinking=True` (Unsloth templates also accept the original `thinking=`; they fix a minja `.split()` crash in other quants). Default mode is stated as non-thinking in the settings section and contradicted by a later heading — check the shipped template. Prompt formats, BOS handling (encode with `add_special_tokens=False`; skip BOS in GGUF) and non-thinking-only tool calling are in the chat-templates detail file.

TQ1_0 runs on a 24 GB GPU + 128 GB RAM with MoE offload and natively in Ollama (Open WebUI walkthrough: https://docs.openwebui.com/tutorials/integrations/deepseekr1-dynamic/, swapping R1 for the V3.1 quant): `ollama run hf.co/unsloth/DeepSeek-V3.1-Terminus-GGUF:TQ1_0`. 2-bit also fits 24 GB GPU + RAM offload, ~5 tok/s with 128 GB extra RAM; 226 GB unified recommended.

```bash
./llama.cpp/llama-cli -hf unsloth/DeepSeek-V3.1-Terminus-GGUF:UD-Q2_K_XL \
    --cache-type-k q4_0 --jinja --n-gpu-layers 99 --threads -1 \
    --temp 0.6 --top-p 0.95 --min-p 0.01 --ctx-size 16384 --seed 3407 \
    -ot ".ffn_.*_exps.=CPU"
```

## Qwen3-Coder

Coding-agent models 30B-A3B-Instruct ("Flash") and 480B-A35B-Instruct; 256K context, with separate YaRN 1M-context GGUF uploads (`-1M-GGUF` repos) plus 8/16-bit versions; Unsloth fine-tuning and RL supported. Non-thinking only, no `<think>` blocks, `enable_thinking=False` not required. Settings: temperature 0.7, top_p 0.8, top_k 20, repetition_penalty 1.05, min_p 0.0 (0.01 also works; llama.cpp default 0.1), recommended output 65536. Chat/tool-call format is in the chat-templates detail file.

30B: Dynamic 4-bit needs 18 GB unified for 6+ tok/s (Q8_K_XL is 32.5 GB, needs 33 GB).

Ollama only runs models up to 32B here, so the 480B is llama.cpp-only in practice.

```bash
ollama run hf.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF:UD-Q4_K_XL
./llama.cpp/llama-cli -hf unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF:Q4_K_XL \
    --jinja -ngl 99 --threads -1 --ctx-size 32684 \
    --temp 0.7 --min-p 0.0 --top-p 0.80 --top-k 20 --repeat-penalty 1.05
```

(`--ctx-size 32684` is as written in the snapshot.) 480B: 1-bit needs 150 GB unified for 6+ tok/s; UD-Q2_K_XL is 180 GB and needs 180 GB; full precision via Q8_K_XL/Q8_0/BF16.

```bash
./llama.cpp/llama-cli -hf unsloth/Qwen3-Coder-480B-A35B-Instruct-GGUF:Q2_K_XL \
    --threads -1 --ctx-size 16384 --n-gpu-layers 99 \
    -ot ".ffn_.*_exps.=CPU" \
    --temp 0.7 --min-p 0.0 --top-p 0.8 --top-k 20 --repeat-penalty 1.05
```

Tool calling: Unsloth fixed it for `llama.cpp --jinja`/`llama-server` (also Ollama, LM Studio, Open WebUI, Jan); 30B quants include the fix. For 480B, replace the first UD-Q2_K_XL file from the repo (or re-run snapshot_download to override), or pass `--chat-template-file`; a single-file 150 GB UD-IQ1_M GGUF exists for Ollama. Benchmarks (480B BF16: Aider-Polyglot 61.8, SWE-bench Verified 69.6 at 500 turns; UD-Q4_K_XL 276 GB scored 60.9 Aider vs 61.8 bf16) are tabulated in the quant-tables detail file. KV-cache quantization (shared patterns) fits 256K–1M context.

## Detail Files

- `~/workspace/custom-skills/fine-tuning-unsloth/references/models-a-gpt-oss-detail.md` — gpt-oss Harmony/jinja issues, full tutorial code (install, LoRA, data, trainer, export), MXFP4 mechanics, Flex Attention/attention-sink derivation and code, SGLang recipes. Open with `muse.read` when fine-tuning or serving gpt-oss beyond the commands above, or debugging its template/precision.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/models-a-quant-tables-benchmarks.md` — Qwen3-VL and Granite 4.0 upload inventories, GLM-4.6 and DeepSeek-V3.1 quant size tables, Qwen3-Coder-480B benchmark tables. Open with `muse.read` when choosing a quant/repo or quoting scores.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/models-a-chat-templates.md` — gpt-oss, Granite, DeepSeek-V3.1 think/non-think and Qwen3-Coder tool-call templates, tokenizer prompt-building code, llama-server + OpenAI client examples. Open with `muse.read` when hand-building prompts or serving via llama-server.

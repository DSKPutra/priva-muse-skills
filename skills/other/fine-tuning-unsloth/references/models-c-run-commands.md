# Models C detail: llama.cpp / Ollama run commands

Detail for `llms-full-models-c.md`, from the docs.unsloth.ai snapshot (pages 48–55). Commands are as printed in the snapshot; flags and repo names date quickly, and snapshot inconsistencies are flagged. Sampling settings and templates are in the main file; quant sizes in `models-c-quant-tables.md`.

## Shared llama.cpp build (repeated on every page)

```bash
apt-get update
apt-get install pciutils build-essential cmake curl libcurl4-openssl-dev -y
git clone https://github.com/ggml-org/llama.cpp   # older pages: ggerganov/llama.cpp
cmake llama.cpp -B llama.cpp/build \
    -DBUILD_SHARED_LIBS=OFF -DGGML_CUDA=ON -DLLAMA_CURL=ON
cmake --build llama.cpp/build --config Release -j --clean-first \
    --target llama-quantize llama-cli llama-gguf-split llama-mtmd-cli
cp llama.cpp/build/bin/llama-* llama.cpp
```

- `-DGGML_CUDA=OFF` for CPU-only. CUDA builds take ~5 min vs ~1 min CPU; precompiled binaries exist. Some pages use `-DBUILD_SHARED_LIBS=ON` (DeepSeek-R1, QwQ-32B) and add `llama-server` (Grok 2).
- Flash Attention (faster decoding; required for V-cache quantization): compile with `-DGGML_CUDA_FA_ALL_QUANTS=ON`, run with `--flash-attn`. Setting `-DCMAKE_CUDA_ARCHITECTURES="80"` (your GPU's arch) cuts compile time.
- Grok 2 snapshot only: build from PR 15539 (`git fetch origin pull/15539/head:MASTER && git checkout MASTER`) — check whether it has since merged before doing this.

## Shared download pattern

```python
# pip install huggingface_hub hf_transfer
import os
os.environ["HF_HUB_ENABLE_HF_TRANSFER"] = "1"  # Kimi K2/Grok pages set "0": can rate-limit
from huggingface_hub import snapshot_download
snapshot_download(repo_id="unsloth/<repo>", local_dir="unsloth/<repo>",
                  allow_patterns=["*<QUANT>*"])
```

Per model: Scout `Llama-4-Scout-17B-16E-Instruct-GGUF` `*IQ2_XXS*`; Maverick `Llama-4-Maverick-17B-128E-Instruct-GGUF` `*IQ1_S*`; Kimi `Kimi-K2-Instruct-GGUF` (or `-0905-`) `*UD-TQ1_0*` / `*UD-Q2_K_XL*`; Grok `grok-2-GGUF` `*UD-Q3_K_XL*`; Devstral `Devstral-Small-2507-GGUF` `*Q4_K_XL*` + `*mmproj-F16*`; V3-0324 `*UD-Q2_K_XL*` (repo name disputed, see quant tables); R1 `DeepSeek-R1-GGUF` `*UD-IQ1_S*`; QwQ `QwQ-32B-GGUF` `*Q4_K_M*`. Downloads stuck at 90–95%: see docs.unsloth.ai troubleshooting page.

Direct `-hf` loading (llama.cpp downloads, like `ollama run`): `./llama.cpp/llama-cli -hf unsloth/<repo>:<QUANT> ...`; `export LLAMA_CACHE="folder"` forces the save location. Ollama install: `apt-get install pciutils -y && curl -fsSL https://ollama.com/install.sh | sh` (run `ollama serve` in another terminal if `ollama run` fails); the Devstral and QwQ Hugging Face uploads embed suggested parameters (temperature, min_p, etc.) for Ollama.

## MoE CPU offload (Llama 4, Kimi K2, Grok 2)

`-ot ".ffn_.*_exps.=CPU"` offloads all MoE expert layers to CPU/RAM so non-MoE layers fit one GPU. With more VRAM, offload less: `-ot ".ffn_(up|down)_exps.=CPU"`, then `-ot ".ffn_(up)_exps.=CPU"`. Custom regex example, gate/up/down from layer 6 on: `-ot "\.(6|7|8|9|[0-9][0-9]|[0-9][0-9][0-9])\.ffn_(gate|up|down)_exps.=CPU"`. Combine with `--n-gpu-layers 99`; drop that flag for CPU-only. Best performance when RAM+VRAM ≥ quant size; otherwise llama.cpp mmaps from disk, much slower.

## KV cache quantization

`--cache-type-k` / `--cache-type-v` options: `f32, f16, bf16, q8_0, q4_0, q4_1, iq4_nl, q5_0, q5_1` (default f16). `_1` variants: slightly more accurate, slightly slower. V-cache quantization needs the Flash Attention build above. Model-specific guidance differs: DeepSeek-V3-0324 use q8_0, **not** q4_0 (noticeably worse); Devstral q8_0; Kimi K2 and DeepSeek-R1 examples use q4_0. Ollama: `export OLLAMA_KV_CACHE_TYPE="q8_0"` (or `q4_0`).

## Per-model run commands (snapshot examples)

Common flags: `--threads` (CPU threads; `-1` = max), `--ctx-size`, `--seed 3407`, `--prio 2|3`, `-no-cnv` disables auto conversation mode (raw prompt with template tokens).

Llama 4 Scout (ctx example 16384; model supports 10M):

```bash
./llama.cpp/llama-cli \
    --model unsloth/Llama-4-Scout-17B-16E-Instruct-GGUF/Llama-4-Scout-17B-16E-Instruct-UD-IQ2_XXS.gguf \
    --threads 32 --ctx-size 16384 --n-gpu-layers 99 \
    -ot ".ffn_.*_exps.=CPU" --seed 3407 --prio 3 \
    --temp 0.6 --min-p 0.01 --top-p 0.9 -no-cnv \
    --prompt "<|header_start|>user<|header_end|>\n\n<prompt><|eot|><|header_start|>assistant<|header_end|>\n\n"
```

Llama 4 Maverick: same flags; model `.../UD-IQ1_S/Llama-4-Maverick-17B-128E-Instruct-UD-IQ1_S-00001-of-00003.gguf` (point at first split).

Kimi K2 (rename to `Kimi-K2-Instruct-0905` for the September 2025 update):

```bash
export LLAMA_CACHE="unsloth/Kimi-K2-Instruct-GGUF"
./llama.cpp/llama-cli -hf unsloth/Kimi-K2-Instruct-GGUF:TQ1_0 \
    --cache-type-k q4_0 --threads -1 --n-gpu-layers 99 \
    --temp 0.6 --min-p 0.01 --ctx-size 16384 --seed 3407 \
    -ot ".ffn_.*_exps.=CPU"
# or local file: --model .../UD-TQ1_0/Kimi-K2-Instruct-UD-TQ1_0-00001-of-00005.gguf
#   plus -no-cnv and the im_system/im_user/im_assistant prompt format
```

Old Kimi checkpoints after the 18 Jul 2025 template fix: redownload the first GGUF split, or `wget https://huggingface.co/unsloth/Kimi-K2-Instruct/raw/main/chat_template.jinja` and add `--chat-template-file /path/to/chat_template.jinja`.

Grok 2 (`--jinja` mandatory; ctx ≤131072):

```bash
./llama.cpp/llama-cli -hf unsloth/grok-2-GGUF:Q3_K_XL \
    --jinja --n-gpu-layers 99 --temp 1.0 --top-p 0.95 --min-p 0.01 \
    --ctx-size 16384 --seed 3407 -ot ".ffn_.*_exps.=CPU"
# local: --model unsloth/grok-2-GGUF/UD-Q3_K_XL/grok-2-UD-Q3_K_XL-00001-of-00003.gguf --threads -1 ...
```

Speed extras: `llama-parallel` high-throughput mode (llama.cpp PR 14363, examples/parallel); 4-bit KV cache to cut memory movement.

Devstral:

```bash
export OLLAMA_KV_CACHE_TYPE="q8_0"
ollama run hf.co/unsloth/Devstral-Small-2507-GGUF:UD-Q4_K_XL
./llama.cpp/llama-cli -hf unsloth/Devstral-Small-2507-GGUF:UD-Q4_K_XL --jinja
./llama.cpp/llama-cli \
    --model unsloth/Devstral-Small-2507-GGUF/Devstral-Small-2507-UD-Q4_K_XL.gguf \
    --threads -1 --ctx-size 131072 --cache-type-k q8_0 --n-gpu-layers 99 \
    --seed 3407 --prio 2 --temp 0.15 --repeat-penalty 1.0 \
    --min-p 0.01 --top-k 64 --top-p 0.95 --jinja
```

Experimental Devstral vision (Mistral 3.1 encoder grafted onto Devstral, as shown by ngxson/Devstral-Small-Vision-2505-GGUF): `llama-mtmd-cli` with the same model plus `--mmproj unsloth/Devstral-Small-2507-GGUF/mmproj-F16.gguf`, ctx 131072, `--cache-type-k q8_0`, temp 0.15.

DeepSeek-V3-0324 (snapshot model path contains `/blob/main/`, likely not a real local path — use the downloaded split file):

```bash
./llama.cpp/llama-cli \
    --model <...>/UD-Q2_K_XL/DeepSeek-V3-0324-UD-Q2_K_XL-00001-of-00006.gguf \
    --cache-type-k q8_0 --threads 20 --n-gpu-layers 2 -no-cnv --prio 3 \
    --temp 0.3 --min-p 0.01 --ctx-size 4096 --seed 3407 \
    --prompt "<｜User｜><prompt><｜Assistant｜>"
```

Its Mac example contradicts its own advice (`--cache-type-k q4_0 --temp 0.6`, path under `DeepSeek-R1-GGUF/`) — follow the q8_0/temp 0.3 guidance, not that example. `--n-gpu-layers` ~2 on 24 GB, ~18–19 on 80 GB (see quant tables).

DeepSeek-R1:

```bash
./llama.cpp/llama-cli \
    --model DeepSeek-R1-GGUF/DeepSeek-R1-UD-IQ1_S/DeepSeek-R1-UD-IQ1_S-00001-of-00003.gguf \
    --cache-type-k q4_0 --threads 12 -no-cnv --prio 2 \
    --n-gpu-layers 7 --temp 0.6 --ctx-size 8192 --seed 3407 \
    --prompt "<｜User｜><prompt><｜Assistant｜>"
```

Merge splits for Ollama/Open WebUI: `./llama.cpp/llama-gguf-split --merge DeepSeek-R1-GGUF/DeepSeek-R1-UD-IQ1_S/DeepSeek-R1-UD-IQ1_S-00001-of-00003.gguf merged_file.gguf`. Open WebUI tutorial: docs.openwebui.com/tutorials/integrations/deepseekr1-dynamic/.

QwQ-32B:

```bash
ollama run hf.co/unsloth/QwQ-32B-GGUF:Q4_K_M
./llama.cpp/llama-cli \
    --model unsloth-QwQ-32B-GGUF/QwQ-32B-Q4_K_M.gguf \
    --threads 32 --ctx-size 16384 --n-gpu-layers 99 --seed 3407 --prio 2 \
    --temp 0.6 --repeat-penalty 1.1 --dry-multiplier 0.5 \
    --min-p 0.01 --top-k 40 --top-p 0.95 -no-cnv \
    --samplers "top_k;top_p;min_p;temperature;dry;typ_p;xtc" \
    --prompt "<|im_start|>user\n<prompt><|im_end|>\n<|im_start|>assistant\n<think>\n"
```

The `--samplers` reorder is the endless-generation fix (see main file; llama.cpp default order is `"dry;top_k;typ_p;top_p;min_p;xtc;temperature"`). Fallbacks if still looping: `--temp 1.5 --min-p 0.1 --top-k 0 --top-p 1.0`, or standard settings with `--min-p 0.0` (llama.cpp defaults min_p to 0.1). Ruled-out overrides that changed nothing: YaRN `--override-kv qwen2.context_length=int:131072`, `qwen2.rope.scaling.type=str:yarn`, `.factor=float:4`, `.original_context_length=int:32768`, `.attn_factor=float:1.13862943649292`; RMS eps `--override-kv qwen2.attention.layer_norm_rms_epsilon=float:0.000001`.

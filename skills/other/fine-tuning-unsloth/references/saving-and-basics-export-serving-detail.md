# Saving/export/serving detail: Phi-4 Reasoning, GGUF, Ollama, vLLM, SGLang, LoRA hot-swapping

Detail for `llms-full-saving-and-basics.md`, from an upstream docs.unsloth.ai snapshot (former `llms-full.md` pages 56–78). Model/version claims are as of that snapshot — verify upstream before relying on them.

## Phi-4 Reasoning

Microsoft Phi-4 reasoning: `plus` and standard are 14B, `mini` is 4B; snapshot claims plus is on par with o1-mini/o3-mini/Sonnet 3.7. All Unsloth uploads use Dynamic 2.0.

| Variant | GGUF (run) | Dynamic 4-bit safetensor (finetune/deploy) |
|---|---|---|
| Reasoning-plus 14B | `unsloth/Phi-4-reasoning-plus-GGUF` | `unsloth/Phi-4-reasoning-plus-unsloth-bnb-4bit` |
| Reasoning 14B | `unsloth/Phi-4-reasoning-GGUF` | `unsloth/phi-4-reasoning-unsloth-bnb-4bit` |
| Mini-reasoning 4B | `unsloth/Phi-4-mini-reasoning-GGUF` | `unsloth/Phi-4-mini-reasoning-unsloth-bnb-4bit` |

Recommended inference: temperature 0.8, top_p 0.95.

Chat templates differ — mini:

```
<|system|>Your name is Phi, an AI math expert developed by Microsoft.<|end|><|user|>How to solve 3*x^2+4*x+5=1?<|end|><|assistant|>
```

14B reasoning/plus uses this long system prompt verbatim (yes, it really is that long):

```
<|im_start|>system<|im_sep|>You are Phi, a language model trained by Microsoft to help users. Your role as an assistant involves thoroughly exploring questions through a systematic thinking process before providing the final precise and accurate solutions. This requires engaging in a comprehensive cycle of analysis, summarizing, exploration, reassessment, reflection, backtracing, and iteration to develop well-considered thinking process. Please structure your response into two main sections: Thought and Solution using the specified format: <think> {Thought section} </think> {Solution section}. In the Thought section, detail your reasoning process in steps. Each step should include detailed considerations such as analysing questions, summarizing relevant findings, brainstorming new ideas, verifying the accuracy of the current steps, refining any errors, and revisiting previous steps. In the Solution section, based on various attempts, explorations, and reflections from the Thought section, systematically present the final solution that you deem correct. The Solution section should be logical, accurate, and concise and detail necessary steps needed to reach the conclusion. Now, try to solve the following question through the above guidelines:<|im_end|><|im_start|>user<|im_sep|>What is 1+1?<|im_end|><|im_start|>assistant<|im_sep|>
```

Ollama (fixes/params are baked into the HF upload's `params`; run `ollama serve` in another terminal if it fails):

```bash
apt-get update && apt-get install pciutils -y
curl -fsSL https://ollama.com/install.sh | sh
ollama run hf.co/unsloth/Phi-4-mini-reasoning-GGUF:Q4_K_XL
```

llama.cpp: `--jinja` is required to enable reasoning except for mini, otherwise no token is produced. Build (use `-DGGML_CUDA=OFF` for CPU), download, run:

```bash
apt-get update
apt-get install pciutils build-essential cmake curl libcurl4-openssl-dev -y
git clone https://github.com/ggml-org/llama.cpp
cmake llama.cpp -B llama.cpp/build -DBUILD_SHARED_LIBS=OFF -DGGML_CUDA=ON -DLLAMA_CURL=ON
cmake --build llama.cpp/build --config Release -j --clean-first --target llama-cli llama-gguf-split
cp llama.cpp/build/bin/llama-* llama.cpp
```

```python
# pip install huggingface_hub hf_transfer
import os
os.environ["HF_HUB_ENABLE_HF_TRANSFER"] = "1"
from huggingface_hub import snapshot_download
snapshot_download(repo_id="unsloth/Phi-4-mini-reasoning-GGUF",
    local_dir="unsloth/Phi-4-mini-reasoning-GGUF", allow_patterns=["*UD-Q4_K_XL*"])
```

```bash
./llama.cpp/llama-cli --model unsloth/Phi-4-mini-reasoning-GGUF/Phi-4-mini-reasoning-UD-Q4_K_XL.gguf \
  --threads -1 --n-gpu-layers 99 --prio 3 --temp 0.8 --top-p 0.95 --jinja \
  --min_p 0.00 --ctx-size 32768 --seed 3407
```

Fine-tune: change `model_name` from `unsloth/Phi-4` to e.g. `unsloth/Phi-4-mini-reasoning` in the Phi-4 (14B) conversational notebook: https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Phi_4-Conversational.ipynb

## Saving to GGUF

```python
model.save_pretrained_gguf("directory", tokenizer, quantization_method="q4_k_m")  # or q8_0, f16
model.push_to_hub_gguf("hf_username/directory", tokenizer, quantization_method="q4_k_m")
```

All `quantization_method` options (`ALLOWED_QUANTS`):

```python
{
 "not_quantized": "Recommended. Fast conversion. Slow inference, big files.",
 "fast_quantized": "Recommended. Fast conversion. OK inference, OK file size.",
 "quantized": "Recommended. Slow conversion. Fast inference, small files.",
 "f32": "Not recommended. Retains 100% accuracy, but super slow and memory hungry.",
 "f16": "Fastest conversion + retains 100% accuracy. Slow and memory hungry.",
 "q8_0": "Fast conversion. High resource use, but generally acceptable.",
 "q4_k_m": "Recommended. Q6_K for half of attention.wv and feed_forward.w2, else Q4_K",
 "q5_k_m": "Recommended. Q6_K for half of attention.wv and feed_forward.w2, else Q5_K",
 "q2_k": "Q4_K for attention.vw and feed_forward.w2, Q2_K for other tensors.",
 "q3_k_l": "Q5_K for attention.wv, attention.wo, feed_forward.w2, else Q3_K",
 "q3_k_m": "Q4_K for attention.wv, attention.wo, feed_forward.w2, else Q3_K",
 "q3_k_s": "Q3_K for all tensors",
 "q4_0": "Original quant method, 4-bit.",
 "q4_1": "Higher accuracy than q4_0, below q5_0; quicker inference than q5.",
 "q4_k_s": "Q4_K for all tensors", "q4_k": "alias for q4_k_m", "q5_k": "alias for q5_k_m",
 "q5_0": "Higher accuracy, higher resource usage, slower inference.",
 "q5_1": "Even higher accuracy, resource usage and slower inference.",
 "q5_k_s": "Q5_K for all tensors", "q6_k": "Uses Q8_K for all tensors",
 "iq2_xxs": "2.06 bpw", "iq2_xs": "2.31 bpw", "iq3_xxs": "3.06 bpw",
 "q3_k_xs": "3-bit extra small",
}
```

Manual GGUF: first `model.save_pretrained_merged("merged_model", tokenizer, save_method="merged_16bit")`, build llama.cpp as above but `-DBUILD_SHARED_LIBS=ON` and targets `llama-quantize llama-cli llama-gguf-split llama-mtmd-cli`, then:

```bash
python llama.cpp/convert_hf_to_gguf.py merged_model --outfile model-F16.gguf --outtype f16 --split-max-size 50G
# --outtype bf16 -> model-BF16.gguf ; --outtype q8_0 -> model-Q8_0.gguf
```

(One snapshot passage spells the script `convert-hf-to-gguf.py`; current llama.cpp uses underscores.) Alternative: https://rentry.org/llama-cpp-conversions#merging-loras-into-a-model with model name `merged_model`.

## Saving to Ollama (Colab flow)

Full tutorial: https://docs.unsloth.ai/get-started/fine-tuning-llms-guide/tutorial-how-to-finetune-llama-3-and-use-in-ollama

1. Save the LoRA adapter (~100 MB) locally or push to HF (token from https://huggingface.co/settings/tokens). Reload with `FastLanguageModel` to run inference in Unsloth.
2. Install Ollama in the notebook, export to GGUF. In the notebook's quant list set only **one** row to `True` (normally the first, `Q8_0`); setting every row means a very long wait. `q4_k_m` is the other popular choice. Export takes 5–10 minutes.
3. Run Ollama in the background via `subprocess` (Colab dislikes async calls; normally just `ollama serve` in a terminal).
4. Unsloth auto-creates the `Modelfile` Ollama requires, including the chat template used in fine-tuning; print it to inspect. Create the Ollama model from the Modelfile, then call the local Ollama server for inference.

## Saving to vLLM / SGLang

Both take a 16-bit merged model (or LoRA-only):

```python
model.save_pretrained_merged("model", tokenizer, save_method="merged_16bit")
model.push_to_hub_merged("hf/model", tokenizer, save_method="merged_16bit", token="")
# LoRA only, either:
model.save_pretrained("model"); tokenizer.save_pretrained("tokenizer")
model.save_pretrained_merged("model", tokenizer, save_method="lora")  # or push_to_hub_merged
```

vLLM only: `merged_4bit` merges to 4-bit for HF loading; `merged_4bit_forced` if certain. Highly discouraged unless you know the use (e.g. DPO training, HF online inference).

Install vLLM (NVIDIA): `pip install --upgrade pip; pip install uv; uv pip install -U vllm --torch-backend=auto`. AMD: nightly Docker `rocm/vllm-dev:nightly`. NVIDIA nightly: add `--extra-index-url https://wheels.vllm.ai/nightly`. Docs: https://docs.vllm.ai/en/stable/getting_started/installation

Deploy: `vllm serve unsloth/gpt-oss-120b`

Install SGLang (NVIDIA): `pip install --upgrade pip; pip install uv; uv pip install "sglang" --prerelease=allow`, or Docker:

```bash
docker run --gpus all --shm-size 32g -p 30000:30000 \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  --env "HF_TOKEN=<secret>" --ipc=host lmsysorg/sglang:latest \
  python3 -m sglang.launch_server --model-path unsloth/Llama-3.1-8B-Instruct --host 0.0.0.0 --port 30000
```

Deploy: `python3 -m sglang.launch_server --model-path unsloth/Llama-3.2-1B-Instruct --host 0.0.0.0`. SGLang server-flag docs were "under construction" in the snapshot; see https://docs.sglang.ai/get_started/install.html

## vLLM engine arguments

| Argument | Use |
|---|---|
| `--gpu-memory-utilization` | Default 0.9 VRAM fraction; reduce on OOM, or try 0.95/0.97 |
| `--max-model-len` | Max sequence length; reduce on OOM, e.g. `32768` |
| `--quantization` | `fp8` for dynamic float8; pair with `--kv-cache-dtype fp8` |
| `--kv-cache-dtype` | `fp8` halves KV-cache memory |
| `--port` | Default 8000 (`http://localhost:8000`) |
| `--api-key` | Optional access password |
| `--tensor-parallel-size` | Default 1; set to GPU count (needs NCCL or slow) |
| `--pipeline-parallel-size` | Default 1; splits across layers/nodes (TP within node, PP across nodes) |
| `--enable-lora` | Serve Unsloth LoRAs |
| `--max-loras` | LoRAs served at once; queue, hot-swappable |
| `--max-lora-rank` | One of 8, 16, 32, 64, 128, 256, 320, 512 |
| `--dtype` | `auto`, `bfloat16`, `float16` (float8 uses `--quantization`) |
| `--tokenizer` | Tokenizer path if different from served model |
| `--hf-token` | For gated models |
| `--swap-space` | Default 4 GB CPU offload; reduce with ample VRAM, increase if low |
| `--seed` | Default 0 |
| `--disable-log-stats` | No throughput/request logging |
| `--enforce-eager` | No compilation: faster load, slower inference |
| `--disable-cascade-attn` | For RL on vLLM < 0.11.0; cascade attention buggy on A100 (Unsloth fixes) |

Float8 example (Llama 3.3 70B, 128K context):

```bash
vllm serve unsloth/Llama-3.3-70B-Instruct \
  --quantization fp8 --kv-cache-dtype fp8 \
  --gpu-memory-utilization 0.97 --max-model-len 65536
```

## LoRA hot-swapping (vLLM dynamic LoRAs)

```bash
export VLLM_ALLOW_RUNTIME_LORA_UPDATING=True
vllm serve unsloth/Llama-3.3-70B-Instruct \
  --quantization fp8 --kv-cache-dtype fp8 \
  --gpu-memory-utilization 0.97 --max-model-len 65536 \
  --enable-lora --max-loras 4 --max-lora-rank 64

curl -X POST http://localhost:8000/v1/load_lora_adapter \
  -H "Content-Type: application/json" \
  -d '{"lora_name": "LORA_NAME", "lora_path": "/path/to/LORA"}'
curl -X POST http://localhost:8000/v1/unload_lora_adapter \
  -H "Content-Type: application/json" -d '{"lora_name": "LORA_NAME"}'
```

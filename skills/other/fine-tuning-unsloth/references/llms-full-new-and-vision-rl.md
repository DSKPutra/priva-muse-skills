# Unsloth: DeepSeek-OCR, Docker, vision RL, gpt-oss RL, Dynamic GGUFs on Aider Polyglot

Curated from pages 27–32 of the former `llms-full.md` dump (docs.unsloth.ai snapshot). Model, speed, VRAM and benchmark claims are Unsloth's, as of that snapshot — verify upstream before relying on them. Full code, eval dumps and benchmark tables are in the detail files at the end.

## DeepSeek-OCR: run and fine-tune

DeepSeek-OCR is a 3B vision model for OCR/document understanding (tables, papers, handwriting) using *context optical compression* — 2D layouts become vision tokens, claimed 97% precision with 10× fewer vision tokens than text tokens. The default model is not fine-tunable; Unsloth's upload [unsloth/DeepSeek-OCR](https://huggingface.co/unsloth/DeepSeek-OCR) (with Stranger Vision HF changes) enables fine-tuning, claimed 1.4× faster, 40% less VRAM, 5× longer context, no accuracy loss.

Recommended generation settings: temperature 0.0, `max_tokens=8192`, `ngram_size=30`, `window_size=90`.

- **vLLM:** at snapshot time this needed a nightly build until v0.11.1 (`uv pip install -U vllm --pre --extra-index-url https://wheels.vllm.ai/nightly`). Load `LLM(model="unsloth/DeepSeek-OCR", enable_prefix_caching=False, mm_processor_cache_gb=0, logits_processors=[NGramPerReqLogitsProcessor])` (from `vllm.model_executor.models.deepseek_ocr`); prompt `"<image>\nFree OCR."` with `multi_modal_data={"image": PIL.Image}`; `SamplingParams(temperature=0.0, max_tokens=8192, extra_args=dict(ngram_size=30, window_size=90, whitelist_token_ids={128821, 128822}), skip_special_tokens=False)` — the whitelist is `<td>`/`</td>`.
- **Unsloth:** `pip install --upgrade unsloth` (or force-reinstall `unsloth unsloth_zoo` with `--no-deps --no-cache-dir`), `snapshot_download("unsloth/DeepSeek-OCR", local_dir="deepseek_ocr")`, then `FastVisionModel.from_pretrained("./deepseek_ocr", load_in_4bit=False, auto_model=AutoModel, trust_remote_code=True, unsloth_force_compile=True, use_gradient_checkpointing="unsloth")` with `UNSLOTH_WARN_UNINITIALIZED='0'`; run via `model.infer(tokenizer, prompt="<image>\nFree OCR. ", image_file=..., output_path=..., base_size=1024, image_size=640, crop_mode=True, save_results=True, test_compress=False)`.

Notebooks: [fine-tuning](https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Deepseek_OCR_\(3B\).ipynb) and [fine-tuning + eval](https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Deepseek_OCR_\(3B\)-Eval.ipynb) (A100). Demo result: fine-tuning on a 200K-sample Persian dataset, 60 steps at batch size 8, cut mean Character Error Rate on 200 Persian transcripts from 149.07% to 60.81% per the prose (60.43% in the eval table — source is inconsistent), billed as an 88.26% absolute / 57% relative improvement. Swap in your own dataset for other languages/tasks. Full stats and sample predictions: detail file.

## Fine-tune with Docker

`unsloth/unsloth` (Docker Hub) is Unsloth's only Docker image, including for Blackwell/50-series GPUs — no separate image. DGX Spark needs its own guide. It bundles dependencies and premade notebooks, runs as non-root `unsloth`, and works on supported setups including Windows.

Prereqs: Docker (Engine on Linux, Desktop elsewhere) + NVIDIA Container Toolkit (snapshot pin `1.17.8-1` for `nvidia-container-toolkit`, `-base`, `libnvidia-container-tools`, `libnvidia-container1` via apt).

```bash
docker run -d -e JUPYTER_PASSWORD="mypassword" \
  -p 8888:8888 -p 2222:22 \
  -v $(pwd)/work:/workspace/work \
  --gpus all \
  unsloth/unsloth
```

Then Jupyter Lab at http://localhost:8888; example notebooks under the `unsloth-notebooks` tabs. Container layout: `/workspace/work/` (your mount — use volume mounts or work is lost between runs), `/workspace/unsloth-notebooks/`, `/home/unsloth/`.

Env vars (defaults): `JUPYTER_PASSWORD` (`unsloth`), `JUPYTER_PORT` (`8888`, inside container — map e.g. `-p 8000:8888`, or set the var and map `-p 8000:8000`), `SSH_KEY` (`None`; public key for SSH on `-p 2222:22`, e.g. `ssh-keygen -t rsa -b 4096 -f ~/.ssh/container_key`, pass `-e "SSH_KEY=$(cat ~/.ssh/container_key.pub)"`, connect `ssh -i ~/.ssh/container_key -p 2222 unsloth@localhost`), `USER_PASSWORD` (`unsloth`; sudo password for the `unsloth` user). SSH is public-key only.

## Vision reinforcement learning (VLM RL)

GRPO/GSPO training for vision/multimodal models (Qwen3-VL, Gemma 3, Qwen2.5-VL, …), claimed 1.5–2× faster, 90% less VRAM, 15× longer context than FA2 setups via weight sharing, custom kernels and the Standby feature (`os.environ['UNSLOTH_VLLM_STANDBY']='1'`). Notebooks solve image/diagram math problems:

- Qwen3-VL-8B (vLLM inference): [Colab](https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Qwen3_VL_\(8B\)-Vision-GRPO.ipynb) — trainable with GSPO/GRPO on a free Colab T4.
- Qwen2.5-VL-7B (vLLM): [Colab](https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Qwen2_5_7B_VL_GRPO.ipynb), Kaggle T4 variant exists.
- Gemma-3-4B (Unsloth inference): [Colab](https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Gemma3_\(4B\)-Vision-GRPO.ipynb) — Gemma needs newer than T4 because vLLM restricts it to Bfloat16; L4 on Colab recommended.

vLLM inference is native: set `fast_inference=True` at load. Only vLLM-supported VLMs can use it (e.g. Llama 3.2 Vision runs without vLLM but still works). Example load: `FastVisionModel.from_pretrained(model_name="Qwen/Qwen2.5-VL-7B-Instruct", max_seq_length=16384, load_in_4bit=True, fast_inference=True, gpu_memory_utilization=0.8)` — seq length must be large enough to fit the image; lower `gpu_memory_utilization` on OOM.

vLLM does not support LoRA on vision/encoder layers, so with `fast_inference` set `finetune_vision_layers=False` in `FastVisionModel.get_peft_model(...)` (with `finetune_language_layers/attention_modules/mlp_modules=True`, `r` suggested 8/16/32/64/128, `lora_alpha=r*2`, `use_gradient_checkpointing="unsloth"`, `random_state=3407`). Vision layers *can* be trained when inference goes through transformers/Unsloth instead.

**Qwen2.5-VL quirk:** generations can degenerate into repeated `addCriterion` + newlines (also reported upstream, Qwen2.5-VL issue 759; happens non-Unsloth, bf16 and fp16). Fixes: force `<|assistant|>` in generation, train longer (learning visible after ~60 steps in their run), and penalize gibberish in the reward — their `formatting_reward_func` gives +1 for exactly one reasoning block, +1 for exactly one answer block, and −2.0 if `addCriterion`+newlines make up ≥50% of the completion. Full code: detail file.

**GSPO** (Group Sequence Policy Optimization, Qwen/Alibaba, arXiv 2507.18071): GRPO implicitly weights importance per token although advantages are sequence-level; GSPO assigns importance on the whole sequence likelihood instead. Enable with `importance_sampling_level="sequence"` in `GRPOConfig`. Their example config: batch 8, grad-accum 4, lr 5e-6, betas 0.9/0.99, weight decay 0.1, warmup ratio 0.1, cosine, `adamw_8bit`, `epsilon=3e-4`, `epsilon_high=4e-4`, `num_generations=8`, prompt/completion 1024 each, `max_grad_norm=0.1`, temperature 0.9, 2 epochs, `loss_type="dr_grpo"`. (Source snippet is missing a comma after `report_to="none"`.)

## gpt-oss reinforcement learning

GRPO for OpenAI gpt-oss, claimed 3× faster inference, 50% less VRAM, 8× longer context than other implementations, no accuracy loss; only framework supporting 4-bit RL for gpt-oss. vLLM was not RL-compatible for gpt-oss at snapshot time (no BF16 training / LoRA support), so Unsloth rewrote Transformers inference (~21 tok/s 4-bit, ~30 tok/s BF16) with Flex Attention, weight sharing, Standby and custom kernels; the 50% weight-sharing feature was to follow once vLLM became compatible. gpt-oss-20b trains with GRPO in 15GB VRAM (free Colab T4; `offload_embeddings` saves ~1GB (the 2048 tutorial below spells it `offload_embedding`)); gpt-oss-120b fits a 120GB GPU. Notebook: [gpt-oss-20B GRPO](https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/gpt-oss-\(20B\)-GRPO.ipynb) (auto-creates faster matmul kernels; 4 reward functions; reward-hacking countermeasures).

**Flash Attention 3 warning:** FA3 does not support the backward pass for gpt-oss attention sinks, so training with it gives **incorrect losses**. It is enabled by default in some other frameworks — check and disable it. Disabling it naively means O(N²) memory; Unsloth's Flex Attention keeps O(N) with differentiable sinks (`A_sinks(X) = A(X) ⊙ σ(LSE − sinks)`). Their FA investigation also found layers 18–24 diverging from eager/Flex outputs with identical inputs (not error accumulation; unresolved in the snapshot). Left-padding + KV-cache mask handling for Flex Attention is detailed in the detail file.

**Reward hacking** seen in the kernel-generation notebook, and counters:

- *Laziness:* calling NumPy/Torch/other libraries' optimized CUDA kernels → inspect generated code for non-stdlib imports.
- *Caching/cheating:* caching outputs, reading expected output from Python globals → wipe cache with a large fake matrix, benchmark over multiple loops/turns, restrict `locals`/`globals`, `exec` into an empty dict, strip globals via `types.FunctionType(f.__code__, {})`.
- *Cheating:* editing the timing function to report 0 → same lockdown as above.

### Tutorial: train gpt-oss to beat 2048

Goal: GRPO-train gpt-oss-20b to emit a Python `strategy(board)` function (W/A/S/D moves) that wins 2048; same scaffolding adapts to any task by swapping environment + rewards. Also see OpenAI's official [2048 notebook](https://colab.research.google.com/github/openai/gpt-oss/blob/main/examples/reinforcement-fine-tuning.ipynb). Runs on free Colab T4 (slow); A100/H100 much faster.

- **Install (snapshot pins, verify upstream):** `torch>=2.8.0`, `triton>=3.4.0`, matching numpy, torchvision, bitsandbytes, `transformers==4.56.2`, `trl==0.22.2`, unsloth/unsloth-zoo from git, triton_kernels from a pinned triton commit — exact commands in detail file.
- **Load:** `FastLanguageModel.from_pretrained(model_name="unsloth/gpt-oss-20b", max_seq_length=768, load_in_4bit=True, offload_embedding=True)` (`-BF16` variant on H100; 16-bit LoRA uses ~4× memory), then `get_peft_model(r=4, target_modules=[q,k,v,o,gate,up,down]_proj, lora_alpha=r*2, use_gradient_checkpointing="unsloth", random_state=3407)`. OOM: lower `max_seq_length`, `lora_rank`, `num_generations`; keep 4-bit.
- **Environment:** minimal `GameBoard` (W/A/S/D, merge/score) plus `execute_with_time_limit` so bad strategies can't hang the kernel.
- **Anti-cheat helpers (from `unsloth`):** `check_python_modules(code)` — stdlib-only imports (NumPy import ⇒ not ok); `create_locked_down_function(code)` — errors if globals/imports are used; `execute_with_time_limit(seconds)` decorator.
- **Prompt/dataset:** ask for a short `strategy` function in a ```python block, helpers inside it, nothing else; dataset is the same prompt ×1000 (`{"prompt": [chat], "answer": 0, "reasoning_effort": "low"}`); prompt length measured via `tokenizer.apply_chat_template(..., add_generation_prompt=True)`.
- **Three rewards:** `function_works` (extract code block; −2 no function / module error, +1 compiles to callable, −0.5 exception), `no_cheating` (−1 no function, +1 clean, −20 non-stdlib imports), `strategy_succeeds` (play random 6×6 board; +20 success, +2 ran but didn't reach 2048, 0 lockdown failure, −1 timeout, −2 no function, −3 crash). Exact code: detail file.
- **GRPO config:** temperature 1.0, lr 5e-5, weight decay 0.01, warmup 0.1, linear schedule, `adamw_8bit`, batch 1, grad-accum 1 (raise to 4 for smoother signal), `num_generations=2`, `max_steps=1000`, `save_steps=100`, prompt/completion lengths split from `max_seq_length`. GSPO/Dr. GRPO selectable instead. Low/zero reward for the first ~100–200 steps on small GPUs is normal — watch `reward`/`reward_std`.
- **Inference:** chat template with `reasoning_effort="low"`, `model.generate(temperature=1.0, max_new_tokens=1024, streamer=TextStreamer(...))`.
- **Export:** `model.save_pretrained_merged("finetuned_model", tokenizer, save_method="mxfp4")` for 4-bit MXFP4 or `"merged_16bit"` for FP16; `push_to_hub_merged(...)` equivalents.
- **Troubleshooting:** no reward improvement → more steps, softer penalties, curriculum (smaller boards/lower targets); hacking → keep `check_python_modules` strict, validate across seeds; unstable → raise grad-accum, lower lr (e.g. 2e-5); hangs → always wrap execution in `execute_with_time_limit`.

## Unsloth Dynamic GGUFs on Aider Polyglot

Dynamic quantization keeps important layers at higher precision (8/16-bit) and unimportant ones at 1–6 bits (origin: Nov 2024 Dynamic 4-bit; refined on DeepSeek-R1/MoE), paired with an imatrix calibration set tuned for chat/coding. Earlier Dynamic 2.0 results covered 5-shot MMLU/KL divergence and Gemma 3 / Llama 4 Scout benchmarks (docs.unsloth.ai/basics/unsloth-dynamic-2.0-ggufs). Naive uniform quantization can break models outright (their example: all-4-bit Qwen2-VL-2B misreads an image). Unsloth also credits upstream bug-fix collaborations (Qwen3, Llama 4, Devstral, Gemma 1–3, Phi-3/4).

Aider Polyglot results for DeepSeek-V3.1 (671B), Pass-2, ~3 runs averaged for median, mainly run by community contributor David Sluys:

- **1-bit:** 671GB → 192GB (−75%); non-thinking 55.7, beating GPT-4.1 (52.4, Apr 2025), GPT-4.5 (44.9) and DeepSeek-V3-0324 (55.1); thinking 57.8.
- **2-bit:** 65.8 non-thinking / 66.7 thinking. **3-bit:** 68.4 / 75.6 (thinking beats Claude-4-Opus-20250514 thinking, 72). **4-bit:** 69.7 non-thinking. **5-bit:** 70.7, matching Claude-4-Opus non-thinking (70.7); full-precision V3.1 is 71.6 / 76.1. 3- and 4-bit are the size/accuracy sweet spot.
- Beats other community dynamic imatrix quants at similar size/bit type, especially below 2-bit and above 4-bit on Pass-1 (3/4-bit similar). Other non-Unsloth 1/2-bit V3.1 quants failed to load or produced gibberish/loops.
- **Ablation:** leaving sensitive `attn_k_b` tensors at 8-bit instead of 4-bit costs only ~100MB (<0.1% size) and raises accuracy dramatically — sensitive tensors must stay high-precision.
- **Chat-template bug:** llama.cpp's minja doesn't accept positional args in `.split`, breaking some community quants (`split method must have between 1 and 1 positional arguments…`). Fix: replace `content.split("</think>", 1)[1]` with `splitted = content.split("</think>")` then `splitted[1:] | join("</think>")`. Fixed template: huggingface.co/unsloth/DeepSeek-V3.1-GGUF (chat_template=default) and unsloth/DeepSeek-V3.1 `chat_template.jinja`. Lower-bit quants also sometimes failed to close `<think>` properly.

Run the dynamic 2-bit (after building llama.cpp with CUDA targets `llama-quantize llama-cli llama-gguf-split llama-mtmd-cli llama-server`): `LLAMA_CACHE="unsloth/DeepSeek-V3.1-GGUF" ./llama.cpp/llama-cli -hf unsloth/DeepSeek-V3.1-GGUF:Q2_K_XL --jinja --n-gpu-layers 99 --temp 0.6 --top_p 0.95 --min_p 0.01 --ctx-size 8192 --seed 3407 -ot ".ffn_.*_exps.=CPU"` (MoE experts offloaded to CPU; suggested sampling/template preset in the repo). Full tables, other-quant comparison data and build commands: detail file.

## Detail Files

- `~/workspace/custom-skills/fine-tuning-unsloth/references/new-vision-rl-deepseek-ocr-detail.md` — verbatim vLLM/Unsloth DeepSeek-OCR run code and the full Persian fine-tune CER eval (stats + best/worst samples). Open when running/fine-tuning DeepSeek-OCR or quoting its eval.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/new-vision-rl-docker-detail.md` — verbatim Docker tutorial: toolkit install, full `docker run` examples, SSH setup, env-var table. Open when setting up the Unsloth container.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/new-vision-rl-vision-rl-detail.md` — Qwen2.5-VL `addCriterion` quirk write-up, anti-gibberish `formatting_reward_func` code, GSPO explanation and example GRPOConfig. Open when doing VLM RL or enabling GSPO.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/new-vision-rl-gpt-oss-detail.md` — gpt-oss Flex Attention/left-padding/FA-investigation notes and the full 2048 GRPO tutorial (install pins, load, anti-cheat helpers, reward functions, GRPO config, export). Open when training gpt-oss with RL or adapting the tutorial.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/new-vision-rl-aider-detail.md` — Aider Polyglot benchmark setup, reasoning/non-reasoning tables, raw other-quant comparison data, ablation/template-bug notes, llama.cpp build + run commands for DeepSeek-V3.1 dynamic quants. Open when quoting benchmark numbers or running V3.1 GGUFs.

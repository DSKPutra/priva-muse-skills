# Unsloth: running/saving (GGUF, Ollama, vLLM, SGLang), inference, TTS, Dynamic 2.0, vision, DGX Spark, Blackwell, multi-GPU, checkpoints, troubleshooting, chat templates, QAT, env flags, continued pretraining, benchmarks

From an upstream docs.unsloth.ai snapshot (former `llms-full.md` pages 56–78). Model, version, and benchmark claims are as of that snapshot — verify upstream before relying on them. Detail that is not needed every turn is in the files under Detail Files at the end; open the matching one with `muse.read` before giving exact flags, tables, or long code.

## Saving and exporting a fine-tune

GGUF (for Ollama, Jan AI, Open WebUI, llama.cpp):

```python
model.save_pretrained_gguf("directory", tokenizer, quantization_method="q4_k_m")  # or q8_0, f16
model.push_to_hub_gguf("hf_username/directory", tokenizer, quantization_method="q4_k_m")
```

Recommended quants: `q4_k_m`/`q5_k_m` (small, fast), `q8_0` (high resource, acceptable), `f16` (fastest conversion, full accuracy, memory-hungry); `not_quantized`/`fast_quantized`/`quantized` trade conversion speed against inference speed/size. Full list of 24 options and the manual llama.cpp conversion (`merged_16bit` → `convert_hf_to_gguf.py --outtype f16|bf16|q8_0 --split-max-size 50G`) are in the export/serving detail file.

16-bit merged or LoRA-only (vLLM, SGLang, HF):

```python
model.save_pretrained_merged("model", tokenizer, save_method="merged_16bit")
model.push_to_hub_merged("hf/model", tokenizer, save_method="merged_16bit", token="")
model.save_pretrained_merged("model", tokenizer, save_method="lora")  # adapters only
# equivalently: model.save_pretrained("model"); tokenizer.save_pretrained("tokenizer")
```

`merged_4bit` (and `merged_4bit_forced`) merge to 4-bit for HF loading — highly discouraged unless you know the use, e.g. DPO or HF online inference.

Ollama: export to GGUF and Unsloth auto-creates the `Modelfile`, including the fine-tuning chat template; create the Ollama model from it and call the local server. In the Colab notebook's quant list set only one row to `True` (normally `Q8_0`), or export takes far longer than its usual 5–10 minutes. LoRA adapters are ~100 MB. Step-by-step flow is in the export/serving detail file.

Save crashes/OOM: lower `maximum_memory_usage` from its 0.75 default, e.g. `model.save_pretrained(..., maximum_memory_usage=0.5)`. Colab saves `.bin` (~4x faster); force safetensors with `safe_serialization=None`.

## Inference and serving

Unsloth native inference is claimed 2x faster for QLoRA, LoRA, and non-LoRA paths with no code change:

```python
from unsloth import FastLanguageModel
from transformers import TextStreamer
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="lora_model", max_seq_length=max_seq_length,
    dtype=dtype, load_in_4bit=load_in_4bit)
FastLanguageModel.for_inference(model)
_ = model.generate(**inputs, streamer=TextStreamer(tokenizer), max_new_tokens=64)
```

vLLM: install with `uv pip install -U vllm --torch-backend=auto` (AMD: `rocm/vllm-dev:nightly` Docker), then `vllm serve <model>`. Key flags: `--gpu-memory-utilization` (default 0.9; lower on OOM), `--max-model-len`, `--quantization fp8` with `--kv-cache-dtype fp8`, `--tensor-parallel-size`/`--pipeline-parallel-size` for multi-GPU, `--enable-lora --max-loras N --max-lora-rank R` for LoRA serving. LoRA hot-swapping needs `VLLM_ALLOW_RUNTIME_LORA_UPDATING=True`, then POST to `/v1/load_lora_adapter` / `/v1/unload_lora_adapter`. Full flag table and examples are in the export/serving detail file.

SGLang: `uv pip install "sglang" --prerelease=allow`, then `python3 -m sglang.launch_server --model-path <model> --host 0.0.0.0` (Docker variant in the detail file).

## If exported results are poor

Good in Unsloth but gibberish, endless, or repeated output in Ollama/vLLM/llama.cpp is most commonly the **wrong chat template**: inference must use the exact template used in training. Also check the correct EOS token and whether the engine adds or omits a BOS token. Unsloth's conversational notebooks force the template and fix most cases. Other fixes (update command, download stuck at 90–95%, CUDA device-side assert, all-labels-`-100`, Gemma3n uninitialized weights, UTF-8 locale, Q8_K_XL slow on Mac) are in the troubleshooting detail file; first moves are the pre-installed Docker image and `pip install --upgrade --force-reinstall --no-cache-dir --no-deps unsloth unsloth_zoo`.

## Phi-4 Reasoning

Plus/standard are 14B, mini is 4B; run the Dynamic 2.0 GGUFs (`unsloth/Phi-4-reasoning-plus-GGUF`, `Phi-4-reasoning-GGUF`, `Phi-4-mini-reasoning-GGUF`) or fine-tune the `-unsloth-bnb-4bit` safetensors. Inference: temperature 0.8, top_p 0.95. Templates differ: mini uses `<|system|>…<|end|><|user|>…<|end|><|assistant|>`; the 14B models use a long `<|im_start|>system<|im_sep|>` prompt structuring replies as `<think>…</think>` plus solution. Ollama: `ollama run hf.co/unsloth/Phi-4-mini-reasoning-GGUF:Q4_K_XL`. llama.cpp needs `--jinja` for reasoning except on mini. Exact templates and commands are in the export/serving detail file.

## Text-to-speech fine-tuning

Supported: Sesame CSM, Orpheus, transformers TTS (Spark, CrisperWhisper, …) and Whisper STT; snapshot claim 1.5x faster, 50% less memory. Prefer models under 3B. CSM-1B is a base model needing per-speaker audio context (no fixed voice across generations); Orpheus-ft (3B) has consistency from 8 voice actors, emotion tags (`<laugh>`, `<sigh>`, …), no separate vocoder, and llama.cpp export. Train LoRA 16-bit with `load_in_4bit=False`. Data is audio+transcript pairs, fully annotated and normalized, resampled to the model's rate (24 kHz for Orpheus); `max_new_tokens=125` ≈ 10 s of audio. Warning from the snapshot itself: text-only tokenization will not teach audio — training labels must be audio tokens from the model's codec unless your Unsloth version's processor handles it. Zero-shot cloning captures tone but not pacing/prosody; fine-tuning is for expressive replication. Dataset prep, training arguments, and notebooks are in the TTS/vision/Dynamic detail file.

## Dynamic 2.0 GGUFs

Per-layer, per-model dynamic quantization calibrated on >1.5M tokens of chat data; works on MoE and non-MoE, runs in llama.cpp/Ollama/Open WebUI. Judge quants by KL divergence to the full-precision model, not perplexity (token values cancel; MMLU can hide answer "flips"), and beware calibration overfitting: Wikipedia-calibrated imatrix quants look good on Wikipedia tests, and text-only calibration fails instruct models. Snapshot benchmarks (Gemma 3 QAT/KLD tables, Llama 4 bug fixes, released-model list) are in the TTS/vision/Dynamic detail file.

## Vision fine-tuning

Use same-size images, 300–1000 px. `FastVisionModel.get_peft_model` toggles `finetune_vision_layers`, `finetune_language_layers`, `finetune_attention_modules`, `finetune_mlp_modules` (all on by default), typically `r=16, lora_alpha=16`, `modules_to_save=["lm_head", "embed_tokens"]`. Data is chat messages whose user content mixes `{"type": "text", …}` and `{"type": "image", "image": …}`. For multi-image training build the converted dataset with a list comprehension, not `ds.map` (Arrow standardization is strict about image columns). Format, inference check, and notebooks are in the TTS/vision/Dynamic detail file.

## Hardware: DGX Spark, Blackwell, multi-GPU

DGX Spark (128 GB unified): snapshot claim up to 200B fine-tuning; gpt-oss-120b QLoRA 4-bit ≈ 68 GB. Build `Dockerfile_DGX_Spark` from unslothai/notebooks, run with `--gpus=all --net=host --ipc=host`, remove notebook install cells. Blackwell (RTX 5060–5090, RTX PRO 6000, B200-class): plain `pip install unsloth` or the single `unsloth/unsloth` Docker image; xformers is optional (SDPA fallback) and builds from source with `TORCH_CUDA_ARCH_LIST="12.0"` (12.1 on Spark). With uv/conda, install vLLM with CUDA 12.8 wheels first or torch resolves to cu126; Blackwell needs `triton>=3.3.1`. Full Dockerfile, uv/conda/WSL recipes are in the hardware detail file.

Multi-GPU (snapshot: via Accelerate/DeepSpeed FSDP/DDP, simpler official support forthcoming): set `ddp_find_unused_parameters=False`, launch with `accelerate launch train.py` or `torchrun --nproc_per_node N -m train.py`. To split one model across GPUs use `device_map="balanced"` in `from_pretrained`.

## Checkpoints, evaluation, early stopping

```python
args=TrainingArguments(..., output_dir="outputs", save_strategy="steps", save_steps=50)
trainer.train(resume_from_checkpoint=True)
```

WandB via `report_to="wandb"` (+ `WANDB_PROJECT`, `WANDB_LOG_MODEL="checkpoint"`), resumable from a WandB artifact. Evaluation: always `train_test_split(test_size=0.01, shuffle=True, seed=3407)`; keep `per_device_eval_batch_size<=2` and `fp16_full_eval=True` (or bf16) to avoid eval OOM. Early stopping needs `load_best_model_at_end=True`, `metric_for_best_model="eval_loss"`, and an `EarlyStoppingCallback`. Full configs are in the troubleshooting detail file.

## Chat templates

Templates live in unsloth's `chat_templates.py`; inspect with `list(CHAT_TEMPLATES.keys())`, apply with `get_chat_template(tokenizer, chat_template="gemma-3")`, format with `tokenizer.apply_chat_template(convo, tokenize=False, add_generation_prompt=False)`. ShareGPT `from`/`value` data: run `standardize_sharegpt` first, or pass `mapping={"role": "from", "content": "value", "user": "human", "assistant": "gpt"}`; `map_eos_token=True` maps `<|im_end|>` to `</s>`. Single-turn data can be merged into multi-turn with `conversation_extension=N` (plus `output_column_name`). Custom templates need `{INPUT}`/`{OUTPUT}` (optional `{SYSTEM}`), or a `(template, eos_token)` tuple with the EOS inside the template. Worked code is in the troubleshooting detail file; the snapshot's custom-Jinja example is mangled, so take one from upstream.

## QAT, environment flags, continued pretraining

Quantization-aware training (TorchAO): fake-quantize during training so 4-bit export recovers much of PTQ's accuracy loss (snapshot: up to 70% recovered, +1–3% GPQA/MMLU-Pro, no inference overhead). Enable in `get_peft_model(..., qat_scheme="int4")` (`fp8-int4`, `fp8-fp8`, `int8-int4`, `int4`) after loading `load_in_16bit=True`; export via `quantize_(model, QATConfig(step="convert"))` then `model.save_pretrained_torchao(...)`. The same save call without QAT is plain PTQ (e.g. dynamic float8); QAT models also export to ExecuTorch for mobile.

Useful env flags (set before importing Unsloth): `UNSLOTH_COMPILE_DISABLE`, `UNSLOTH_DISABLE_FAST_GENERATION`, `UNSLOTH_STABLE_DOWNLOADS` (stuck downloads), `UNSLOTH_FORCE_FLOAT32` (Gemma 3 on fp16 machines), `UNSLOTH_RETURN_LOGITS`, `UNSLOTH_DISABLE_AUTO_UPDATES`. Full table is in the troubleshooting detail file.

Continued pretraining steers a base model into new languages/domains: continue from a saved LoRA adapter by loading it as `model_name` (optimizer state resets), and train `lm_head`/`embed_tokens` (drop `embed_tokens` if Colab OOMs) with `embedding_learning_rate` 2–10x below the main rate via `UnslothTrainer`/`UnslothTrainingArguments`.

## Benchmarks (snapshot)

H100/Blackwell, Alpaca, batch 2, grad accum 4, rank 32, QLoRA all-linear: Llama 3.3 70B and 3.1 8B both 2x HF+FA2 speed, >75%/>70% VRAM reduction, 13x/12x longer context. Max-context tables by GPU size (e.g. 8B: 342,733 tokens on 80 GB vs 28,454 for HF+FA2) are in the troubleshooting detail file.

## Detail Files

- `~/workspace/custom-skills/fine-tuning-unsloth/references/saving-and-basics-export-serving-detail.md` — Phi-4 Reasoning templates/commands, full GGUF quant list and manual conversion, Ollama Colab flow, vLLM/SGLang install and deploy, vLLM engine-argument table, LoRA hot-swapping. Open with `muse.read` for export/serving specifics.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/saving-and-basics-tts-vision-dynamic-detail.md` — TTS model choice, dataset prep and training code; Dynamic 2.0 method, KL-divergence rationale, Gemma 3/Llama 4 benchmark tables; vision data format and inference code. Open with `muse.read` for TTS, vision, or quant-benchmark work.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/saving-and-basics-hardware-detail.md` — DGX Spark Dockerfile and run commands, Blackwell pip/uv/conda/WSL recipes, multi-GPU setup and community forks. Open with `muse.read` for hardware-specific setup.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/saving-and-basics-troubleshooting-templates-qat-detail.md` — checkpoints/WandB/eval/early-stopping configs, troubleshooting FAQs and citations, chat-template code, QAT export code, env-flag table, continued pretraining, benchmark tables. Open with `muse.read` for errors, templates, QAT, or exact numbers.

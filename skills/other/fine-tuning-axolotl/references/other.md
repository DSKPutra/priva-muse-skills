# Axolotl — Other

Install, core config, datasets, precision, distributed training, quantization, inference/merging, and troubleshooting for Axolotl, the free open-source (Apache-2.0) LLM fine-tuning framework. Condensed from 26 pages at docs.axolotl.ai (each section names its source). The scrape truncated some lists — flagged where it matters; detail files are at the end. Version pins are as scraped; verify before a fresh install.

## Install and quickstart

Source: docs.axolotl.ai/docs/installation.html, getting-started.html, docker.html

Install PyTorch first (pytorch.org/get-started/locally), then Axolotl with `--no-build-isolation` so it detects the installed PyTorch instead of clobbering it and picks matching dependency versions:

```bash
pip3 install -U packaging setuptools wheel ninja
pip3 install --no-build-isolation axolotl[flash-attn,deepspeed]
axolotl fetch examples
axolotl fetch deepspeed_configs   # optional
axolotl train examples/llama-3/lora-1b.yml
```

The homepage pins `packaging==23.2 setuptools==75.8.0`; the installation page does not pin them — prefer the installation page. With uv: install uv, set `UV_TORCH_BACKEND` (e.g. `cu126`), `uv venv --no-project --relocatable`, then `uv pip install packaging setuptools wheel`, `uv pip install torch==2.6.0` (the recommended version in the scrape), `uv pip install awscli pydantic`, then Axolotl from PyPI. Edge/development builds give the latest features between releases. On Windows use WSL2 or Docker. Hugging Face login is optional (needed for gated/private models and datasets).

Blackwell GPUs: PyTorch 2.7.0 + CUDA 12.8 per the installation page, with Docker tags `axolotlai/axolotl:main-py3.11-cu128-2.7.0` or the cloud variant; the Docker page says PyTorch 2.7.1 + CUDA 12.8 — verify which is current.

Docker is less error-prone than a local install: `docker run --gpus '"all"' --rm -it axolotlai/axolotl:main-latest`. Images on Docker Hub:

- `axolotlai/axolotl-base` — minimal nvidia/cuda base (python, torch, git, git-lfs, awscli, pydantic); tags `main-base-py{python}-cu{cuda}-{pytorch}`.
- `axolotlai/axolotl` — main image; tags `main-py{python}-cu{cuda}-{pytorch}`, `main-latest` (torch 2.6.0, py3.11, cu12.4 in the scrape), nightly `{branch}-{YYYYMMDD}-…`, releases `{version}`; suffixes like `-vllm` add packages.
- `axolotlai/axolotl-cloud` — main plus cache-dir env/tmux; JupyterLab by default (`JUPYTER_DISABLE=1` off). Persist via `/workspace/data`; `/workspace/axolotl` is ephemeral. `-term` = cloud without tmux.

The YAML config controls everything, and the same file is used for training, inference, and merging. A minimal LoRA run:

```yaml
base_model: NousResearch/Llama-3.2-1B
load_in_8bit: true
adapter: lora
datasets:
  - path: teknium/GPT4-LLM-Cleaned
    type: alpaca
dataset_prepared_path: last_run_prepared
val_set_size: 0.1
output_dir: ./outputs/lora-out
```

For your own data, point `datasets.path` at a local file (e.g. `my_data.jsonl`, `type: alpaca`) and set `micro_batch_size`/`num_epochs`/`learning_rate` (example 2/3/0.0003). Formats are in `dataset-formats.md`. Cite Axolotl as: Axolotl maintainers and contributors, *Axolotl: Open Source LLM Post-Training*, github.com/axolotl-ai-cloud/axolotl, Apache-2.0, 2023.

## Core config

Source: docs.axolotl.ai/docs/config-reference.html — full list in the detail files below.

Required: `base_model` (HF repo or local path) and `learning_rate`. Defaults that bite if forgotten: `output_dir: ./model-out`, `sequence_len: 512`, `micro_batch_size: 1`, `gradient_accumulation_steps: 1`, `num_epochs: 1.0`, `val_set_size: 0.0`, `bf16: auto`, `optimizer: adamw_torch_fused`, `lr_scheduler: cosine`, `weight_decay: 0.0`, `train_on_inputs: false`, `lora_dropout: 0.0`, `load_in_8bit/load_in_4bit: false`, `gradient_checkpointing: false`, `save_safetensors: true`, `shuffle_merged_datasets: true`.

- `adapter: lora` or `qlora`; leave blank to train all parameters. LoRA fields: `lora_r`, `lora_alpha`, `lora_target_modules`/`lora_target_linear`, `lora_modules_to_save` (needed for new tokens — `embed_tokens` and `lm_head` on Llama/Mistral), `lora_model_dir` for an existing adapter, `peft_use_dora`, `peft_use_rslora`. Merging creates `{output_dir}/merged`.
- Batch: total batch = `micro_batch_size × gradient_accumulation_steps × GPUs` (3×2×3 = 18). Gradient accumulation simulates a larger batch while only micro-batch activations are stored, so memory does not grow with the effective batch. Do not set `batch_size` manually.
- Sequence/packing: `sample_packing: true` is recommended (efficient multi-packing, block-diagonal attention); `excess_length_strategy: drop` (default) or `truncate` for rows over `sequence_len`; `pad_to_sequence_len` defaults on with packing and reduces fragmentation/OOM. Multipack with FlashAttention concatenates sequences and passes `cu_seqlens` (no attention mask); without it, SDPA/native attention with 4D masks packs less efficiently.
- Checkpoints/resume: `save_steps`/`saves_per_epoch`/`save_strategy` (`no`/`epoch`/`best`), `save_total_limit`, `save_only_model` (skips optimizer — cannot resume), `resume_from_checkpoint`, `auto_resume_from_checkpoints` (careful across models), `load_best_model_at_end`, `early_stopping_patience`, `loss_watchdog_threshold/patience` (abort after repeated high loss; threshold ≈ 2× starting loss).
- Chat template: `tokenizer_default` (default; errors if the tokenizer has none), a built-in (`alpaca/inst/chatml/gemma/cohere/llama3/phi_3/deepseek_v2/jamba`), `tokenizer_default_fallback_<name>`, or `jinja` + `chat_template_jinja`. Per-dataset: `roles_to_train`, `train_on_eos: all|turn|last` (default `turn`), `message_property_mappings`, `field_messages` (default `messages`), `drop_system_message`. Unset `eot_tokens` defaults to EOS, `train_on_eot` following `train_on_eos`.
- Tokens/embeddings: `special_tokens` (bos/eos/pad/unk), `tokens`, `added_tokens_overrides`, `shrink_embeddings` (off by default), `resize_token_embeddings_to_32x`, `embeddings_skip_upcast` for low VRAM.
- Logging: wandb (`use_wandb`, project/entity/run), MLflow, Comet, TensorBoard, OpenTelemetry/Prometheus (`use_otel_metrics`, port 8000), `logging_steps`, `include_tkps` (default true).
- Attention/kernels: `flash_attention`, `sdp_attention`, `xformers_attention`, `flex_attention` (+ `flex_attn_compile_kwargs`), `attn_implementation`, `torch_compile: auto|true` (auto = on for torch ≥ 2.6), `chunked_cross_entropy`, `tiled_mlp`, NEFTune `neftune_noise_alpha` (paper default 5, Llama/Mistral only).
- Internal fields (`is_*_derived_model`, `total_num_tokens`, …) are Axolotl-set; do not hand-edit.

## Datasets: loading and preprocessing

Source: docs.axolotl.ai/docs/dataset_loading.html, dataset_preprocessing.html

Loading uses HF `datasets` (`load_dataset`/`load_from_disk`); most configs need only `path`, sometimes `data_files`. Multiple entries merge. Local JSON/CSV/Parquet/Arrow: `ds_type` is inferred from the extension. A directory is tried as `save_to_disk` output first, then as a folder of files. On the Hub, distinguish uploaded files from a pushed HF Dataset; private datasets need `hf_use_auth_token: true`. Optional keys mirror `load_dataset`: `name`, `split`, `revision`, `trust_remote_code`. Remote `storage_options` are experimental: `s3://`, `gs://`/`gcs://`, `adl://`, `abfs://`/`az://`, `oci://`, or public `https://`; credentials via the provider's env/CLI chain (order truncated in scrape).

Preprocessing caches tokenized data under a hash of training parameters. `dataset_prepared_path` semantics are the trap:

- Left blank: cache goes to `./last_run_prepared/` but anything already there is ignored.
- Set explicitly (even to `./last_run_prepared`): the trainer reuses whatever is cached.
- Custom prompt strategies/templates are not detected by the hash, so changing templating logic with a prepared path set silently trains on the old prompt. Clear the cache or change the path after such edits.

For large datasets, preprocess first (preprocess CLI, with `dataset_prepared_path` set) — but not for `pretraining_dataset` or `skip_prepare_dataset: true`, which are prepared on demand and error under the preprocess CLI; use `axolotl train` directly there.

## Mixed precision and LoRA kernels

Source: docs.axolotl.ai/docs/mixed_precision.html, lora_optims.html

BF16 is the recommended format on modern GPUs: FP32 dynamic range at half the memory, more stable than FP16 (which suits older GPUs). `bf16: auto` (recommended), `bf16: true`, or `bf16: full` for full BF16 eval (the config reference types `bf16` as `'auto'|bool`, so check `full` against your version).

FP8 is experimental, needs H100/H200-class hardware and recent PyTorch with TorchAO (tensorwise scaling):

```yaml
fp8: true
fp8_enable_fsdp_float8_all_gather: true   # optional, FSDP only
torch_compile: true                        # critical: without it FP8 can be slower and use more memory than BF16
```

FP8 + FP8 all-gather gave ~10% more iterations/sec than BF16 on a 3B model; see `examples/llama-3/3b-fp8-fsdp2.yaml`.

LoRA optimizations (inspired by Unsloth) fuse SwiGLU/GeGLU Triton kernels and LoRA MLP/attention custom autograd for speed and memory, on single GPU and multi-GPU (DDP, DeepSpeed, FSDP2):

```yaml
lora_mlp_kernel: true
lora_qkv_kernel: true
lora_o_kernel: true
```

SFT only, not RLHF. Supported architectures are limited by the attention patching strategy (it replaces specific q/k/v/o projection code); adapters trained with dropout or bias may need retraining without them.

## Multi-GPU, multi-node, and NCCL

Source: docs.axolotl.ai/docs/multi-gpu.html, multi-node.html, ray-integration.html, sequence_parallelism.html, fsdp_qlora.html, nccl.html

DeepSpeed: `deepspeed: deepspeed_configs/zero1.json` in YAML or `--deepspeed` on the CLI (`axolotl fetch deepspeed_configs` first). Pick the ZeRO stage that offloads least while fitting VRAM; escalate Stage 1 → 2 → 3.

FSDP2 is recommended; FSDP1 is deprecated and slated for removal, as is the old `fsdp:` list — use `fsdp_version` + `fsdp_config` with unprefixed field names:

```yaml
fsdp_version: 2
fsdp_config:
  offload_params: false
  cpu_ram_efficient_loading: true
  auto_wrap_policy: TRANSFORMER_BASED_WRAP
  transformer_layer_cls_to_wrap: LlamaDecoderLayer  # the model's _no_split_modules entry
  state_dict_type: FULL_STATE_DICT
  reshard_after_forward: true
```

FSDP + QLoRA fits large models on consumer GPUs (the docs' example: 70B on two 24GB GPUs; `examples/llama-2/qlora-fsdp.yml`). If CPU offload still is not enough, `cpu_offload_pin_memory: false` with `offload_params: true` lets FSDP fall back to disk swap — slower, but avoids OOM. `qlora_sharded_model_loading` enables the sharded 4-bit loading this relies on.

Sequence parallelism (ring-flash-attention) splits one sequence across GPUs for contexts that OOM on a single GPU: `context_parallel_size` must be a divisor (>1) of the GPU count; optional `heads_k_stride` (must divide KV heads; larger = more memory, faster) and `ring_attn_func` (`varlen_llama3` default with sample packing, else `batch_ring`; config also lists `batch_zigzag`/`batch_stripe`). It composes with sample packing, but effective global batch divides by `context_parallel_size` (8 GPUs, CP=4, micro 2: batch 16 → 4). `sequence_parallel_degree` is the deprecated name.

Multi-node: same Axolotl commit and same config on every machine, main machine reachable. Three routes: Accelerate (`accelerate config`, FSDP in the Axolotl YAML, launch on each machine; `machine_rank` 0 on main, `num_processes` = total GPUs), Ray Train, or torchrun — recommended with InfiniBand (`NCCL_IB_DISABLE=0`, `NCCL_SOCKET_IFNAME`, `NCCL_BUFFSIZE=2097152`), via the new CLI: `axolotl train config.yaml --launcher torchrun -- --nnodes $n --nproc_per_node $g --rdzv_id $id --rdzv_backend c10d --rdzv_endpoint "$head_ip:$port"`. Full Accelerate/Ray examples are in the advanced-training detail file. Ray: `axolotl train … --use-ray` with `use_ray: true`, `ray_num_workers`, optional `resources_per_worker` (`GPU: 1` or `accelerator_type:L40S: 0.001`); only the head node needs the setup.

NCCL stalls: a collective timeout (default 30 minutes, `Watchdog caught collective operation timeout … Timeout(ms)=1800000`) with near-100% GPU use and low power usually means GPU-to-GPU communication, not compute. Try disabling PCI ACS if available, force NVLink (`nvidia-smi nvlink --status`, `export NCCL_P2P_LEVEL=NVL`), validate bandwidth with nccl-tests (`./build/all_reduce_perf -b 8 -e 128M -f 2 -g 3`), enable PyTorch/NCCL debug logging, and only then raise `ddp_timeout` in the config.

## Reward models, RLHF, multimodal

Source: /docs/reward_modelling.html, /docs/rlhf.html, /docs/multimodal.html — formats in the detail file.

Reward/RLHF wrap TRL and are beta; multimodal is beta with limited parity. Reward modelling: outcome RM is Bradley-Terry single-turn (`system`/`input`/`chosen`/`rejected`, `reward_model: true`, `model_type: AutoModelForSequenceClassification`, `num_labels: 1`, `center_rewards_coefficient` ≈ 0.01 for mean-zero rewards); process RM scores each reasoning step (`process_reward_model: true`, `AutoModelForTokenClassification`, `num_labels: 2`, `type: stepwise_supervised`).

RLHF: set `rl: dpo|ipo|kto|orpo|simpo|grpo`; dataset `type` is `{method}.{function}` from `src/axolotl/prompt_strategies/{method}` (e.g. DPO `chatml.intel`, `chatml.ultra`). IPO reuses DPO formats with a different loss; SimPO uses CPOTrainer with DPO formats. GRPO uses vLLM for generation (`pip install axolotl[vllm]`; the vLLM instance must take the last N GPUs, e.g. `CUDA_VISIBLE_DEVICES=2,3` with training on 0,1) and needs local custom reward functions. PEFT reference-model auto-unwrap is on by default, saving the memory of a second model.

Multimodal (VLM) training needs `processor_type: AutoProcessor`, `skip_prepare_dataset: true`, `remove_unused_columns: false`, `sample_packing: false`; samples are not truncated/dropped by `sequence_len`. Chat templates per model (`llama3_2_vision`, `llama4`, `pixtral`, …) and extra installs (`mistral-common[opencv]==1.8.5`, `librosa==0.11.0`, `timm==1.0.17`, `num2words==0.5.14`, uninstall `causal-conv1d` for one arch) are in the detail file. Datasets use an OpenAI-like message format with `type: image|audio|video` content. Text-only and text+image data can mix on newer VLM architectures, not LLaVA/Pixtral. Gemma3-1B is text-only — train it as a text model.

## Quantization (torchao PTQ/QAT)

Source: /docs/quantize.html, /docs/qat.html

Quantization uses torchao for post-training quantization and quantization-aware training; GGUF/GPTQ/EXL2 are not supported. Both share one schema:

```yaml
quantization:        # or qat: during training
  activation_dtype: int8   # int4 | int8 | float8
  weight_dtype: int4       # int4 | fp8 | nvfp4
  group_size: 32
  quantize_embedding: false
# qat only: fake_quant_after_n_steps
```

QAT applies fake quantization during training so the model adapts to quantization noise; afterwards run `axolotl quantize qat.yml` with the same config to produce the real quantized model in `{output_dir}/quantized`. With `hub_model_id` set, the pushed name gets the schema appended (e.g. `…-nvfp4w`).

## Inference and merging

Source: /docs/inference.html

Use the training config: `axolotl inference your_config.yml --lora-model-dir="./lora-output-dir"` or `--base-model="./completed-model"`; add `--gradio` for a web UI, or pipe a prompt file (`cat prompt.txt | axolotl inference … --prompter=None`). Merge LoRA with `axolotl merge-lora` (merged model lands in `{output_dir}/merged`) — use this rather than a hand-written script, because Axolotl expands embeddings when the tokenizer has more tokens than the model, and hand-merging then hits size mismatches. Tokenization mismatch between training and inference is a common failure: decode tokens before model input and compare token IDs against training; set `special_tokens` in YAML to pin them.

## Custom integrations

Source: docs.axolotl.ai/docs/custom_integrations.html — details in the detail file.

Enable via `plugins: [axolotl.integrations.<name>.<Plugin>]`; any installed package works (editable install if editing Axolotl; check spelling if one fails to load). In the scrape: Cut Cross Entropy (VRAM; pinned `cut-cross-entropy[transformers] @ git+https://github.com/axolotl-ai-cloud/ml-cross-entropy.git@8a1a0ec`), Diffusion LM (LLaDA-style; `:complete N`/`:mask R` at inference), Grokfast, EvolKit logprobs, LLMCompressor sparse fine-tuning (`llmcompressor>=0.5.1`; does not sparsify itself; `save_compressed: true` ≈40% less disk, vLLM-compatible), lm-evaluation-harness, Liger, Spectrum (freeze low-SNR layers), DenseMixer. Write your own against `axolotl.integrations.BasePlugin`; `cut_cross_entropy` is the minimal example.

## Troubleshooting quick hits

Source: docs.axolotl.ai/docs/faq.html, debugging.html — full FAQ/VSCode setup in the detail file.

- Trainer stalls for minutes: GPU communication (see NCCL above) or out of system RAM.
- DeepSpeed `exitcode: -7`: `pip install -U deepspeed`. `No module named 'mpi4py'` on one GPU: remove the `deepspeed:` section/flag. `'DummyOptim' object has no attribute 'step'` has no answer in the scrape.
- Stuck saving preprocessed datasets: try `CUDA_VISIBLE_DEVICES=0`; on RunPod it is usually the pod — start a new one.
- Merge/load size mismatch: vocab size — use `axolotl merge-lora`; set `shrink_embeddings: true` only if the model has more tokens than the tokenizer.
- No pad token: set `special_tokens.pad_token` (same as `eos_token` if unsure).
- vLLM broken: scrape recommends torch 2.6.0 / Docker tag `main-py3.11-cu124-2.6.0`. FlashAttention 2.8.0 undefined symbol on CUDA 12.4: use CUDA 12.6 or FA2 2.7.4.
- Chat-template errors: jinja `UndefinedError` on `content`/`role` means `message_property_mappings` lacks that property; empty-template/boundary errors mean an empty turn, a wrong `eos_token` for the template, or a template without per-turn boundaries; `tokenizer_default` with a null tokenizer template needs a template added or a fallback chosen. EOT token encoded as multiple tokens: add it under `tokens:` or override via `added_tokens_overrides:`. `train_on_eos`/`train_on_eot` conflict: align them or remove EOS from `eot_tokens:`.
- `CAS service error` on data processing: `export HF_HUB_DISABLE_XET=1`.
- Inductor `NoValidChoicesError`: add `flex_attn_compile_kwargs: {dynamic: false, mode: max-autotune-no-cudagraphs}`.
- `Backward pass should have cleared tracker of all tensors`: try `offload_activations: legacy` (config name `activation_offloading`).
- Tool-call JSON parse error: check the dataset's `tool_calls` arguments.
- Memory figures differ from nvidia-smi because Axolotl reads them via torch APIs.
- Calling Axolotl from Python: see `src/axolotl/cli/main.py`.

Debugging: latest main, one process (`dataset_num_proc: 1`, one GPU), small dataset (`shards: 20`; packing off) and model (TinyLlama-1.1B), `max_steps: 1`, clear caches. VSCode: editable install (`pip3 install --no-build-isolation -e '.[flash-attn,deepspeed]'`), `accelerate.commands.launch -m axolotl.cli.train` with overrides and temp `HF_HOME`; full `launch.json` is in the detail file.

## Detail Files

- `references/other-config-reference.md` — config fields for RL/TRL/vLLM, quantization, datasets, preprocessing, precision, packing, attention. Open with `muse.read` for an exact field/default.
- `references/other-config-distributed-model.md` — config fields for DeepSpeed/FSDP, scheduling, model/tokenizer, LoRA/PEFT, optimizer, logging, Ray, image. Open with `muse.read` likewise.
- `references/other-advanced-training.md` — multimodal, reward, RLHF, multi-node, Ray, sequence-parallelism, integrations, with examples. Open with `muse.read` when configuring one.
- `references/other-troubleshooting.md` — FAQ by exact error, NCCL, multipack, batch arithmetic, VSCode/Docker debugging. Open with `muse.read` when debugging.

# Axolotl — Advanced Training (detail)

Multimodal, reward modelling, RLHF, multi-node, Ray Train, sequence parallelism, and custom integrations, from docs.axolotl.ai. Open with `muse.read` when configuring one of these; `other.md` has the summary. Where the source scrape lost a list or example body, that is said plainly — check the linked page for the missing piece. Version pins are as scraped and may be stale.

## Multimodal / Vision Language Models (beta)

Source: https://docs.axolotl.ai/docs/multimodal.html

Support is limited, without full feature parity. Supported: Mllama, Llama4, Pixtral, Llava-1.5, Mistral-Small-3.1, Magistral-Small-2509, Voxtral, Gemma3 (see below). Some chat templates were extended for broader dataset types without breaking existing configs. Samples are not truncated or dropped by `sequence_len`, because each architecture processes non-text tokens differently.

```yaml
processor_type: AutoProcessor
skip_prepare_dataset: true
remove_unused_columns: false  # columns are needed for image embeddings
sample_packing: false         # not supported with multimodal
datasets:
  - path: HuggingFaceH4/llava-instruct-mix-vsft
    type: chat_template
    split: train[:1%]
# Optional LoRA: train only the language model, freeze vision tower
# load_in_8bit: true
adapter: lora
lora_target_modules: 'model.language_model.layers.[\d]+.(mlp|cross_attn|self_attn).(up|down|gate|q|k|v|o)_proj'
# Optional image resizing
image_size: 512
image_resize_algorithm: bilinear
```

Per-model `base_model` / `chat_template` pairs given: `meta-llama/Llama-3.2-11B-Vision-Instruct` / `llama3_2_vision`; `meta-llama/Llama-4-Scout-17B-16E-Instruct` / `llama4`; `mistralai/Pixtral-12B-2409` / `pixtral`. Full configs are in the examples folder.

Extra installs and notes by model (the scrape does not label every note with its model, so match by the package):

- Mistral-Small-3.1 and Magistral-Small-2509: `pip install 'mistral-common[opencv]==1.8.5'`.
- Voxtral: `pip3 install librosa==0.11.0 'mistral_common[audio]==1.8.3'`.
- Gemma3-1B is text-only; train it as a regular text model. Multimodal Gemma3 4B/12B/27B: initial loss and grad norm are very high, suspected to come from the Conv in the vision layers (their config block was lost in the scrape).
- One architecture needs `pip3 install timm==1.0.17`; another `pip3 install num2words==0.5.14`; another `pip3 uninstall -y causal-conv1d`.

Datasets use an extended chat-template format similar to OpenAI's message format, with backwards compatibility for older forms. Content entries use `"type": "image"`, `"type": "audio"` (may need `librosa==0.11.0`; audio is not well tested), or `"type": "video"`, each with additional loading keys alongside `type` — the key lists and the example dataset were lost in the scrape. If PIL cannot retrieve a file at a URL, check for a typo or a server blocking the request. Text and text+image datasets can mix on newer VLM architectures, not LLaVA/Pixtral.

## Reward modelling

Source: https://docs.axolotl.ai/docs/reward_modelling.html

Trains a model to predict reward/value, using the TRL-supported techniques. Outcome reward models use preference annotations for a whole interaction; `center_rewards_coefficient` (recommended 0.01 in the config reference) encourages mean-zero outputs for stability. Bradley-Terry chat templates expect single-turn `{"system": "...", "input": "...", "chosen": "...", "rejected": "..."}` (`system` optional):

```yaml
base_model: google/gemma-2-2b
model_type: AutoModelForSequenceClassification
num_labels: 1
tokenizer_type: AutoTokenizer
reward_model: true
chat_template: gemma
datasets:
  - path: argilla/distilabel-intel-orca-dpo-pairs
    type: bradley_terry.chat_template
val_set_size: 0.1
eval_steps: 100
```

Process reward models (PRM) use per-step preference annotations, e.g. over a reasoning trace:

```yaml
base_model: Qwen/Qwen2.5-3B
model_type: AutoModelForTokenClassification
num_labels: 2
process_reward_model: true
datasets:
  - path: trl-lib/math_shepherd
    type: stepwise_supervised
    split: train
val_set_size: 0.1
eval_steps: 100
```

## RLHF (beta)

Source: https://docs.axolotl.ai/docs/rlhf.html

Beta; many features are not fully implemented. Implementations wrap TRL. Each method's dataset loading and prompt formats live in `src/axolotl/prompt_strategies/{method}`, and the config `type:` is `{method}.{function_name}`. DPO types include `chatml.argilla`, `chatml.argilla_chat`, `chatml.icr`, `chatml.intel`, `chatml.prompt_pairs`, `chatml.ultra`:

```yaml
rl: dpo
datasets:
  - path: Intel/orca_dpo_pairs
    split: train
    type: chatml.intel
  - path: argilla/ultrafeedback-binarized-preferences
    split: train
    type: chatml
```

Dataset JSON shapes seen: `{"system", "instruction", "chosen_response", "rejected_response"}`; chat-message pairs `{"chosen": [{"role": "user", "content": "..."}, {"role": "assistant", "content": "..."}], "rejected": [...]}`; and `{"system", "input", "chosen", "rejected"}`. Custom types use a simple JSON input with customizable fields. IPO is DPO with a different loss, so all DPO formats work for IPO (paper: arxiv.org/abs/2403.07691). ORPO and KTO have their own supported types in the same prompt-strategies tree; KTO also supports custom field mapping. SimPO uses TRL's CPOTrainer with a different loss and the DPO dataset format.

GRPO uses vLLM to speed up trajectory generation; install it as an extra (`pip install axolotl[vllm]`). In the docs' 4-GPU example, 2 GPUs train and 2 serve vLLM, and the vLLM instance must use the last N GPUs (`CUDA_VISIBLE_DEVICES=2,3`), not the first N, because of TRL's implementation. GRPO needs local custom reward functions and transformations (the example loads OpenAI GSM8K with a random reward; see TRL's GRPO docs for more). All GRPO options are under `trl:` in the config reference. DAPO/Dr. GRPO propose an alternative GRPO loss for longer responses.

TRL auto-unwraps PEFT models for methods needing a reference model: reference log-probabilities come from disabling adapters, so no second model is loaded. This is on by default; the config to turn it off was lost in the scrape.

## Multi-node

Source: https://docs.axolotl.ai/docs/multi-node.html

Three routes: Accelerate, Ray Train, torchrun. Every machine needs Axolotl (same commit recommended) and the same config file; the main machine must be reachable by the others.

Accelerate: create `~/.cache/huggingface/accelerate/default_config.yaml` via `accelerate config` or a preset, configure FSDP in the Axolotl YAML, then launch with Accelerate on each machine; processes start once all machines have launched.

```yaml
# accelerate default_config.yaml
compute_environment: LOCAL_MACHINE
debug: false
distributed_type: FSDP
downcast_bf16: 'no'
machine_rank: 0              # 0 on main, increment per machine
main_process_ip: 10.0.0.4    # main machine's IP
main_process_port: 5000
main_training_function: main
mixed_precision: bf16
num_machines: 2
num_processes: 4             # total GPUs (2 machines x 4 GPU = 8)
rdzv_backend: static
same_network: true
tpu_env: []
tpu_use_cluster: false
tpu_use_sudo: false
use_cpu: false
```

```yaml
# Axolotl YAML
fsdp_version: 2
fsdp_config:
  offload_params: true
  state_dict_type: FULL_STATE_DICT
  auto_wrap_policy: TRANSFORMER_BASED_WRAP
  transformer_layer_cls_to_wrap: LlamaDecoderLayer
  reshard_after_forward: true
```

Torchrun is recommended with InfiniBand, to use the full bandwidth. Set the environment (adjust buffer size/socket name to the system), then run on each node, substituting the placeholders:

```bash
export NCCL_IB_DISABLE=0
export NCCL_SOCKET_IFNAME="eth0,en,eth,em,bond"
export NCCL_BUFFSIZE=2097152
axolotl train config.yaml --launcher torchrun -- --nnodes $num_nodes --nproc_per_node $gpu_per_node --rdzv_id $rdzv_id --rdzv_backend c10d --rdzv_endpoint "$head_node_ip:$head_node_port"
```

The launcher-args CLI is the recommended form; direct torchrun is the legacy option.

## Ray Train

Source: https://docs.axolotl.ai/docs/ray-integration.html

Ray replaces Accelerate for orchestration, which suits multi-node because code and dependencies are set up on one node and training launches as if single-node. Prerequisite: a Ray cluster (one head node, which also schedules, plus workers) on the target nodes. `--use-ray` runs training through Ray Train's TorchTrainer. Sanity-check the cluster on the head node (the status command itself was lost in the scrape): output should list all nodes and total CPUs/GPUs, matching the Ray dashboard. Example config: `configs/llama-3/lora-1b-ray.yaml`.

```yaml
use_ray: true
ray_num_workers: 4
resources_per_worker:      # optional
  GPU: 1
# or pin an accelerator type:
# resources_per_worker:
#   accelerator_type:L40S: 0.001
```

```bash
axolotl train examples/llama-3/lora-1b-ray.yml --use-ray
```

Run on the head node; workers are scheduled automatically and progress shows on the Ray dashboard. To use all 8 GPUs of a head + 2×4×L40S cluster, set `ray_num_workers: 8`.

## Sequence parallelism

Source: https://docs.axolotl.ai/docs/sequence_parallelism.html

Splits sequences across GPUs in a ring communication pattern, for long sequences that do not fit on one GPU. `context_parallel_size` must be a divisor (>1) of the GPU count. `heads_k_stride` strides across the key dimension; larger uses more memory but should be faster, and it must evenly divide the model's KV heads. `ring_attn_func` is `varlen_llama3` or `batch_ring` in this page (the config reference also lists `batch_zigzag`/`batch_stripe`), defaulting to `varlen_llama3` with `sample_packing: true`, else `batch_ring`. Requirements and limitations lists were lost in the scrape.

```yaml
base_model: meta-llama/Llama-3-8B-Instruct
sequence_len: 8192
context_parallel_size: 4   # each sequence split into 4 parts, one per GPU
heads_k_stride: 1
ring_attn_func:            # optional, see defaults above
```

The docs' smaller example trains Llama 3 8B at 8K context split into 2 subsequences of 4096 across 2 GPUs. It composes with sample packing. Effective global batch divides by `context_parallel_size`: 8 GPUs without it process 8 batches per step; with `context_parallel_size: 4`, 2 batches; at `micro_batch_size: 2` the global batch falls from 16 to 4.

## Custom integrations

Source: https://docs.axolotl.ai/docs/custom_integrations.html

Integrations live in `src/axolotl/integrations` and are enabled as plugins in the YAML. A plugin can live in any installed package, not only that folder (example: github.com/axolotl-ai-cloud/diff-transformer). If one fails to load, check the editable install (`pip install -e .`) and the spelling of the name. Writing one: subclass the hooks in `axolotl.integrations.BasePlugin`; `src/axolotl/integrations/cut_cross_entropy` is the minimal example.

Cut Cross Entropy (CCE) cuts VRAM in the loss computation (github.com/apple/ml-cross-entropy; Wijmans et al. 2024, arXiv:2411.09009):

```bash
python scripts/cutcrossentropy_install.py | sh
# or the pinned fork:
pip3 uninstall -y cut-cross-entropy && pip3 install "cut-cross-entropy[transformers] @ git+https://github.com/axolotl-ai-cloud/ml-cross-entropy.git@8a1a0ec"
```

```yaml
plugins:
  - axolotl.integrations.cut_cross_entropy.CutCrossEntropyPlugin
```

Diffusion LM (LLaDA-style) trains with random token masking instead of next-token prediction, bidirectional attention, and importance weighting by masking probability. Included with Axolotl; examples `examples/llama-3/diffusion-3.2-1b-pretrain.yaml` and `diffusion-3.2-1b-sft.yaml` (Llama-3.2 1B), or enable it in an existing config with a nested `diffusion:` block (the block's defaults were lost in the scrape). Models supporting 4D attention masks should work. Training samples timestep `t` uniformly from [0, 1], masks with probability `p = (1 - eps) * t + eps`, and computes loss only on masked tokens, optionally importance-weighted. `diffusion.generate_samples: true` logs samples to console and wandb during training. Inference uses the standard CLI with the training config, optionally `--gradio`; prompt prefixes `:complete N` (append N masked tokens, default 64) and `:mask R` (mask ratio R in [0.0, 1.0]) control generation. The plugin adds/modifies several training metrics (list lost in the scrape).

Other integrations named, with their links; their config blocks were lost in the scrape:

- DenseMixer — named only.
- Grokfast — github.com/ironjr/grokfast.
- EvolKit logprobs — example dataset `axolotl-ai-co/evolkit-logprobs-pipeline-75k-v2-sample`.
- LLMCompressor sparse fine-tuning — fine-tunes models already sparsified with Neural Magic's LLMCompressor (it does not sparsify itself), keeping sparsity through training. Needs the llmcompressor extra and `llmcompressor>=0.5.1`. Checkpoints can come from LLMCompressor, Neural Magic's Hugging Face page, or any compatible custom sparse LLM. `save_compressed: true` saves ~40% disk and stays vLLM- and llmcompressor-compatible; recommended. Example: `examples/llama-3/sparse-finetuning.yaml`. Recipes: github.com/vllm-project/llm-compressor.
- lm-evaluation-harness — run evaluation with EleutherAI's harness (github.com/EleutherAI/lm-evaluation-harness).
- Liger Kernel — efficient Triton training kernels (github.com/linkedin/Liger-Kernel); the benefit list was lost in the scrape.
- Spectrum (Hartford, Atkins, Fernandes, Golchinfar) — freezes the bottom fraction of modules by signal-to-noise ratio, after scanning layers and keeping the top n% by SNR (github.com/cognitivecomputations/spectrum).

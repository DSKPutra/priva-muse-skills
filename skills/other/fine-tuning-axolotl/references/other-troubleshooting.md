# Axolotl — Troubleshooting (detail)

FAQ, NCCL, multipack, batch-size arithmetic, and VSCode/Docker debugging, from docs.axolotl.ai. Open with `muse.read` for an exact error string or the debugger configuration; `other.md` has the quick hits. Where the source scrape lost an answer, that is said plainly. Version pins are as scraped and may be stale.

## FAQ

Source: https://docs.axolotl.ai/docs/faq.html

General:

- Trainer stopped, no progress for several minutes: usually GPUs failing to communicate (see NCCL below). A second answer in the scrape, with its question lost, says it usually happens when system RAM runs out.
- `exitcode: -7` with DeepSpeed: `pip install -U deepspeed`.
- `AttributeError: 'DummyOptim' object has no attribute 'step'`: no answer in the scrape.
- `ModuleNotFoundError: No module named 'mpi4py'` on a single GPU: DeepSpeed is configured but should not be; remove the `deepspeed:` section or `--deepspeed` flag.
- Stuck saving preprocessed datasets: usually a GPU issue; set `CUDA_VISIBLE_DEVICES=0`. On RunPod it is usually the pod — start a new one.
- Merge/load adapter size mismatch between checkpoint and model: vocab size. Axolotl expands embeddings when the tokenizer has more tokens than the model, so merge with `axolotl merge-lora`, not a custom script. If the model has more tokens than the tokenizer, embeddings shrink only with `shrink_embeddings: true`.
- Calling Axolotl from custom Python: see `src/axolotl/cli/main.py` for how each command is invoked.
- `fsdp_transformer_layer_cls_to_wrap` value: the transformer layer class name, e.g. `LlamaDecoderLayer` for LlamaForCausalLM; find it in the model's `_no_split_modules` in `modeling_<model_name>.py` in transformers.
- `ValueError: Asking to pad but the tokenizer does not have a padding token`: add one via `special_tokens.pad_token` in YAML (same as `eos_token` if unsure).
- `IterableDataset` error or `KeyError: 'input_ids'` with the preprocess CLI: it does not work with `pretraining_dataset:` or `skip_prepare_dataset: true`; those prepare on demand, so run `axolotl train` directly.
- vLLM not working: the scrape recommends torch 2.6.0, Docker tag `main-py3.11-cu124-2.6.0`.
- FlashAttention 2.8.0 undefined-symbol error on CUDA 12.4: wheel issue; use CUDA 12.6 or downgrade to FA2 2.7.4 (github.com/Dao-AILab/flash-attention/issues/1717).
- Mixing text and text+image datasets for VLM training: yes on newer VLM architectures, not LLaVA/Pixtral.
- `memory/max_*` differs from nvidia-smi: Axolotl reads memory via torch APIs (docs.pytorch.org/docs/stable/notes/cuda.html#cuda-memory-management).
- Data processing `CAS service error`: disable XET with `export HF_HUB_DISABLE_XET=1`.
- `torch._inductor.exc.LoweringException: NoValidChoicesError`: depending on torch version, add to YAML `flex_attn_compile_kwargs: {dynamic: false, mode: max-autotune-no-cudagraphs}`.
- `ValueError: Backward pass should have cleared tracker of all tensors`: edge case in the modern OffloadActivations CUDA-stream context manager; try the naive implementation, `offload_activations: legacy` in YAML (the config reference names this field `activation_offloading`).
- Error parsing `tool_calls` arguments as JSON: string arguments failed to parse to a dict; check the dataset and the error message.

Chat templates:

- `jinja2.exceptions.UndefinedError: 'dict object' has no attribute 'content'` (or `role`, etc.): the property mapping is missing when building the prompt; check `message_property_mappings` covers that attribute.
- Empty template generated for a turn: that turn's content is empty. Content end boundary equal to start boundary is likewise an empty turn.
- Could not find content start/end boundary: set `eos_token` to match the chat template; some templates lack proper per-turn boundaries (e.g. system). Rarely, content equal to `[[dummy_message]]` causes it.
- Content end boundary before start boundary: an edge case that should not occur; file an issue.
- EOS/EOT token incorrectly masked or not masked, or not found in the chat template: the scrape lists two reasons for each but lost them.
- `chat_template choice is tokenizer_default but tokenizer's chat_template is null`: add a chat template in the tokenizer config, or choose another template/fallback.
- EOT token encoding failed: possible tokenizer or unicode-encoding issue; file an issue with the EOT token and tokenizer.
- EOT token encoded as multiple tokens: add it under `tokens:`, or preferably override an unused added token via `added_tokens_overrides:`.
- Conflict between `train_on_eos` and `train_on_eot` (EOS in `eot_tokens` and the two settings differ): one overrides the other; make them the same or remove EOS from `eot_tokens:`.
- No `eot_tokens:` given: default behaviour is unchanged — EOS tokens delimiting turns are masked/unmasked by whether the turn is trainable. Internally `eot_tokens` defaults to `tokenizer.eos_token` and `train_on_eot` to `train_on_eos` (default `turn`).

## NCCL

Source: https://docs.axolotl.ai/docs/nccl.html

NCCL handles multi-GPU collectives (broadcast, all-gather, reduce, all-reduce); configuration is environment-specific, via environment variables. The common failure is a long operation timing out and aborting training:

```text
Watchdog caught collective operation timeout: WorkNCCL(SeqNum=42, OpType=ALLGATHER, Timeout(ms)=1800000) ran for 1806948 milliseconds before timing out.
```

It typically fires after 30 minutes (the default), preceded by below-average power draw at near-100% GPU utilization. NVIDIA recommends disabling PCI access control services (ACS) where available. Forcing cross-GPU traffic over NVLink may help without raising timeouts:

```bash
nvidia-smi nvlink --status
export NCCL_P2P_LEVEL=NVL
```

Other `NCCL_P2P_LEVEL` values exist for non-NVLink setups (table lost in the scrape). Validate transfer speeds with NCCL Tests, e.g. `./build/all_reduce_perf -b 8 -e 128M -f 2 -g 3`, to pinpoint bottlenecks. Extra PyTorch/NCCL logging helps debug timeouts (the variables were lost in the scrape). If the job genuinely needs more time, raise `ddp_timeout` in the Axolotl config past 30 minutes.

## Multipack (sample packing)

Source: https://docs.axolotl.ai/docs/multipack.html

FlashAttention drops the attention mask, so packed sequences are concatenated into one batch and FlashAttention is told where each sequence begins via `cu_seqlens`. Example at 4K context, batch 4, each character 256 tokens, `X` padding: padding to the longest input wastes the `X` positions; packing the same sequences gives a true batch size of 1 with the same effective tokens per step and `cu_seqlens: [[0, 11, 17, 24, 28, 36, 41, 44, 48, 51, 55, 60, 64]]`. Without FlashAttention, packing still works via PyTorch SDPA or native attention with 4D attention masks to prevent cross-attention, at lower packing efficiency because batches cannot be joined into one under the context limit.

## Batch size vs gradient accumulation

Source: https://docs.axolotl.ai/docs/batch_vs_grad.html

Total batch size = `micro_batch_size × gradient_accumulation_steps × GPUs`: 3×2×3 = 18; 2×1×3 = 6. Raising batch size costs memory because activations for every sample in the batch are stored for backpropagation. Gradient accumulation simulates the larger batch over micro-batches, storing only one micro-batch's activations at a time, so memory does not grow with the effective batch; when samples are diverse it does not significantly affect learning. Gradients accumulate across micro-batches and GPUs, then one update applies the average (total gradient divided by total batch size).

## Debugging

Source: https://docs.axolotl.ai/docs/debugging.html

General tips, all baked into the VSCode example below:

- Use the latest Axolotl: the project changes often and bugs are fixed fast; pull main.
- Eliminate concurrency: one process for training and data preprocessing.
- Small dataset: with one, `sample_packing: False` and `eval_sample_packing: False` are often needed to avoid errors. Sharding (`datasets: [{shards: 20}]`) still tokenizes everything but trains on a fraction. A chat-template example dataset: `fozziethebeat/alpaca_messages_2k_test` with `type: chat_template`.
- Small model: `TinyLlama/TinyLlama-1.1B-Chat-v1.0`.
- Minimize iteration time so the training loop finishes fast (the settings list was lost in the scrape; the launch config below shows the overrides used).
- Clear caches: both Axolotl and the HF trainer cache steps.

VSCode: use an editable install from the repo root so code changes take effect:

```bash
pip3 install packaging
pip3 install --no-build-isolation -e '.[flash-attn,deepspeed]'
```

The example `.vscode/launch.json` mimics `cd devtools && CUDA_VISIBLE_DEVICES=0 accelerate launch -m axolotl.cli.train dev_chat_template.yml` (equivalently `python -m accelerate.commands.launch -m axolotl.cli.train devtools/chat_template.yml`):

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug axolotl prompt - chat_template",
            "type": "python",
            "module": "accelerate.commands.launch",
            "request": "launch",
            "args": [
                "-m", "axolotl.cli.train", "dev_chat_template.yml",
                "--dataset_num_proc=1",
                "--max_steps=1",
                "--batch_size=1",
                "--micro_batch_size=1",
                "--val_set_size=0",
                "--sample_packing=False",
                "--eval_sample_packing=False",
                "--dataset_prepared_path=temp_debug/axolotl_outputs/data",
                "--output_dir=temp_debug/axolotl_outputs/model"
            ],
            "console": "integratedTerminal",
            "cwd": "${workspaceFolder}/devtools",
            "justMyCode": true,
            "env": {"CUDA_VISIBLE_DEVICES": "0",
                    "HF_HOME": "${workspaceFolder}/devtools/temp_debug/.hf-cache"},
            "preLaunchTask": "cleanup-for-dataprep"
        }
    ]
}
```

The overrides limit preprocessing to one process, training to one step, and batch sizes to 1, disable validation and packing, and send outputs to a temp folder; `CUDA_VISIBLE_DEVICES=0` pins one GPU and the temp `HF_HOME` is partially deleted by the pre-launch task so data preprocessing reruns from scratch. That task, in `.vscode/tasks.json`, is a composite of two folder-deleting tasks (a composite is required because `preLaunchTask` takes a single task). Skip the deletions when debugging training rather than preprocessing, and put your own config in `devtools/` with `launch.json` pointed at it. For a remote host, use VSCode Remote-SSH.

Docker debugging: clone Axolotl on the host, run the desired official image with the current directory mounted (the exact `docker run` flags, mostly NVIDIA container-toolkit best practices, were lost in the scrape), do the editable install inside the container, then attach VSCode via Dev Containers: Attach to Running Container. The working directory is the repo root and edits reflect on both container and host.

# DeepSpeed — Other

Training and inference overview, configuration, ZeRO, data efficiency,
quantization, and contributing, from deepspeed.ai. Dated benchmark claims
live in the detail files listed at the end.

## What DeepSpeed is

A lightweight wrapper on PyTorch — keep PyTorch code, add a few lines and a
`deepspeed_config` JSON. DeepSpeed manages distributed training, mixed
precision, gradient accumulation, and checkpointing, and adds memory,
communication, and data-efficiency optimizations. No model refactor or
limits on model dimensions (attention heads, hidden size), batch size, or
other training parameters. It is part of Microsoft's AI at Scale initiative
and enabled MT-530B and BLOOM. Named innovations include ZeRO, 3D parallelism, DeepSpeed-MoE, and ZeRO-Infinity.

Launch, switching single-GPU / single-node / multi-node via the hostfile:

```bash
deepspeed --hostfile=<hostfile> <client_entry.py> <client args> \
    --deepspeed --deepspeed_config ds_config.json
```

Homepage news, Jun–Oct 2025: SuperOffload (Oct), a ZenFlow /
ZeRO-offload CPU-core-binding study (Oct), ZenFlow stall-free offloading
(Aug), Arctic Long Sequence Training for multi-million-token sequences
(Jun), DeepNVMe I/O scaling (Jun). Universal Checkpointing: Lian et al.
(2024), arXiv:2406.18820.

## ZeRO and memory

ZeRO (Zero Redundancy Optimizer) partitions model states across
data-parallel processes instead of replicating them: stage 1 partitions
optimizer states, stage 2 adds gradients, stage 3 adds parameters. This is
what lets ZeRO data parallelism train models far beyond plain data
parallelism's memory limit, and combine with model parallelism at a lower
parallel degree and larger batch. Enabling ZeRO-3 Offload on an existing
DeepSpeed model is a couple of config flags; weight sharing or models that
must be partitioned across GPUs/nodes to fit need a few extra lines using
the ZeRO-3 Offload API.

Related memory optimizations:

- **ZeRO-Offload**: offload partitioned optimizer states/gradients (stage
  2) and parameters (stage 3) to CPU, and to NVMe at stage 3, using host
  memory and CPU compute. Gives ZeRO's memory advantage even on one GPU.
- **Activation partitioning**: activations replicated across model-parallel
  GPUs are stored partitioned after forward and allgathered before
  backward; saving scales with the model-parallel degree.
- **Constant buffer optimization (CBO)**: fuse small operands into
  approximately fixed-size buffers for high network/memory throughput at
  constant memory.
- **Contiguous memory optimization (CMO)**: move activation checkpoints
  and parameter gradients to contiguous buffers to prevent fragmentation
  OOMs from interleaved short- and long-lived objects.

## Parallelism

Data, model (tensor slicing, e.g. Megatron-LM — fully compatible), and
pipeline parallelism combine as 3D parallelism, reported scaled past one
trillion parameters. Pipeline parallelism cuts communication volume, which
matters most on limited-bandwidth clusters. A model-parallel framework only
needs to supply an `mpu` with bookkeeping methods:
`get_model_parallel_{rank,group,world_size}` and
`get_data_parallel_{rank,group,world_size}`.

Gradient accumulation averages micro-batch gradients locally and does one
allreduce at the end of the sequence, instead of allreducing every
micro-batch. Backward pass overlaps gradient-averaging communication with
gradient computation. The data loader abstracts data/model parallelism:
supply a PyTorch dataset and DeepSpeed handles batch creation.
Checkpointing is handled uniformly across data/model/mixed-precision/ZeRO
setups.

## Precision, optimizers, schedules

- FP16 in config (`"fp16": {"enabled": true, ...}`); loss scaling is
  internal and configured in the JSON. BF16 and AMP modes also exist; see
  the config detail file for mutual exclusions. The FP16 optimizer merges
  all parameters into one buffer and updates in a single kernel to maximize
  memory bandwidth.
- Any `torch.optim.Optimizer` works, or NVIDIA's Adam. CPU Adam uses AVX-2
  by default; build with `DS_BUILD_AVX512=1` for AVX-512.
- LAMB for large-batch training; advanced hyperparameter tuning and
  large-batch optimizers reduce samples to convergence. Learning-rate
  schedules include a range test and 1Cycle.
- Communication-efficient optimizers 1-bit Adam, 0/1 Adam (adaptive
  variance freezing + 1-bit optimizer-state sync), and 1-bit LAMB, for
  bandwidth-limited clusters.
- Gradient clipping is automatic from the configured max norm, e.g.
  `{"gradient_clipping": 1.0}`.

## Configuration JSON

Full key inventory and optimizer examples:
`~/workspace/custom-skills/distributed-training-deepspeed/references/other-config-json.md`. The rules that bite:

- `train_batch_size = train_micro_batch_size_per_gpu × gradient_accumulation_steps × GPUs`; specify two, DeepSpeed infers the third.
- The scheduler's `step()` runs on every `model_engine.step()`.
- `fp16`, `bf16`, and `amp` cannot be combined with each other; the config
  page also states `bf16` is not ZeRO-compatible (verify against current
  docs, as this may have changed).
- `offload_param` is ZeRO stage 3 only; `offload_optimizer` offloads to CPU
  at stages 1–3 and NVMe at stage 3. `cpu_offload` is deprecated — use
  `offload_optimizer`.
- Monitor backends (TensorBoard, WandB, Comet, CSV) need their packages
  installed; the communication logger's calls are synchronized and can
  slow heavily asynchronous code.

## Profiling and autotuning

Wall-clock breakdown, per-checkpoint forward/backward profiling (with
activation checkpointing), and a flops profiler (time/flops/parameters per
module; configurable in JSON or standalone) are built in. The monitor logs
live metrics to TensorBoard, WandB, Comet, or CSV, plus custom metrics.
`deepspeed.comm.log_summary()` summarizes logged communication operations.

The Autotuner (2021) tunes ZeRO stage, micro-batch size, and other ZeRO
settings from model/system information and heuristics, with no code change:
`"autotuning": {"enabled": true}` is the minimum config.

Activation checkpointing API supports partitioning, CPU checkpointing,
contiguous memory optimization, and layerwise profiling.

## Data efficiency

The Data Efficiency Library (Dec 2022) composes two techniques with minimal
code change, replacing the legacy curriculum-learning feature (still
supported):

- **Curriculum learning**: an offline CPU data analyzer indexes the pool by
  difficulty metrics (sequence length, vocabulary rarity, or custom); a
  curriculum scheduler sets the difficulty threshold from a pacing function
  (linear, rooted, custom); a sampler draws batches at that difficulty.
- **Random layerwise token dropping (random-LTD)**: each middle layer
  processes a randomly chosen subset of tokens, so tokens rarely bypass
  all middle layers and attention dependencies survive. Applies to encoder
  and decoder pretraining and fine-tuning with minimal architecture change.

## Long sequences, MoE, sparse attention

Sparse attention kernels support much longer text/image/sound sequences
than dense attention, including custom sparse structures. For
Mixture-of-Experts training and inference, see the DeepSpeed MoE tutorial
and the 18 Jan 2022 post https://www.deepspeed.ai/2022/01/18/moe-inference.html.
AMD Instinct GPU support, 20 Mar 2022:
https://www.deepspeed.ai/2022/03/20/amd-support.html

## Inference and quantization

DeepSpeed-Inference v2 is **DeepSpeed-FastGen** — use it for best
performance, latest features, and newest model support. The v1 design
(2021): model parallelism to fit large models or cut latency (degree can
differ from training; pipeline parallelism then maximizes throughput),
inference-customized fused Transformer kernels for small batches, and MoQ
quantization. Compatible DeepSpeed/Megatron/HuggingFace Transformer models
need no export or new checkpoint — give the MP degree and checkpoint (or
loaded model); kernel injection uses a predefined policy map, or a custom
one for other architectures. DS-Inference can run independently of training
given all checkpoints. The v1 kernels fuse around each all-reduce boundary
and keep input/output access patterns intact, using shared memory between
layer-norm/GeMM reductions and element-wise operations. Release post,
14 May 2021: https://www.deepspeed.ai/2021/05/14/inference-release.html

**Mixture-of-Quantization (MoQ)** is quantization-aware training with a
schedule: start at FP16/16-bit and gradually reduce bits or the
mixed-precision ratio to the target (e.g. 8-bit) over a quantization
period, optionally slowed per-layer by eigenvalue sensitivity (early BERT
layers are most sensitive). Symmetric and asymmetric quantization are supported (inference kernels use
symmetric, the simpler scheme); stochastic rounding helps at ≤4 bits. Inference kernels read quantized weights and dequantize
on the fly — no specialized hardware and no input quantization. Enabling it
is a JSON schedule; parameters are quantized/dequantized just before the
optimizer update, with no modeling-code change.

## Compression

The compression library has seven components — layer reduction, weight and
activation quantization, and sparse, row, head, and channel pruning —
configured in JSON; see the config detail file.

## Contributing

- `pre-commit install` once (pre-commit ships with DeepSpeed or
  `pip install pre-commit`); hooks run before each commit, or manually with
  `pre-commit run --all-files`. A formatting failure fixes files in place
  and aborts the commit — review, `git add`, commit again.
- Unit tests in `tests/unit/`, model convergence tests in `tests/model/`
  (train DeepSpeedExamples, need four GPUs and downloaded data):
  `pytest --forked tests/unit/` (`pip install pytest` if needed) —
  pytest-forked and `--forked` are required for CUDA distributed tests.
  Model tests: `cd tests/model/ && pytest run_sanity_check.py` (`--forked`
  not needed there).
- Contributions need a Microsoft CLA: https://cla.opensource.microsoft.com.
  Microsoft Open Source Code of Conduct; questions to
  opencode@microsoft.com.

## Detail Files

- `~/workspace/custom-skills/distributed-training-deepspeed/references/other-config-json.md` — full config-JSON key inventory by
  section (batch, optimizer/scheduler with Adam/1-bit Adam/0-1 Adam/1-bit
  LAMB examples, communication, fp16/bf16/amp, ZeRO and offload, profiling,
  checkpointing, sparse attention, data efficiency, monitoring, compression,
  checkpoint keys). Open with `muse.read` when writing or debugging a
  `ds_config.json`.
- `~/workspace/custom-skills/distributed-training-deepspeed/references/other-benchmarks-history.md` — dated benchmark and release
  claims (training scale, ZeRO-3 Offload 2021, Inference/MoQ 2021,
  Azure 2022, Data Efficiency 2022) with hardware and
  numbers. Open with `muse.read` when a specific historical result or its
  setup matters; do not quote these as current performance.

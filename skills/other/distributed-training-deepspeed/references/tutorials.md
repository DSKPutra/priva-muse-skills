# DeepSpeed Tutorials

Reference for the DeepSpeed tutorials at deepspeed.ai. Most source pages are dated November 5, 2025; Installation Details is dated October 28, 2020. Benchmark tables, figures, and tested-model lists are at the source URLs. Speed and memory figures are the tutorials' own claims on their stated (often V100-era) hardware, and version floors such as PyTorch 1.6–1.8 and CUDA 10.x are documented minimums, not current recommendations.

## Core integration pattern

Almost every training tutorial reduces to the same port:

```python
parser = deepspeed.add_config_arguments(parser)   # --deepspeed, --deepspeed_config, --local_rank
model_engine, optimizer, _, lr_scheduler = deepspeed.initialize(
    args=args, model=model, model_parameters=params)  # optionally optimizer=, training_data=, mpu=
loss = model_engine(batch)      # forward, same API as nn.Module
model_engine.backward(loss)     # gradient averaging + FP16 loss scaling handled inside
model_engine.step()             # weight update + LR scheduler step + grad zeroing
```

- `deepspeed.initialize` sets up distributed data parallel / mixed precision and can build the optimizer, dataloader, and LR scheduler from the ds_config JSON. Replace `torch.distributed.init_process_group` with `deepspeed.init_distributed()` (default NCCL backend) or omit it — initialize does it. Remove manual gradient all-reduce, master-gradient updates, FP16 optimizer wrappers (pass unwrapped Adam), and explicit `zero_grad`.
- Features are config, not code: ZeRO, offload, compression, monitoring, autotuning, and most optimizers/schedulers are enabled in the ds_config JSON passed via `--deepspeed_config`.
- Checkpointing: `save_checkpoint` / `load_checkpoint` (identified by directory and tag) save and restore model, optimizer, and scheduler; extra user state rides in the `client_sd` dict and returns from load. **All ranks must call save** — rank-0-only hangs.
- Launching: `deepspeed train.py` uses all local GPUs. Multi-node uses an OpenMPI-style hostfile (`hostname slots=<gpus>` per line, passwordless SSH; default search `/job/hostfile`), `--hostfile`, and subsets via `--num_nodes`, `--num_gpus`, `--include worker-2:0,1`, `--exclude worker-2:0`. Single node: hostname is `localhost`; `CUDA_VISIBLE_DEVICES` also works. No-SSH mode (e.g. Kubernetes): run the launcher on every node, each with a unique node rank and the leader node's address and port; the hostfile is still required for topology. Environment propagation: NCCL/PYTHON vars by default, extras via `.deepspeed_env` (`VAR=VAL` lines, cwd or `~/`; override path with `DS_ENV_FILE`). MPI launch (`mpirun`/AzureML) needs `mpi4py`; DeepSpeed still uses the NCCL backend underneath.
- Install: `pip install deepspeed`; ops JIT-compile on first use. Validate with `ds_report`. Details in the examples/platforms detail file.

Getting Started: https://www.deepspeed.ai/getting-started/

## Choosing a scaling strategy

- **ZeRO first** for most large-model training: memory-efficient data parallelism, no model refactoring, on par with 3D parallelism unless per-GPU batch is forced tiny. Stage 1 partitions optimizer states, stage 2 adds gradients, stage 3 adds parameters. ZeRO-Offload (stage 1/2, optimizer on CPU), ZeRO-Infinity (stage 3, CPU/NVMe offload), ZeRO++ (quantized weights/gradients + hierarchical partitioning, claimed 4× less communication), MixZ++ (ZeRO++ for LoRA), ZenFlow (async selective gradient updates over ZeRO-Offload).
- **3D parallelism** (tensor-slicing + pipeline + data/ZeRO) when thousands of GPUs or low bandwidth make ZeRO inefficient; requires refactoring. GPT-2/GPT-3-like models: start from Megatron-DeepSpeed. Pipeline parallelism alone: `PipelineModule` over a layer sequence, `engine.train_batch()` loop.
- **MoE** for sparse capacity: `deepspeed.moe.layer.MoE(..., ep_size=...)`, PR-MoE and MoS variants for parameter efficiency; dedicated MoE inference path.
- **Long sequence**: Ulysses sequence parallelism (Megatron or HF/ALST), Ulysses-Offload/FPDT for million-token contexts.
- **Communication-bound clusters**: 0/1 Adam first, then 1-bit Adam / 1-bit LAMB; Domino for tensor-parallel communication hiding.
- **Inference**: DeepSpeed-FastGen (Inference v2) for new serving; classic `init_inference` with kernel injection or automatic tensor parallelism for HF models.
- **Efficiency without scale**: Data Efficiency (curriculum learning, random-LTD), progressive layer dropping, LRRT + 1-Cycle for large batches, model compression / MoQ quantization, transformer kernel, sparse attention, autotuning.

## Tutorial index

### Scaling and parallelism
- Training your large model — ZeRO vs 3D parallelism decision guide. https://www.deepspeed.ai/tutorials/large-models-w-deepspeed/
- ZeRO — stages 1–3, ZeRO-Infinity, weight extraction. https://www.deepspeed.ai/tutorials/zero/
- ZeRO-Offload — CPU optimizer offload, claimed 13B on one GPU. https://www.deepspeed.ai/tutorials/zero-offload/
- ZeRO++ — qwZ/hpZ/qgZ communication optimizations. https://www.deepspeed.ai/tutorials/zeropp/
- Mixed Precision ZeRO++ — LoRA frozen-weight quantization. https://www.deepspeed.ai/tutorials/mixed_precision_zeropp/
- ZenFlow — stall-free offload via async gradient updates. https://www.deepspeed.ai/tutorials/zenflow/
- Pipeline Parallelism — PipelineModule, LayerSpec/TiedLayerSpec. https://www.deepspeed.ai/tutorials/pipeline/
- Domino — tensor-parallel communication hiding; tutorial in DeepSpeedExamples. https://www.deepspeed.ai/tutorials/domino/
- Mixture of Experts — MoE layer API, PR-MoE, random token selection. https://www.deepspeed.ai/tutorials/mixture-of-experts/
- MoE for NLG models — Megatron MoE/PR-MoE/MoS hyperparameters. https://www.deepspeed.ai/tutorials/mixture-of-experts-nlg/
- DeepSpeed-Ulysses — Megatron sequence parallelism. https://www.deepspeed.ai/tutorials/ds-sequence/
- Arctic Long Sequence Training — Ulysses for HF Transformers, tiled loss. https://www.deepspeed.ai/tutorials/ulysses-alst-sequence-parallelism/
- Ulysses-Offload — FPDT chunking/offloading for 2M–4M contexts. https://www.deepspeed.ai/tutorials/ulysses-offload/
- DeepNVMe — NVMe tensor I/O via libaio/GDS, `ds_nvme_tune`. https://www.deepspeed.ai/tutorials/deepnvme/

### Optimizers, schedules, data, compression
- 0/1 Adam — adaptive variance freezing + skipped sync rounds; try before 1-bit Adam. https://www.deepspeed.ai/tutorials/zero-one-adam/
- 1-bit Adam — up to 5× less communication; `freeze_step` warmup. https://www.deepspeed.ai/tutorials/onebit-adam/
- 1-bit LAMB — large-batch LAMB with compressed communication. https://www.deepspeed.ai/tutorials/onebit-lamb/
- Learning Rate Range Test — find max LR, feed 1-Cycle bounds. https://www.deepspeed.ai/tutorials/lrrt/
- 1-Cycle Schedule — LR/momentum cycle+decay for large batches. https://www.deepspeed.ai/tutorials/one-cycle/
- Data Efficiency — general curriculum learning + random-LTD (preferred). https://www.deepspeed.ai/tutorials/data-efficiency/
- Curriculum Learning — legacy sequence-length warmup, still supported. https://www.deepspeed.ai/tutorials/curriculum-learning/
- Progressive Layer Dropping — theta 0.5, gamma 0.001. https://www.deepspeed.ai/tutorials/progressive_layer_dropping/
- Model Compression — layer reduction, quantization, pruning, ZeroQuant, XTC. https://www.deepspeed.ai/tutorials/model-compression/
- Mixture-of-Quantization — precision-scheduled QAT with eigenvalue option. https://www.deepspeed.ai/tutorials/MoQ-tutorial/
- DS4Sci_EvoformerAttention — Evoformer kernels for structural biology. https://www.deepspeed.ai/tutorials/ds4sci_evoformerattention/

### Inference and kernels
- Inference — `init_inference`, kernel injection, checkpoint formats; FastGen is v2. https://www.deepspeed.ai/tutorials/inference-tutorial/
- MoE Inference — expert parallelism/slicing, PR-MoE inference. https://www.deepspeed.ai/tutorials/mixture-of-experts-inference/
- Automatic Tensor Parallelism — HF models without injection policies. https://www.deepspeed.ai/tutorials/automatic-tensor-parallelism/
- Transformer Kernel — fused layers + memory checkpoint flags; no sparse attention. https://www.deepspeed.ai/tutorials/transformer_kernel/
- Sparse Attention — block-sparse kernels, custom sparsity patterns. https://www.deepspeed.ai/tutorials/sparse-attention/

### Profiling, monitoring, checkpointing
- Autotuning — search ZeRO stage/micro-batch/ZeRO config, no code changes. https://www.deepspeed.ai/tutorials/autotuning
- Flops Profiler — per-module flops/latency, in-runtime or standalone. https://www.deepspeed.ai/tutorials/flops-profiler/
- PyTorch Profiler — schedules, record_function, memory profiling. https://www.deepspeed.ai/tutorials/pytorch-profiler/
- Monitor — TensorBoard/WandB/Comet/CSV + custom events. https://www.deepspeed.ai/tutorials/monitor/
- Communication Logging — collective timing, straggler effect; synchronized, costs performance. https://www.deepspeed.ai/tutorials/comms-logging/
- Universal Checkpointing — convert ZeRO checkpoints, resume under new parallelism. https://www.deepspeed.ai/tutorials/universal-checkpointing/
- DataStates-LLM — async checkpointing; CUDA-only, tested ZeRO-1 no-offload. https://www.deepspeed.ai/tutorials/datastates-async-checkpointing/

### Examples and platforms
- BERT Pre-training — bert_with_pile (scale/quality) vs bing_bert (strict reproduction). https://www.deepspeed.ai/tutorials/bert-pretraining/
- BingBertSQuAD Fine-tuning — kernel with HF/TF checkpoints, batch-size caps. https://www.deepspeed.ai/tutorials/bert-finetuning/
- Megatron-LM GPT2 — unwrapped Adam, activation checkpointing API. https://www.deepspeed.ai/tutorials/megatron/
- CIFAR-10 — minimal end-to-end port. https://www.deepspeed.ai/tutorials/cifar-10/
- DCGAN — custom optimizers, two engines. https://www.deepspeed.ai/tutorials/gan/
- Installation Details — JIT vs pre-built ops, CUDA/arch matching (2020 page). https://www.deepspeed.ai/tutorials/advanced-install/
- Accelerator Abstraction — `get_accelerator()` hardware-agnostic code. https://www.deepspeed.ai/tutorials/accelerator-abstraction-interface/
- Accelerator Setup Guides — Intel CPU/XPU, Ascend NPU, Gaudi. https://www.deepspeed.ai/tutorials/accelerator-setup-guide/
- Azure — AzureML recommended; VM/VMSS recipes. https://www.deepspeed.ai/tutorials/azure/

## Cross-cutting cautions

- Compressed optimizers (0/1, 1-bit Adam/LAMB): convergence verified only in mixed precision; MPI backend incompatible with pipeline parallelism; frequent checkpoint loading resets compression error and hurts convergence; parameters with constant-zero gradients need a momentum mask supplied every run.
- Transformer kernel and sparse attention are mutually exclusive.
- Communication logging synchronizes collectives; autotuning's throughput metric is internal-timing based and reads higher than end-to-end.
- Legacy curriculum learning is superseded by Data Efficiency; classic DeepSpeed-Inference by FastGen; ZeRO-Offload by ZeRO-Infinity at stage 3; `deepspeed.utils.groups.initialize(ep_size=...)` is deprecated in favor of the MoE layer's `ep_size`.
- ZeRO-3 saved weights: with `stage3_gather_16bit_weights_on_model_save` false, `state_dict` contains no weights — consolidate via the checkpoint/`zero_to_fp32.py` path.

## Detail Files

- `~/workspace/custom-skills/distributed-training-deepspeed/tutorials-parallelism-zero.md` — ZeRO/ZeRO++/MixZ++/ZenFlow configs and claims, pipeline rules, MoE/PR-MoE/MoS hyperparameters, Ulysses/ALST/Ulysses-Offload integration, DeepNVMe handles and tuning. Open with `muse.read` when configuring scaling, MoE, long-sequence, or NVMe offload.
- `~/workspace/custom-skills/distributed-training-deepspeed/tutorials-optimizers-data-compression.md` — 0/1 and 1-bit optimizer parameters and shared warnings, LRRT/1-Cycle configs, Data Efficiency and legacy curriculum workflows, PLD, compression methods, MoQ, DS4Sci. Open with `muse.read` when tuning optimizers/schedules or compressing a model.
- `~/workspace/custom-skills/distributed-training-deepspeed/tutorials-inference-profiling.md` — init_inference and automatic tensor parallelism, transformer-kernel and sparse-attention limits, autotuning, Flops/PyTorch profilers, Monitor, comms logging, universal and DataStates checkpointing. Open with `muse.read` for serving, profiling, or checkpoint work.
- `~/workspace/custom-skills/distributed-training-deepspeed/tutorials-examples-platforms.md` — per-example deltas (BERT, SQuAD, Megatron, CIFAR-10, DCGAN), installation/JIT ops, accelerator abstraction and setup, Azure. Open with `muse.read` when porting an example or setting up a platform.

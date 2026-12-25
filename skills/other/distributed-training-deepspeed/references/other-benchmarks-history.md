# DeepSpeed — dated benchmark and release claims

Historical claims from deepspeed.ai. Treat as period results on period
hardware, not current performance. Dates are the page dates where given.

## Training scale claims (training overview, undated, ZeRO-2 era)

- BERT-large to parity in 44 min on 1024 V100 GPUs (64 DGX-2) and 2.4 h on
  256 GPUs (16 DGX-2).
- GPT-2 1.5B trained 3.75× faster than NVIDIA Megatron on Azure GPUs.
- Up to 13B parameters on a single GPU without model parallelism, vs PyTorch
  DDP running out of memory at 1.4B; up to 200B with 16-way model
  parallelism; ZeRO-2 memory reduction up to 8× vs data parallelism.
- Turing-NLG (17B+) was then state of the art. Pipeline parallelism 2–7×
  faster on low-bandwidth clusters (up to 7× in the feature list); combined
  ZeRO + model parallelism up to 10× for 1.5B–100B+ models.
- 1-bit Adam / 0/1 Adam / 1-bit LAMB: up to 26× less communication, up to
  6.6× throughput for BERT-large pretraining and 2.7× for SQuAD fine-tuning
  on bandwidth-limited clusters, same convergence as Adam/LAMB.
- CPU Adam (AVX): 5.1–6.5× vs torch Adam for 1–10B models with AVX-512.
- ZeRO-Offload: 13B on one V100, 10× larger than prior approaches, >30
  TFLOPs/GPU.
- Sparse attention: order-of-magnitude longer sequences, up to 6× faster
  than dense Transformers at comparable accuracy, 1.5–3× faster than other
  sparse implementations; flexible sparse formats.

## ZeRO-3 Offload release (7 Mar 2021)

https://www.deepspeed.ai/2021/03/07/zero3-offload.html
ZeRO-2 Offload (optimizer states and gradients to CPU) had shipped in
Sep 2020; this release added parameter partitioning and offloading.

- Single GPU: >40B parameters on 32GB V100 + 1.5TB CPU memory, 3× ZeRO-2
  Offload's 13B; 2.3× speedup at 13B vs ZeRO-2 Offload.
- Multi-GPU: 1T model on 256 and 2T on 512 32GB V100s (DGX-2), vs 800/1600
  GPUs for 3D parallelism — 3× fewer GPUs to fit.
- Up to 50 TFLOPs/GPU sustained on 512 V100s (32 DGX-2 nodes), vs 30
  TFLOPs/GPU for PyTorch data parallel at 1.2B (its largest fit). ZeRO-3
  adds ~50% communication vs data parallel at fixed batch; overlap design
  hides nearly all of it.
- Super-linear scaling: aggregate PCIe bandwidth and CPU compute grow with
  GPU/node count, so CPU–GPU transfer and optimizer time fall linearly.

## DeepSpeed Inference (15 Mar 2021) and MoQ (4 May 2021)

https://www.deepspeed.ai/2021/03/15/inference-kernel-optimization.html ·
https://www.deepspeed.ai/2021/05/04/MoQ.html
Superseded for serving by DeepSpeed-FastGen (Inference v2).

- Kernel fusion vs unfused cuBLAS GeMM: 1.5×, 2.9×, 3×, 1.2× across the four
  fusion regions of a Megatron-style Transformer layer.
- Per-GPU inference throughput 2–4× at FP16 for GPT-2, Turing-NLG, GPT-3
  class models; with MoQ quantization 3×/5×/3× (3–5× cost reduction) at no
  latency loss.
- GPU count: 2× fewer for 17B by adapting parallelism; with INT8 MoQ, 4×
  fewer (17B) and 2× fewer (175B).
- Latency (17B): 2.3× vs PyTorch at model-parallel size 4; 1.3×/1.9× with
  4×/2× fewer resources using adapted parallelism + MoQ.
- MoQ accuracy: 8-bit without scheduling lost 1.02 accuracy points on the
  reported GLUE workload; MoQ matched or slightly beat FP16. BERT-large
  SQuAD with eigenvalue MoQ: 90.56 F1, near baseline; a 4-bit target period
  ended at ~6-bit average, 0.3% drop. Comparisons: Q8BERT SQuAD −0.8% F1 at
  8-bit; Q-BERT (grouping size 128) still below baseline.

## Azure hyperscale training (25 Jul 2022)

https://www.deepspeed.ai/2022/07/25/deepspeed-azure.html

- Claims vs other clouds: 2× larger models (2T vs 1T), 2× GPUs (1024 vs
  512), up to 1.8× throughput/GPU (150 vs 81 TFLOPs). Workflow steps cut
  11 → 1 with AzureML recipes; 2 steps on custom Azure VM/VMSS.
- Hardware: NDm A100 v4 — 2× AMD EPYC 7V12 64-core, 1.7TB RAM, 8× A100
  80GB, 4 GPUs per CPU socket, 200 Gb/s HDR InfiniBand per GPU.
- Throughput: >157 TFLOPs/GPU maintained 175B → 2T; 175B peak 204.49
  TFLOPs/GPU (256 GPUs, micro-batch 32, seq 512); 530B peak 171.37
  (1024 GPUs, seq 1024; prior Selene MT-NLG result 126), steady >140 for
  micro-batch >1, no tensor/pipeline parallelism; 1T (128 layers, 160
  heads) peak 165.36 (micro-batch 8, 1024 GPUs), steady state in 3–4
  iterations; 2T (160 layers, 32k hidden, 128 heads) 157 TFLOPs/GPU
  (1024 GPUs, batch 8/GPU, seq 1024).
- FLOPs/GPU formula (Megatron): `96 × B × s × l × h² × (1 + s/6h + V/(16·l·h))`
  with B batch, s sequence length, l layers, h hidden, V vocabulary.
- Setup: AzureML recipes (`aml_submit.py`) easiest; or VMSS up to 600 VMs
  (4800 A100s) plus a small D4s v4 login node, shared NFS, one vnet, SSH.

## Data Efficiency Library (11 Dec 2022)

https://www.deepspeed.ai/2022/12/11/data-efficiency.html

- Curriculum learning alone: 1.5× data/cost saving at baseline quality —
  GPT-3 1.3B best metric = truncation-based sequence length + vocabulary
  rarity; BERT-large best = vocabulary rarity. Indexed on up to 7 difficulty
  metrics. Same-data runs improved quality.
- Random-LTD alone: 1.5–2× data saving on GPT-3/BERT-large pretraining;
  also applied to ViT (ImageNet) and GPT-2 350M (PTB) fine-tuning.
- Composed: 2× data and 2× time saving on GPT-3 1.3B (50% data matched or
  beat 100%-data baseline zero/10-shot) and BERT; best quality at 100% data.
- Papers: "Random-LTD: Random and Layerwise Token Dropping…" and "DeepSpeed
  Data Efficiency: Improving Deep Learning Model Quality and Training
  Efficiency via Efficient Data Sampling and Routing". Earlier sequence
  length warmup: "The Stability-Efficiency Dilemma" (NeurIPS 2022).

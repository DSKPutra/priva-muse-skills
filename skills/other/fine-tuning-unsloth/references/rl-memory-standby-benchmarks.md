# Unsloth RL detail: Standby / memory-efficient RL benchmark experiments

Detail for `llms-full-reinforcement-learning.md`, from the snapshot's Memory Efficient RL page. All figures are Unsloth's own snapshot-era measurements — verify upstream before relying on them. How Standby works and how to enable it are in the main file.

## Why the benchmarks use 2 generations per prompt

Benchmarks use the 2-generations-per-prompt minimum (see the main file), so a quoted maximum context length of 6,144 for Qwen3-32B means 6,144 × 2 generations = 12,288 tokens in flight. Apples-to-apples training-time difference was under 1% (slowdown or speedup, within margin of error), possibly faster under Standby from reduced CUDA-allocator memory pressure; the Standby-vs-not comparison chart was averaged over 3 runs. Experiments also covered Llama-3.1-8B in both LoRA 16-bit and QLoRA 4-bit (chart only in the snapshot, no numbers).

## T4 experiments (Qwen3 4B GRPO, `num_generations = 2`)

Free-Colab-class T4; `vllm_gpu_util` is `gpu_memory_utilization`. Notebook links were Google Drive copies in the snapshot.

| Standby | util | grad-accum | Result | GPU memory |
|---|---|---|---|---|
| True | 0.95 | 2 | 40 steps / 40 min | 14.5 GiB; fits ~32K KV cache with 2-4K chunks, or 16K KV + 16K chunks |
| True | 0.9 | 2 | 32 steps / 40 min | 13.8 GiB; ~28K KV cache with 2-4K chunks, or 15K + 15K |
| False | 0.9 | 2 | loads, cannot train (batch 1 does not fit) | OOM |
| False | 0.8 | 2 | loads, cannot train | OOM |
| False | 0.7 | 2 | trains, 28 steps / 39 min | ~15.1 GiB; slightly longer input OOMs |
| True | 0.7 | 2 | trains, 29 steps / 40 min | 13 GiB peak, mostly 10-11 GB — ~2 GiB (15%) saved at same config, more for longer sequences |

Takeaway as presented: with Standby, `gpu_memory_utilization` can be pushed to 0.95 without starving training; without it, 0.8+ already OOMs on this setup and 0.7 is the ceiling.

## H100 experiment

Qwen2.5-14B-Instruct, NVIDIA H100 80GB PCIe, sequence length 32,768, 8 generations, gradient accumulation 4. Peak CUDA memory (PyTorch memory summary; snapshot notes GPU memory usage equals peak about 90% of the time): Standby 43,042 MiB peak allocated / 47,504 MiB peak reserved vs no-Standby 52,084 MiB / 52,188 MiB — about a 9 GiB peak difference. Snapshot comparison claim: TRL with LoRA could fine-tune only an 8B model at context 1,024 in a similar configuration (32× less) before OOM.

## A100 40GB experiment (earlier)

Qwen2.5-3B-Instruct, 8 generations per sample, 16-bit LoRA: without Standby, GRPO fit 6K sequence lengths; with Standby, 10K and beyond. Snapshot comparison claim: TRL reached only ~1K context at the same batch size.

## Compile-time optimizations and dead ends

- Better `torch.compile` flag selection plus dynamically patching any vLLM version's `gc.collect` handling (inspired by vllm-project/vllm PR #21146) cut compile time from ~2 minutes to under 40 seconds (50%+ reduction).
- `combo_kernels` and `multi_kernel` did not work correctly on vLLM 0.10 with Torch 2.8/2.9 nightly.
- `coordinate_descent_tuning` made kernel autotuning dramatically slower: compile went from under a minute to over 13 minutes for minimal performance gain.
- The LoRA CPU↔GPU communication channel when switching between training and inference mode was removed; custom compile flags made vLLM rollout ~10% faster.

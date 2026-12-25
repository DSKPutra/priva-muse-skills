# Unsloth reinforcement learning: GRPO/GSPO, reward functions, advanced and memory-efficient RL, DPO/ORPO/KTO

Source: pages 20-26 of the former `llms-full.md` dump (upstream docs.unsloth.ai snapshot): the RL guide, GRPO reasoning tutorial, advanced RL documentation, memory-efficient RL (Standby), reward hacking, GSPO, and DPO/ORPO/KTO. Model names, notebook links, defaults and performance claims are as of that snapshot — verify upstream before relying on them. Notebook catalogs, tutorial code, batch-flow examples, benchmark tables and full config/code examples are in the detail files at the end.

## Concepts: RL, RLHF, PPO, GRPO, RLVR

RL: an agent takes actions in an environment and receives rewards or penalties; training raises the probability of good outcomes and lowers that of bad ones. For an LLM the action is the generated text and the state is the prompt — e.g. for "What is 2 + 2?", answering a number beats "C", 3 beats 8, and 4 is correct, which already sketches a reward function.

- **RLHF** (popularized by OpenAI): outputs are rated by humans (ChatGPT thumbs up/down) and the model is trained toward the preferred ones.
- **PPO** (Proximal Policy Optimization), the RLHF workhorse, runs three systems — generating policy (model being trained), reference policy (original model), value model (average-reward estimator) — plus a reward model scoring outputs. Its clip term `clip(..., 1-e, 1+e)` stops overly large updates, and a KL term with beta > 0 keeps the policy near the reference.
- **GRPO** (Group Relative Policy Optimization, DeepSeek's R1 method) removes both extra models: the value model is replaced by statistics over a group of sampled completions for the same prompt, and the reward model by a custom reward function. For each prompt, sample several completions (e.g. 4 answers to 2+2: 4, 3, D, C), score each, and z-score-standardize rewards within the group — `(reward - mean) / std` — to get advantages. That is the "group relative" trick, and it is why GRPO needs at least 2 generations per prompt (with 1, std = 0 and the advantage is undefined).
- **RLVR** (RL with Verifiable Rewards): reward from tasks with checkable answers — maths, code that executes correctly. Verifiable functions are hard to design, so most examples are math/code, but the same reasoning training applies to email automation, database retrieval, law, medicine. Design a rubric of many small verifiable rewards, not one all-consuming score (the approach OpenAI productized as reinforcement fine-tuning, RFT).

"Luck/patience is all you need": GRPO needs only questions and a reward function/verifier. Across rollouts a weak model eventually emits the right answer by chance; RL then makes good answers more likely and actively prunes bad ones, so it is far faster than waiting. Hard limit: if the probability of a correct answer is always 0, RL never works — start from an instruction-fine-tuned model that can already partially follow instructions. This is converting a standard model into a reasoning model, not fine-tuning DeepSeek-R1 distills or training on distilled R1 data.

## What Unsloth offers (snapshot claims)

- GRPO with QLoRA and LoRA, not only full fine-tuning; vision/multimodal RL supported.
- 5GB VRAM minimum for a reasoning model of ≤1.5B parameters; with 15GB, models up to ~17B (Llama 3.1 8B, Phi-4 14B, Mistral 7B, Qwen2.5 7B). The earlier "aha moment" with Qwen2.5 3B needed 2×A100 (160GB); Unsloth claims the same on one 5GB GPU. A Phi-4 run showed thinking tokens and a correct answer after only 100 GRPO steps.
- Rule of thumb for QLoRA 4-bit GRPO: model parameters ≈ GB of VRAM needed (safe side; less can work), more for longer context. LoRA 16-bit uses at minimum ~4× more.
- Built-in training-loss and per-reward-function logging, no external tracker required.
- Notebooks (gpt-oss-20b and Qwen3-VL/Gemma 3 vision GSPO, advanced Qwen3 4B and Llama 3.2 3B, DeepSeek-R1-0528-Qwen3-8B, Phi-4, Mistral, Qwen2.5, Llama 3.1) are catalogued in the tutorial detail file. Prefer the Advanced notebooks if the model is not learning — better reward function, results sooner.

## Training with GRPO: workflow and tips

Per question-answer pair the model generates multiple responses (8 is typical; 16 possible), each is scored by the reward functions, and weights update every step: 300 rows = 300 steps per epoch. Dataset: at least question and answer columns, answer without revealed reasoning; ≥500 rows for optimal results (10 can work); GSM8K is the standard example. A base model needs a chat template first. The tutorial forces `<reasoning>…</reasoning><answer>…</answer>` via system prompt — code in the tutorial detail file.

- Wait at least ~300 steps for reward to rise; decent results may take 12 hours or 1,000+ steps depending on model, data and reward function (the tutorial's 300 steps ≈ 30 min is the small-notebook end). Stopping anytime is fine; continuous training in the background works; data can be reused across epochs.
- Use a model of at least 1.5B parameters or thinking tokens may not emerge.
- No reasoning in output: too few steps, or a broken reward function/verifier. Also, the first inference example shows no reasoning until you save the trained LoRA (`model.save_lora("grpo_saved_lora")`) and reload it; longer sequence length and more training improve correctness.
- Local GRPO errors: `pip install diffusers` as well, and use the latest vLLM.
- Saving: merged 16-bit (`save_pretrained_merged(..., save_method="merged_16bit")`), push merged to Hugging Face Hub, or GGUF (`q4_k_m`/`q8_0`/`q5_k_m`) for llama.cpp/Ollama — code in the tutorial detail file.
- Beginner route: pre-made Colab notebooks (Runtime > Run all; free 16GB GPUs train up to ~16B by the params≈VRAM rule), preselected settings left alone. Local: `pip install unsloth` on Linux after checking requirements, or the Windows install guide. Read the fine-tuning guide first.

Key `GRPOConfig` fields: `use_vllm` (fast inference), `learning_rate`, `num_generations` (completions per prompt), `max_steps`. Newer GRPO variants are config switches: `epsilon=0.2`, `epsilon_high=0.28` (one-sided, DAPO), `delta=1.5` (two-sided), `loss_type` in `"grpo" | "dr_grpo" | "dapo" | "bnpo"`. Two snapshot inconsistencies to resolve in favour of the advanced page: GSPO is enabled by `importance_sampling_level="sequence"`, not `loss_type='gspo'` as one hint block claims; and `mask_truncated_completions=True` in the hint blocks is overridden by the advanced page's warning to leave it off (KL NaN risk, below).

## Reward functions and verifiers

A verifier only checks correctness (right/wrong, or executes code to validate it); a reward function converts checks and other criteria into a numeric score (+3 correct, -1 too long, etc.). They are used together and often conflated. GRPO maximizes reward rather than next-token probability, which is the difference from ordinary fine-tuning. There is no single correct design, but poorly crafted rewards degrade the model. Rewards can be predefined, or drafted by an LLM fed sample generations (e.g. "sounds too robotic → -3"). Worked arithmetic and email-automation reward sets are in the tutorial detail file.

- GSM8K reward set (by @willccbb, used in the basic notebooks): `correctness_reward_func` (exact label match), `int_reward_func` (integer-only answers), `soft_format_reward_func` (structure, minor newline mismatches allowed), `strict_format_reward_func` (exact structure incl. newlines), `xmlcount_reward_func` (exactly one of each XML tag).
- Unsloth's advanced notebooks use a custom proximity-based reward: answers closer to correct score more (9 beats 3 when the answer is 10), outliers are penalized. Combined with pre-fine-tuning so GRPO does not just learn formatting, regex-based evaluation matching, and custom templates (e.g. `<start_working_out>…</end_working_out>` instead of generic `think`).

## Advanced GRPO parameters

Training:

- `beta` (default 0.0): KL coefficient. 0.0 loads no reference model (less memory, faster); higher constrains the policy toward the reference.
- `num_iterations` (default 1): PPO epochs per batch (μ); replays data within each gradient-accumulation step (2 = two forward passes per accumulation step).
- `epsilon` (default 0.2): clipping for token-level log-prob ratios (snapshot gives the typical ratio range as ≈ [-1.2, 1.2] at the default). `epsilon_high` (optional, defaults to `epsilon`): upper bound; DAPO recommends 0.28. `delta` (optional): upper clipping bound enabling two-sided GRPO; recommended > 1 + ε (INTELLECT-2).
- `importance_sampling_level` (`"token"` default | `"sequence"`): per-token ratios, or averaged to one sequence-level ratio — GSPO; more stable for sequence-level rewards.
- `reward_weights` (optional list): one weight per reward function; `None` = all 1.0.
- `scale_rewards` (default `"group"`): `"group"`/`True` scales by std within each group; `"batch"` by std across the batch (PPO-Lite); `"none"`/`False` no scaling — Dr. GRPO's recommendation, avoiding difficulty bias from std scaling.
- `loss_type` (default `"dapo"`): `"grpo"` normalizes by sequence length (length bias, not recommended); `"dr_grpo"` by a global constant ≈ `max_completion_length`; `"dapo"` by active tokens in the global accumulated batch; `"bnpo"` by active tokens in the local batch only (varies with local batch size; equals GRPO when `per_device_train_batch_size == 1`). Dr. GRPO and DAPO both remove length bias.
- `mask_truncated_completions` (default False): DAPO recommends excluding truncated completions, but the snapshot warns of a KL bug — if many completions truncate, the whole completion mask can zero out, `n_mask_per_reward = 0`, KL becomes NaN — so leave it disabled. Code and source link in the batch detail file.
- `vllm_importance_sampling_correction` (default True): truncated importance sampling (TIS) correcting off-policy drift when vLLM/fast-inference generation differs from the training backend; auto-set True with vLLM/fast_inference, else False. `vllm_importance_sampling_cap` (default 2.0): truncation bound C on the ratio.

Generation: `temperature` default 1.0 — keep it high for completion diversity, which learning needs. `top_p` default 1.0 (range (0, 1]); `top_k` optional, `None` disables; `min_p` 0.0-1.0, typical 0.01-0.2; `repetition_penalty` default 1.0 (>1 discourages repeats, <1 encourages). `steps_per_generation` defaults to `gradient_accumulation_steps` and is mutually exclusive with `generation_batch_size`; the snapshot advises editing `per_device_train_batch_size` and gradient accumulation instead of wrestling with it.

Batching formulas (`train_batch_size` = samples per process per step, defaulting up to `num_generations` if set lower; `num_processes` = GPUs/workers):

```
effective_batch_size = steps_per_generation * num_processes * train_batch_size
optimizer_steps_per_generation = steps_per_generation / gradient_accumulation_steps
unique_prompts = effective_batch_size / num_generations   # must be > 2
```

A new batch is generated every `steps_per_generation` microbatch steps; backpropagation/optimizer updates follow `gradient_accumulation_steps` (alias `gradient_accumulation`). Four worked batch-flow examples are in the batch detail file.

## Memory: vLLM sharing, GRPO overhead, Standby

vLLM fast inference (`pip install unsloth vllm`, then `FastLanguageModel.from_pretrained(..., fast_inference=True)` and `model.fast_generate([...])`) allows simultaneous fine-tuning and inference. Snapshot throughput: ~4,000 tokens/s on 1×A100 40GB with dynamic-4bit Llama 3.2 3B Instruct; ~300 tokens/s on a 16GB Tesla T4. Unsloth shares the GPU memory space with vLLM instead of duplicating weights, saving ~5GB (Llama 3.1 8B) or ~3GB (Llama 3.2 3B) — e.g. Llama 3.3 70B (40GB of weights) fine-tunes with vLLM under 48GB instead of ≥80GB.

Why standard GRPO explodes: at 20K context with 8 generations, two logits tensors cost 2 × 2 bytes × 8 × 20K × 128,256 vocab = 78.3GB. Snapshot comparison for Llama 3.1 8B, 20K context, 8 generations — Unsloth 54.3GB total vs standard + Flash Attention 2 at 510.8GB (~90% less): training 42 vs 414GB, GRPO loss 9.8 vs 78.3GB, inference 0 vs 16GB, KV cache 2.5GB both. Mechanisms: memory-efficient linear kernels (8× less GRPO memory, shaving 68.5GB, faster via torch.compile), gradient checkpointing that offloads activations to system RAM asynchronously (~1% slower, shaves 52GB), and the shared vLLM weight space (shaves 16GB). KV cache math: Llama 3.1 8B, 32 layers, K and V 1024 each → 2 × 2 bytes × 32 × 20K × 1024 = 2.5GB per batch (20GB at vLLM batch 8).

RL normally keeps inference (weights + KV cache) and training (weights + activations, gradients, optimizer states) resident at once, forcing a ~50/50 split. Unsloth already shares weights; **Standby** goes further: inference and training alternate, so the non-weight space can be reused. It is Unsloth's variant of vLLM sleep mode (level 1 copies weights to CPU and deletes KV cache; level 2 deletes both) adapted to shared weights — delete the KV cache, keep the weights. Enable before any Unsloth import, and set `gpu_memory_utilization` to 0.90-0.95 (not 1.0; small tensors need room) instead of tuning it (previously tuned anywhere from 0.30 to 0.95):

```python
import os
os.environ["UNSLOTH_VLLM_STANDBY"] = "1"

from unsloth import FastLanguageModel
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name = "unsloth/Qwen3-8B-Base",
    max_seq_length = 2048, # Can increase for longer reasoning traces
    load_in_4bit = False, # False for LoRA 16bit
    fast_inference = True,
    max_lora_rank = 32, # Larger rank = smarter, but slower
    gpu_memory_utilization = 0.95,
)
```

Snapshot claims: Unsloth already cut RL VRAM 50-90% vs FA2 setups before Standby; with it, 1.2-1.7× longer contexts at no extra memory and <1% training-time change (Qwen3-32B LoRA 16-bit 6,144 vs 3,600 context on H100 80GB; Llama-3.1-8B QLoRA 47,500 vs 42,000), ~10% faster RL runs, 2× faster compile at load. Experiment tables (T4/H100/A100) and compile-flag notes are in the benchmarks detail file.

## Reward hacking

Reward hacking: the algorithm exploits the reward without doing the task — e.g. modifying unit tests to pass coding challenges (more examples at en.wikipedia.org/wiki/Reward_hacking). The snapshot's gpt-oss RL notebook counters it in code generation (genuinely optimized matmul kernels after countermeasures). Failure modes and counters:

- **Laziness**: calling NumPy/Torch optimized CUDA kernels instead of writing code → inspect generated code for non-standard-library imports.
- **Caching/cheating**: caching results, or reading the true output from Python globals → wipe the cache with a large fake matrix; benchmark with multiple loops and turns.
- **Cheating the harness**: editing the timing function to report 0 → restrict `locals`/`globals`, run via `exec` saving output to an empty dict, disallow global access with `types.FunctionType(f.__code__, {})`.

## GSPO

GSPO (Group Sequence Policy Optimization, Qwen/Alibaba, arXiv 2507.18071) fixes a GRPO mismatch: advantages are sequence-level, but GRPO applies importance weights per token. GSPO instead combines each sequence's token log-prob ratios into a single sequence ratio (the advanced page describes this as averaging; the GSPO page as summing the log ratios and exponentiating), which is then scaled by the advantage. Enable with `importance_sampling_level = "sequence"` in `GRPOConfig` — nothing else changes. Its example config uses much smaller epsilons (3e-4 / 4e-4) than token-level GRPO; full config in the GSPO/DPO detail file. Snapshot GSPO notebooks: gpt-oss-20b, Qwen2.5-VL.

## DPO, ORPO, KTO, SimPO

Preference/reward-model methods DPO (Direct Preference Optimization), ORPO (Odds Ratio Preference Optimization), PPO, KTO and SimPO all work with Unsloth; notebooks for ORPO (Llama 3 8B), DPO Zephyr (7B), KTO and SimPO are linked in the GSPO/DPO detail file, along with the full DPO example. Its shape: call `PatchDPOTrainer()` first, load a 4-bit SFT model, add LoRA (`r=64`, `lora_alpha=64`, all linear target modules, `use_gradient_checkpointing="unsloth"`), then TRL `DPOTrainer` with `ref_model=None`, `beta=0.1`, batch 4 × accumulation 8, 3 epochs, `max_length=1024`, `max_prompt_length=512`. Hugging Face's TRL SFT and DPO docs also document Unsloth acceleration.

## Detail Files

- `~/workspace/custom-skills/fine-tuning-unsloth/references/rl-grpo-tutorial-detail.md` — deduplicated GRPO notebook catalog, GSM8K data-preparation code, arithmetic/email reward examples, saving code (merged/Hub/GGUF), further reading and video links. Open with `muse.read` when setting up a GRPO run or designing reward functions.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/rl-advanced-batch-detail.md` — four worked GRPO batch-flow examples and the `mask_truncated_completions` KL-NaN code/source. Open with `muse.read` when sizing batches or debugging truncated completions.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/rl-memory-standby-benchmarks.md` — Standby experiment tables (T4 Qwen3 4B, H100 Qwen2.5-14B, A100 Qwen2.5-3B), the 2-generations minimum derivation, and torch.compile optimizations/dead ends. Open with `muse.read` when estimating context length or VRAM for RL.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/rl-gspo-dpo-detail.md` — full GSPO `GRPOConfig` example, full DPO training code, and ORPO/DPO/KTO/SimPO notebook links. Open with `muse.read` when configuring GSPO or preference optimization.

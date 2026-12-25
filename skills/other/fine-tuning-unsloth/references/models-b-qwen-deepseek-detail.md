# Qwen3 / Qwen3-2507 / DeepSeek-R1-0528 detail: uploads, quants, GRPO, tutorial index

Detail for `llms-full-models-b.md`, from the docs.unsloth.ai snapshot (pages 43–46). Verify repos and sizes upstream before relying on them.

## Qwen3 uploads (Unsloth Dynamic 2.0, optimal configs)

Dynamic 2.0 GGUF: `unsloth/Qwen3-<size>-GGUF` for 0.6B, 1.7B, 4B, 8B, 14B, 30B-A3B, 32B, 235B-A22B.
128K-context GGUF (YaRN): `Qwen3-<size>-128K-GGUF` for 4B, 8B, 14B, 30B-A3B, 32B, 235B-A22B.
Dynamic 4-bit safetensor (fine-tune/deploy): `Qwen3-0.6B-unsloth-bnb-4bit`, `1.7B`, `4B`, `8B`, `14B` likewise; `Qwen3-30B-A3B-bnb-4bit` (no `unsloth-` infix); `Qwen3-32B-unsloth-bnb-4bit`. No 235B 4-bit listed.

Snapshot inconsistency: the llama.cpp tutorial downloads `Qwen3-14B-GGUF` with `allow_patterns=["*UD-Q4_K_XL*"]` but its run command loads `Qwen3-14B-UD-Q2_K_XL.gguf` — match the filename to the quant actually downloaded.

## Qwen3-2507 GGUFs (Dynamic 2.0)

- 4B: `unsloth/Qwen3-4B-Instruct-2507-GGUF`, `Qwen3-4B-Thinking-2507-GGUF`
- 30B-A3B: `Qwen3-30B-A3B-Thinking-2507-GGUF`; the snapshot's 30B Instruct cell links to an in-page anchor instead of Hugging Face — the repo used in its commands is `unsloth/Qwen3-30B-A3B-Instruct-2507-GGUF`.
- 235B-A22B: `Qwen3-235B-A22B-Instruct-2507-GGUF`, `Qwen3-235B-A22B-Thinking-2507-GGUF`

## Qwen3 GRPO notebook

Advanced GRPO LoRA notebook for Qwen3 (4B): https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Qwen3_\(4B\)-GRPO.ipynb — proximity-based reward (closer answers earn more, e.g. predicting 9 for 10; outliers penalized), Hugging Face Open-R1 math dataset, pre-fine-tuning to bypass GRPO's formatting-learning phase, improved evaluation via regex matching, custom GRPO templates beyond `<think>` (e.g. `<start_working_out></end_working_out>`), enabling reasoning in Qwen3 Base and guiding it to a task. Snapshot notes better evaluations and latest vLLM.

## DeepSeek-R1-0528 quant table (full 671B, `unsloth/DeepSeek-R1-0528-GGUF`)

All uploads, dynamic or not, use Unsloth's calibration dataset (conversational/coding/language). Also `IQ4_NL` (faster on ARM) and `Q4_1` (faster on Apple), plus `unsloth/DeepSeek-R1-0528-BF16` and FP8 `unsloth/DeepSeek-R1-0528`. Distill: `unsloth/DeepSeek-R1-0528-Qwen3-8B-GGUF`.

| MoE bits | Type | Disk | Detail |
|---|---|---|---|
| 1.66 | TQ1_0 | 162 GB | 1.92/1.56 bit |
| 1.78 | IQ1_S | 185 GB | 2.06/1.56 bit |
| 1.93 | IQ1_M | 200 GB | 2.5/2.06/1.56 |
| 2.42 | IQ2_XXS | 216 GB | 2.5/2.06 bit |
| 2.71 | Q2_K_XL | 251 GB | 3.5/2.5 bit |
| 3.12 | IQ3_XXS | 273 GB | 3.5/2.06 bit |
| 3.5 | Q3_K_XL | 296 GB | 4.5/3.5 bit |
| 4.5 | Q4_K_XL | 384 GB | 5.5/4.5 bit |
| 5.5 | Q5_K_XL | 481 GB | 6.5/5.5 bit |

Snapshot inconsistencies: a download comment calls UD-IQ1_S 168 GB vs 185 GB in the table; merging splits for Ollama is described as 3 files while run commands load `...-00001-of-00004.gguf`; one "more versions" link points at the DeepSeek-V3-0324 GGUF repo. Trust the repo listing over these numbers.

Test prompts used in the guides: the Flappy Bird pygame prompt (also used for Gemma/Qwen) and the r/LocalLLaMA heptagon test — 20 numbered balls bouncing with gravity, friction and ball-ball collisions inside a heptagon spinning 360° per 5 seconds, no pygame, only tkinter/math/numpy/dataclasses/typing/sys, single Python file.

## Model tutorials index (snapshot page 45)

Relative paths under docs.unsloth.ai/models/ unless noted: DeepSeek-OCR `../new/deepseek-ocr-how-to-run-and-fine-tune`; Qwen3-VL `qwen3-vl-how-to-run-and-fine-tune`; Vision RL `../new/vision-reinforcement-learning-vlm-rl`; DeepSeek-V3.1 Terminus `deepseek-v3.1-how-to-run-locally`; gpt-oss run `gpt-oss-how-to-run-and-fine-tune`, fine-tune `gpt-oss-how-to-run-and-fine-tune/tutorial-how-to-fine-tune-gpt-oss`; Qwen3-Coder `qwen3-coder-how-to-run-locally`; Magistral 1.2 `tutorials-how-to-fine-tune-and-run-llms/magistral-how-to-run-and-fine-tune`; Gemma 3n `gemma-3-how-to-run-and-fine-tune/gemma-3n-how-to-run-and-fine-tune`; Qwen3-2507 `qwen3-how-to-run-and-fine-tune/qwen3-2507`; DeepSeek-R1-0528, Kimi K2, Devstral 2507, Phi-4 reasoning, Llama 4, DeepSeek-V3-0324, Grok 2, QwQ-32B, DeepSeek-R1 under `tutorials-how-to-fine-tune-and-run-llms/` with the obvious slugs; Blackwell/RTX 50 `../basics/fine-tuning-llms-with-blackwell-rtx-50-series-and-unsloth`; TTS `../basics/text-to-speech-tts-fine-tuning`; Qwen3 `qwen3-how-to-run-and-fine-tune`; Dynamic 2.0 GGUFs `../basics/unsloth-dynamic-2.0-ggufs`; Gemma 3 `gemma-3-how-to-run-and-fine-tune`; RL `../get-started/reinforcement-learning-rl-guide` (+ GRPO tutorial); Llama 3 `../get-started/fine-tuning-llms-guide/tutorial-how-to-finetune-llama-3-and-use-in-ollama`; Vision fine-tuning `../basics/vision-fine-tuning`; Continued pretraining `../basics/continued-pretraining`; blogs: Mistral Small 3.1 (unsloth.ai/blog/mistral-small-3.1), Llama 3.3, Gemma 2, Phi-3.

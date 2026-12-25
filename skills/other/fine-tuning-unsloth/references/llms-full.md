# Unsloth — fine-tuning reference

Curated from the upstream docs.unsloth.ai snapshot installed with this skill on 12 Dec 2026 (78 pages, formerly one 1.07 MB dump). The full page text now lives in the detail files listed at the end; open the one matching the task and search it for the page heading instead of reading it whole. Model names, "latest/new" claims, benchmarks, and version-specific install matrices in that snapshot date quickly — verify them against current upstream docs before relying on them. `llms.md` in this folder is the upstream page index; `llms-txt.md` largely duplicates the same text.

## What Unsloth does

Open-source framework for fine-tuning and reinforcement learning of LLMs locally or on Colab/Kaggle: loading, quantization, training, evaluation, saving/export, and integration with Ollama, llama.cpp, and vLLM. Upstream claims roughly 2x faster training with ~70% less VRAM and no accuracy approximation. It supports full fine-tuning, pretraining/continued pretraining, 4-bit (QLoRA), 8-bit, and 16-bit (LoRA) training; text, vision/multimodal, text-to-speech, and BERT models; and RL including GRPO/GSPO and DPO/ORPO/KTO. Platforms: Linux, Windows (direct, PowerShell, WSL, or Docker), Colab, Kaggle; NVIDIA, AMD, and Intel GPUs.

Fine-tuning customizes behaviour, injects domain knowledge, and optimizes for a task (e.g. sentiment classification, support chatbots in a company style, legal-text analysis). Upstream's position is that fine-tuning can do most of what RAG does and the two combine well — RAG still wins for frequently changing facts.

## Requirements and VRAM

- NVIDIA GPU with CUDA capability 7.0+ (V100, T4, RTX 20/50 series, A100, H100, L40; GTX 1070/1080 work but are slow). Needs `torch`, `xformers`, `bitsandbytes`, and `triton` support; `pip install unsloth` pulls compatible versions. Python 3.13 is supported. Official Docker image: `unsloth/unsloth`.
- Minimum VRAM (absolute floor; context length and batch size push it up — on OOM, first drop batch size to 1–3):

| Params | QLoRA 4-bit | LoRA 16-bit |
|---|---|---|
| 3B | 3.5 GB | 8 GB |
| 7B | 5 GB | 19 GB |
| 8B | 6 GB | 22 GB |
| 9B | 6.5 GB | 24 GB |
| 14B | 8.5 GB | 33 GB |
| 27B | 22 GB | 64 GB |
| 32B | 26 GB | 76 GB |
| 70B | 41 GB | 164 GB |
| 405B | 237 GB | 950 GB |

## Install and update

```bash
pip install unsloth                                  # recommended, Linux/WSL
pip install --upgrade unsloth unsloth_zoo            # standard update
```

Latest main branch, old-version pinning, force-reinstall for dependency trouble, the torch/CUDA-specific extras matrix (dated: torch 2.1–2.5, CUDA 11.8/12.1/12.4), Docker, Windows, AMD, Conda, and Colab routes are in the get-started detail file. In notebooks, prefix pip commands with `!`. Beginners are steered to the pre-made Colab/Kaggle notebooks first.

## Choosing model and method

- Start with a small **instruct** model (e.g. an 8B) and experiment; instruct models take conversational chat templates (ChatML, ShareGPT) and need less data than base models (Alpaca/Vicuna style).
- **QLoRA** (4-bit): ~4x less VRAM, slightly slower and marginally less accurate; the recommended starting point, since Unsloth's dynamic 4-bit quants recover most of the accuracy gap. **LoRA** (16-bit): slightly faster/more accurate, ~4x the VRAM. Also `load_in_8bit = True` and `full_finetuning = True`; only one method flag may be true at a time.
- Model-name suffixes on Hugging Face: `unsloth-bnb-4bit` = Unsloth dynamic 4-bit quant (slightly more VRAM, higher accuracy); plain `bnb-4bit` = standard BitsAndBytes 4-bit; no suffix = original 16/8-bit, sometimes with Unsloth chat-template/tokenizer fixes, so prefer the Unsloth upload when one exists.
- Loading knobs: `max_seq_length = 2048` for testing (raise for long context), `dtype = None` (auto; or `torch.float16`/`torch.bfloat16` on newer GPUs), `load_in_4bit = True` for QLoRA.

## Datasets

- Quality and structure decide the result. Curate question–answer pairs rather than dumping raw documents (code fine-tuning is the exception where raw dumps can work). Bare minimum ~100 rows; over 1,000 preferable; augment small sets with synthetic data or a general Hugging Face dataset. Synthetic generation: seed with at least ~10 real examples, or use Unsloth's synthetic-dataset notebook to parse PDFs/video into QA pairs.
- Formats: **Alpaca** (single-turn instruction/input/output), **ShareGPT** (`conversations` with `from`/`value`, roles `human`/`gpt`), **ChatML/OpenAI** (`messages` with `role`/`content`, roles `user`/`assistant`). Helpers: `standardize_sharegpt` converts ShareGPT to ChatML (call it before training on ShareGPT data), `to_sharegpt` merges multi-column data into one prompt with `output_column_name` naming the target column and `[[...]]` marking optional columns, `conversation_extension` merges random single-turn rows into multi-turn conversations.
- Apply the model's chat template when formatting (`tokenizer.apply_chat_template` / Unsloth chat-template utilities); a mismatched template is a common cause of poor exports. Vision datasets put images in the messages; TTS datasets need audio at the model's expected sample rate (24 kHz for Orpheus).

## LoRA hyperparameters (defaults first)

Keep Unsloth's defaults unless tuning against over/underfitting.

- Rank `r`: 16 or 32 (8 for fast runs, up to 128 for complex tasks; too large overfits). `lora_alpha`: equal to `r`, or `2 * r` to learn more aggressively; keep alpha/rank ≥ 1 (`use_rslora = True` switches scaling to alpha/√r).
- `target_modules`: all major linear layers — `["q_proj", "k_proj", "v_proj", "o_proj", "gate_proj", "up_proj", "down_proj"]`. Dropping modules saves little memory and costs accuracy.
- `lora_dropout = 0` (optimized; raise to ~0.1 only if overfitting), `bias = "none"`, `use_gradient_checkpointing = "unsloth"` (~30% less VRAM, long context), fixed `random_state` (e.g. 3407) for reproducibility.
- Learning rate: start `2e-4` for LoRA/QLoRA SFT (try `1e-4`, `5e-5`, `2e-5`); `5e-6` for RL (GRPO/DPO); lower still for full fine-tuning. Epochs: 1–3; more mostly memorizes. Weight decay 0.01 (up to 0.1), warmup 5–10% of steps, scheduler `linear` or `cosine`.
- Effective batch size = `per_device_train_batch_size * gradient_accumulation_steps`; target ~16 (e.g. 2 × 8). Batch size drives VRAM, accumulation drives step time — to avoid OOM shrink batch and raise accumulation; Unsloth's gradient-accumulation fix makes the combinations equivalent. `max_steps = 60` for smoke tests, then `num_train_epochs` for real runs.
- Training on completions only (masking the prompt) adds accuracy, especially multi-turn: `from unsloth.chat_templates import train_on_responses_only`, with the instruction/response marker strings for the model family (examples for Llama 3/4 and Gemma 2/3/3n are in the fine-tuning detail file).
- Loss around 0.5–1.0 is typically healthy (task-dependent); loss not falling means adjust settings; loss below ~0.2 signals overfitting. Hold out ~20% for testing or evaluate manually; automated eval (e.g. lm-evaluation-harness) may not match your criteria.
- Overfitting fixes: fewer epochs, adjust LR, raise weight decay/dropout, larger effective batch, more/better data, early stopping on eval loss, or halve LoRA alpha at inference (equivalent to averaging base and fine-tuned weights). Underfitting fixes: raise LR or epochs, raise rank/alpha, more domain-relevant data, batch size 1 for more vigorous updates.
- Verify LoRA actually updated with checksums or sum of absolute differences, not `np.allclose` (it misses small LoRA-A changes).

## Canonical training flow

```python
from unsloth import FastLanguageModel, FastModel
import torch
from trl import SFTTrainer, SFTConfig
from datasets import load_dataset

max_seq_length = 2048
dataset = load_dataset("json", data_files={"train": "<url-or-path>"}, split="train")

model, tokenizer = FastModel.from_pretrained(
    model_name="unsloth/<model>-unsloth-bnb-4bit",
    max_seq_length=max_seq_length,
    load_in_4bit=True,        # False = 16-bit LoRA
    load_in_8bit=False,
    load_in_16bit=False,
    full_finetuning=False,
    # token="hf_...",         # gated models only; keep tokens out of files/chat
)

model = FastLanguageModel.get_peft_model(
    model,
    r=16,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                    "gate_proj", "up_proj", "down_proj"],
    lora_alpha=16,
    lora_dropout=0,
    bias="none",
    use_gradient_checkpointing="unsloth",
    random_state=3407,
    max_seq_length=max_seq_length,
    use_rslora=False,
    loftq_config=None,
)

trainer = SFTTrainer(
    model=model,
    train_dataset=dataset,    # already chat-template formatted, with a text column
    tokenizer=tokenizer,
    args=SFTConfig(
        max_seq_length=max_seq_length,
        per_device_train_batch_size=2,
        gradient_accumulation_steps=4,
        warmup_steps=10,
        max_steps=60,         # smoke test; use num_train_epochs=1..3 for real runs
        logging_steps=1,
        output_dir="outputs",
        optim="adamw_8bit",
        seed=3407,
    ),
)
trainer.train()
```

For inference in Unsloth, call `FastLanguageModel.for_inference(model)` first; raise `max_new_tokens` for longer replies.

## Saving and exporting

- LoRA adapter only (small, ~100 MB): `model.save_pretrained("lora_model")` + `tokenizer.save_pretrained("lora_model")`, or `push_to_hub`. Continued training can resume from a saved adapter or a checkpoint.
- Merged model for vLLM/SGLang: `model.save_pretrained_merged("model", tokenizer, save_method="merged_16bit")` (or `push_to_hub_merged`). `save_method="lora"` saves just the adapter; `merged_4bit` is discouraged unless you know you need it (e.g. DPO).
- GGUF for Ollama/llama.cpp/Open WebUI: `model.save_pretrained_gguf("directory", tokenizer, quantization_method="q4_k_m")` (also `q8_0`, `f16`, …) or `push_to_hub_gguf`; Ollama export can auto-create the `Modelfile`.
- If saving to GGUF/16-bit crashes or OOMs, lower `maximum_memory_usage` from its 0.75 default (e.g. 0.5). In Colab, saves default to `.bin` for speed; `safe_serialization=None` forces `.safetensors`.
- Good in Unsloth but poor after export usually means a chat-template/tokenizer mismatch — check the template used in training vs the serving engine.

## Reinforcement learning, vision, TTS, and the rest

RL (GRPO/GSPO, DPO/ORPO/KTO), vision fine-tuning and vision RL, TTS fine-tuning, quantization-aware training, continued pretraining, multi-GPU, DGX Spark/Blackwell specifics, environment flags, and per-model run/fine-tune guides (gpt-oss, Qwen3 family, Gemma 3/3n, DeepSeek family, Llama 4, GLM-4.6, Granite 4.0, Kimi K2, Magistral, Devstral, Phi-4, QwQ-32B, Grok 2, DeepSeek-OCR) are all in the detail files below — each page carries its own recommended sampling settings, chat-template fixes, and llama.cpp/Ollama/vLLM commands, which are model-specific and should not be generalized from memory. GRPO basics to remember: LR ~`5e-6`, reward functions/verifiers are the design work, watch for reward hacking, and memory-efficient RL settings matter more than batch size.

## Troubleshooting pointers

The saving-and-basics detail file's "Troubleshooting & FAQs" page covers: poor quality after export, GGUF/vLLM save crashes and manual GGUF saving, evaluation and early stopping, eval-loop OOM, downloads stuck at 90–95%, `CUDA error: device-side assert triggered`, all labels `-100` (loss stays 0 — check masking/template), uninitialized Gemma3n weights warning, and UTF-8 locale errors. Cite Unsloth per that page when publishing results.

## Detail Files

All under `~/workspace/custom-skills/fine-tuning-unsloth/references/`. Open with `muse.read` only the file matching the task, and search within it for the page heading; these are large verbatim snapshots, not read-whole documents.

- `llms-full-get-started.md` — overview, requirements, fine-tuning-vs-RAG FAQ, notebook and model catalogs, and all installation routes (pip, Docker, Windows, AMD, Conda, Colab). Open for setup, VRAM, or choosing a notebook/model.
- `llms-full-fine-tuning.md` — fine-tuning guide, instruct-vs-base model choice, datasets guide, LoRA hyperparameters guide, and the Llama-3 + Ollama tutorial. Open for dataset formatting, hyperparameters, or a first end-to-end run.
- `llms-full-reinforcement-learning.md` — RL guide, GRPO reasoning tutorial, advanced and memory-efficient RL, reward hacking, GSPO, DPO/ORPO/KTO. Open for any RL training question.
- `llms-full-new-and-vision-rl.md` — DeepSeek-OCR, Docker fine-tuning tutorial, vision RL, gpt-oss RL (+2048 tutorial), Dynamic GGUFs on Aider Polyglot. Open for those specific topics.
- `llms-full-models-a.md` — Qwen3-VL, gpt-oss (run/fine-tune, tutorial, long-context), GLM-4.6, IBM Granite 4.0, DeepSeek-V3.1, Qwen3-Coder. Open for those models' settings and commands.
- `llms-full-models-b.md` — Gemma 3, Gemma 3n, Qwen3, Qwen3-2507, DeepSeek-R1-0528, Magistral. Open for those models' settings and commands.
- `llms-full-models-c.md` — Llama 4, Kimi K2, Grok 2, Devstral, DeepSeek-V3-0324, DeepSeek-R1 and its 1.58-bit Dynamic quants, QwQ-32B, Phi-4 Reasoning. Open for those models' settings and commands.
- `llms-full-saving-and-basics.md` — running/saving (GGUF, Ollama, vLLM, SGLang, LoRA hot-swapping), inference, TTS, Dynamic 2.0 GGUFs, vision fine-tuning, DGX Spark, Blackwell RTX 50, multi-GPU, checkpoints, troubleshooting/FAQs, chat templates, QAT, environment flags, continued pretraining, benchmarks. Open for export/serving, hardware-specific setup, or errors.

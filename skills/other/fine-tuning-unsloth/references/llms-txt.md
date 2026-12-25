# Unsloth — llms.txt reference (curated router)

Snapshot of docs.unsloth.ai installed with this skill on 12 Dec 2026. The original scrape held 136 fragments in scrambled order — whole pages mixed with code fragments split from them (game constants, SSH key steps, `push_to_hub` lines) — and largely duplicated the 78-page `llms-full.md` snapshot. That text now lives once, curated, in `llms-full.md` and the detail files listed at the end. Open the file matching the task and search it for the model or heading; do not read catalogs whole.

Model names, "new/latest/SOTA" claims, benchmarks, quant sizes, notebook links, and version pins (torch/CUDA extras, vLLM nightlies, container toolkit, bitsandbytes/transformers/trl pins in Docker examples) are as of that snapshot and date quickly. Verify them against current upstream docs and Hugging Face before relying on them. Signed GitBook image URLs, screenshots, generated example outputs (Flappy Bird, 2048/ball-game code), and GitBook markup from the scrape were not kept; they carried no instruction not stated in prose elsewhere.

## What Unsloth does

Open-source framework for fine-tuning and reinforcement learning of LLMs locally or on Colab/Kaggle: loading, quantization, training, evaluation, saving/export, and integration with Ollama, llama.cpp, vLLM, and SGLang. Upstream claims roughly 2x faster training with ~70% less VRAM and no accuracy approximation. It supports full fine-tuning, pretraining/continued pretraining, 4-bit (QLoRA), 8-bit, and 16-bit (LoRA) training; text, vision/multimodal, text-to-speech, and BERT models; and RL including GRPO/GSPO and DPO/ORPO/KTO. Platforms: Linux, Windows (direct, PowerShell, WSL, or Docker), Colab, Kaggle; NVIDIA, AMD, and Intel GPUs.

Fine-tuning customizes behaviour, injects domain knowledge, and optimizes for a task. Upstream's position is that fine-tuning can do most of what RAG does and the two combine well — RAG still wins for frequently changing facts.

## Core defaults (detail in `llms-full.md`)

- Install: `pip install unsloth` (prefix `!` in notebooks); update with `pip install --upgrade unsloth unsloth_zoo`. Official Docker image: `unsloth/unsloth` (also for Blackwell/RTX 50, no separate image). NVIDIA CUDA capability 7.0+; Python 3.13 supported in the snapshot. Beginners are steered to the pre-made Colab/Kaggle notebooks first. VRAM floors by model size and method are tabulated in `llms-full.md`; on OOM first drop batch size to 1–3.
- Start with a small instruct model and QLoRA (`load_in_4bit=True`, ~4x less VRAM, marginally less accurate); 16-bit LoRA is slightly faster/more accurate at ~4x the VRAM. Only one of `load_in_4bit` / `load_in_8bit` / `load_in_16bit` / `full_finetuning` may be true. Prefer Unsloth uploads: suffix `unsloth-bnb-4bit` is the dynamic 4-bit quant, plain `bnb-4bit` is standard BitsAndBytes, no suffix is 16/8-bit sometimes with template/tokenizer fixes. GGUFs run in Ollama/llama.cpp/Open WebUI; 4-bit safetensors are for inference or fine-tuning.
- Datasets: quality and structure decide the result; curate QA pairs rather than dumping raw documents (code is the exception). Bare minimum ~100 rows, over 1,000 preferable. Formats: Alpaca, ShareGPT (`conversations`, `human`/`gpt`), ChatML/OpenAI (`messages`, `user`/`assistant`); helpers `standardize_sharegpt`, `to_sharegpt`, `conversation_extension`. Always format with the model's own chat template — a mismatch is a common cause of poor exports. Vision data puts images in the messages; TTS audio must be at the model's rate (24 kHz for Orpheus, whose transcripts may carry `<laugh>`, `<sigh>` etc. tags).
- LoRA defaults: rank `r` 16 or 32, `lora_alpha` = `r` or `2*r`, all major linear layers as `target_modules` (`q/k/v/o/gate/up/down_proj`), `lora_dropout=0`, `bias="none"`, `use_gradient_checkpointing="unsloth"`, fixed `random_state` (e.g. 3407). Learning rate `2e-4` for LoRA/QLoRA SFT, `5e-6` for RL, lower for full fine-tuning; 1–3 epochs; effective batch (batch × accumulation) ~16; `max_steps=60` smoke test, then epochs. Loss ~0.5–1.0 is typically healthy, below ~0.2 signals overfitting. Training on completions only (`train_on_responses_only`) adds accuracy, especially multi-turn. The canonical load → `get_peft_model` → `SFTTrainer` code is in `llms-full.md`.
- Saving: adapter only via `save_pretrained`/`push_to_hub`; merged 16-bit for vLLM/SGLang via `save_pretrained_merged(..., save_method="merged_16bit")` (`merged_4bit` discouraged unless known-needed); GGUF for Ollama/llama.cpp via `save_pretrained_gguf(..., quantization_method="q4_k_m")`, with automatic Ollama `Modelfile`. If GGUF/16-bit saving crashes, lower `maximum_memory_usage` from 0.75. Continued training can resume from a saved adapter or checkpoint (set `save_strategy`/`save_steps` first). For Unsloth inference call `FastLanguageModel.for_inference(model)` first. Good in Unsloth but poor after export usually means a chat-template/tokenizer mismatch.
- RL: GRPO/GSPO and DPO/ORPO/KTO are supported; reward functions/verifiers are the design work, watch for reward hacking, and memory-efficient RL (Standby) settings matter more than batch size. Per-model pages each carry their own sampling settings, template fixes, and llama.cpp/Ollama/vLLM commands — do not generalize those from memory or from another model.

## Safety notes from the snapshot

- Never paste Hugging Face tokens, Jupyter/SSH passwords, or private keys into files or chat; the snapshot's `token="..."` and Docker password examples are placeholders/defaults to replace. Change every example/default Docker password before use, mount a volume or container work is lost, and SSH is public-key only.
- Do not run upstream auto-install scripts (`wget | python`, the Windows PowerShell installer) or `curl | sh` installers without reviewing them first.
- Windows direct: PyTorch must be pre-installed, Triton comes from a Windows fork, vLLM needs WSL/Linux, and `SFTTrainer` needs `dataset_num_proc=1` to avoid a crash. Uninstall xformers from previous libraries before reinstalling where the install detail says so.

## Topic map

- Get started, requirements/VRAM, fine-tuning-vs-RAG FAQ, model and notebook catalogs, all install routes (pip, Docker, Windows, AMD, Conda, Colab), updating/pinning: `llms-full-get-started.md`, then `get-started-install-detail.md`, `get-started-model-catalog.md`, `get-started-notebooks-catalog.md`. Known catalog errors in the snapshot are flagged in the model catalog file (swapped Gemma 3n 16-bit links, Qwen3-30B-A3B-Base naming, Llama 4 Scout base link, Orpheus GGUF link).
- Fine-tuning guide, model choice (instruct vs base), datasets, LoRA hyperparameters, Llama-3 + Ollama tutorial: `llms-full-fine-tuning.md` with `fine-tuning-datasets-detail.md`, `fine-tuning-lora-detail.md`, `fine-tuning-ollama-tutorial.md`.
- RL guide, GRPO reasoning tutorial, advanced/memory-efficient RL, reward hacking, GSPO, DPO/ORPO/KTO: `llms-full-reinforcement-learning.md` with `rl-grpo-tutorial-detail.md`, `rl-advanced-batch-detail.md`, `rl-memory-standby-benchmarks.md`, `rl-gspo-dpo-detail.md`.
- DeepSeek-OCR, Docker fine-tuning, vision RL, gpt-oss RL (incl. 2048 tutorial), Dynamic GGUFs on Aider Polyglot: `llms-full-new-and-vision-rl.md` with the `new-vision-rl-*-detail.md` files.
- Models A — Qwen3-VL, gpt-oss, GLM-4.6, Granite 4.0, DeepSeek-V3.1, Qwen3-Coder: `llms-full-models-a.md` with `models-a-gpt-oss-detail.md`, `models-a-chat-templates.md`, `models-a-quant-tables-benchmarks.md`.
- Models B — Gemma 3/3n, Qwen3, Qwen3-2507, DeepSeek-R1-0528, Magistral: `llms-full-models-b.md` with `models-b-gemma-detail.md`, `models-b-qwen-deepseek-detail.md`, `models-b-magistral-detail.md`.
- Models C — Llama 4, Kimi K2, Grok 2, Devstral, DeepSeek-V3-0324, DeepSeek-R1 (incl. 1.58-bit Dynamic), QwQ-32B: `llms-full-models-c.md` with `models-c-quant-tables.md`, `models-c-run-commands.md`, `models-c-templates-tokens.md`, `models-c-tests-benchmarks.md`. Phi-4 Reasoning is not in that file; it is in `saving-and-basics-export-serving-detail.md`.
- Running/saving (GGUF, Ollama, vLLM, SGLang, LoRA hot-swapping, vLLM engine arguments), inference, TTS, Dynamic 2.0 GGUFs, vision fine-tuning, DGX Spark, Blackwell RTX 50, multi-GPU, checkpoints/WandB/early stopping, troubleshooting/FAQs, chat templates, QAT (Int4/Int8/Float8), environment flags, continued pretraining, benchmarks: `llms-full-saving-and-basics.md` with the `saving-and-basics-*-detail.md` files.

## Detail Files

All under `~/workspace/custom-skills/fine-tuning-unsloth/references/`. Open with `muse.read` only the file matching the task, and search within it for the model or heading.

- `llms-full.md` — canonical curated reference: requirements/VRAM table, install, model/method choice, datasets, LoRA defaults, training code, saving, RL/vision/TTS pointers, troubleshooting pointers. Open first for any Unsloth task.
- `llms.md` — upstream page index (titles and paths). Open to find which upstream page a topic came from.
- `llms-full-get-started.md` — overview, requirements, FAQ, catalogs, installation routes. Open for setup, VRAM, or choosing a notebook/model.
- `get-started-install-detail.md` — advanced pip torch/CUDA matrix, Docker, Windows direct/PowerShell/WSL, AMD, Conda, Colab. Open for exact install commands for a platform.
- `get-started-model-catalog.md` — Hugging Face GGUF/4-bit/16-bit/base links by family, with known snapshot errors flagged. Open to find a repo name; verify on Hugging Face.
- `get-started-notebooks-catalog.md` — Colab/Kaggle notebook links by task/model. Open to find a notebook; verify availability.
- `llms-full-fine-tuning.md` — fine-tuning guide, model choice, datasets, LoRA hyperparameters, Ollama tutorial. Open for dataset formatting, hyperparameters, or a first run.
- `fine-tuning-datasets-detail.md` — format examples, chat templates, synthetic data, `to_sharegpt`, vision data. Open for exact dataset shapes.
- `fine-tuning-lora-detail.md` — gradient-accumulation equivalences, alpha/rank, target modules, verifying LoRA updates. Open when tuning or debugging LoRA.
- `fine-tuning-ollama-tutorial.md` — Llama-3 fine-tune to Ollama tutorial steps. Open for that walkthrough.
- `llms-full-reinforcement-learning.md` — RL/GRPO/GSPO concepts, reward functions, advanced and memory-efficient RL, DPO/ORPO/KTO. Open for any RL training question.
- `rl-grpo-tutorial-detail.md` — GRPO notebooks, GSM8K tutorial code, reward examples, saving. Open for GRPO example code.
- `rl-advanced-batch-detail.md` — GRPO batch-flow examples, truncated-completion KL issue. Open for batch/throughput tuning.
- `rl-memory-standby-benchmarks.md` — Standby/memory-efficient RL benchmark experiments. Open before quoting RL memory figures.
- `rl-gspo-dpo-detail.md` — GSPO config example, DPO code, preference-optimization notebooks. Open for GSPO/DPO setup.
- `llms-full-new-and-vision-rl.md` — DeepSeek-OCR, Docker tutorial, vision RL, gpt-oss RL, Aider Polyglot Dynamic GGUFs. Open for those topics.
- `new-vision-rl-deepseek-ocr-detail.md` — DeepSeek-OCR run code (incl. vLLM ngram settings) and fine-tune evaluation. Open for OCR serving/fine-tuning.
- `new-vision-rl-docker-detail.md` — Docker install/run, SSH, environment variables. Open for container setup.
- `new-vision-rl-vision-rl-detail.md` — Qwen2.5-VL quirks, anti-gibberish reward, GSPO vision config. Open for vision RL.
- `new-vision-rl-gpt-oss-detail.md` — gpt-oss Flex Attention investigation and 2048 GRPO tutorial. Open for gpt-oss RL detail.
- `new-vision-rl-aider-detail.md` — Aider Polyglot benchmark setup, tables, run commands. Open before quoting Dynamic GGUF scores.
- `llms-full-models-a.md` — Qwen3-VL, gpt-oss, GLM-4.6, Granite 4.0, DeepSeek-V3.1, Qwen3-Coder settings and commands. Open for those models.
- `models-a-gpt-oss-detail.md` — gpt-oss Harmony template, tutorial code, Flex Attention, SGLang. Open for gpt-oss long code/derivations.
- `models-a-chat-templates.md` — chat templates and server examples for models A. Open when debugging templates; prefer the GGUF's shipped template (`--jinja`).
- `models-a-quant-tables-benchmarks.md` — upload inventories, quant tables, benchmarks for models A. Open for sizes/scores; verify upstream.
- `llms-full-models-b.md` — Gemma 3/3n, Qwen3, Qwen3-2507, DeepSeek-R1-0528, Magistral settings and commands. Open for those models.
- `models-b-gemma-detail.md` — Gemma 3/3n uploads, float16 fixes, MatFormer. Open for Gemma specifics.
- `models-b-qwen-deepseek-detail.md` — Qwen3/2507 and DeepSeek-R1-0528 uploads, quants, GRPO, tutorial index. Open for those repos/sizes.
- `models-b-magistral-detail.md` — Magistral uploads, system prompts, test prompts, FP8. Open for Magistral specifics.
- `llms-full-models-c.md` — Llama 4, Kimi K2, Grok 2, Devstral, DeepSeek-V3-0324, DeepSeek-R1, QwQ-32B settings and commands. Open for those models (not Phi-4).
- `models-c-quant-tables.md` — GGUF quant tables and GPU layer offload for models C, contradictions flagged. Open for quant sizes.
- `models-c-run-commands.md` — llama.cpp/Ollama run commands for models C. Open for exact commands.
- `models-c-templates-tokens.md` — chat templates, system prompts, tokenizer fixes for models C. Open before relying on token IDs/templates.
- `models-c-tests-benchmarks.md` — qualitative test prompts and quant results for models C. Open before quoting those tests.
- `llms-full-saving-and-basics.md` — saving/export, inference, TTS, Dynamic 2.0, vision, DGX Spark, Blackwell, multi-GPU, checkpoints, troubleshooting, templates, QAT, env flags, continued pretraining, benchmarks. Open for export/serving, hardware setup, or errors.
- `saving-and-basics-export-serving-detail.md` — Phi-4 Reasoning, GGUF/Ollama/vLLM/SGLang export and serving, LoRA hot-swapping. Open for serving flags or Phi-4.
- `saving-and-basics-hardware-detail.md` — DGX Spark, Blackwell/RTX 50, multi-GPU. Open for hardware-specific setup.
- `saving-and-basics-troubleshooting-templates-qat-detail.md` — checkpoints/WandB/early stopping/evaluation, troubleshooting, chat templates, QAT, env flags, continued pretraining, benchmarks. Open for errors or those features.
- `saving-and-basics-tts-vision-dynamic-detail.md` — TTS fine-tuning, Dynamic 2.0 GGUFs, vision fine-tuning. Open for TTS/vision/quant-method detail.

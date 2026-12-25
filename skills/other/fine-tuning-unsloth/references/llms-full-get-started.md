# Unsloth get started: overview, requirements, FAQ, notebooks, models, installation

Pages 1–14 of the upstream docs.unsloth.ai snapshot installed with this skill on 12 Dec 2026. Model names, "new/latest" labels, benchmarks, and version pins are as of that snapshot — verify against current upstream docs before relying on them. The full notebook/model catalogs and platform install detail are in the detail files at the end; search those for the model, task, or platform instead of reading them whole.

## What Unsloth is

Open-source framework for LLM fine-tuning and reinforcement learning, locally or on Colab/Kaggle: loading, quantization, training, evaluation, saving/export, and integration with Ollama, llama.cpp, and vLLM. Upstream claims ~2x faster training with ~70% less VRAM, exact methods with no accuracy approximation, and an RL library using ~80% less VRAM.

- Training: full fine-tuning, pretraining/continued pretraining, 4-bit (QLoRA), 8-bit, and 16-bit (LoRA); RL including GRPO/GSPO. Multi-GPU worked in the snapshot, with a better version promised.
- Models: text, vision/multimodal, text-to-speech (TTS), BERT, and RL — upstream's claim is that any model that works in transformers works in Unsloth (gpt-oss, Llama, DeepSeek, Qwen, Mistral, Gemma, Phi, etc.), with flexible chat templates and dataset formatting. Upstream collaborates with several model teams and has shipped bug fixes for gpt-oss, Qwen3, Llama 4, Mistral, Gemma 1–3, and Phi-4.
- Platforms: Linux, Windows, Colab, Kaggle; NVIDIA, AMD, and Intel GPUs. Apple Silicon/MLX was "in the works" in the snapshot.

Fine-tuning customizes behaviour, injects domain knowledge, and optimizes for a task — e.g. sentiment classification of headlines, support chatbots in a company style, legal-text analysis. RL is learning from reward/penalty feedback on the model's generated actions in an environment (e.g. answering a question).

## Requirements and VRAM

- OS: Linux or Windows. NVIDIA GPUs since 2018, including Blackwell RTX 50 series and DGX Spark; minimum CUDA capability 7.0 (V100, T4, Titan V, RTX 20/50, A100, H100, L40). GTX 1070/1080 work but are slow. AMD (Radeon RX, MI300X) and Intel are supported; see the AMD notes below.
- Needs `torch`, `xformers`, `bitsandbytes`, and `triton` support; `pip install unsloth` pulls compatible latest versions of torch/transformers etc., so version matching is usually automatic. Python 3.13 is supported (the Conda route in the snapshot still pins python 3.10–3.12).
- Official Docker image: `unsloth/unsloth` (the only image; Blackwell/50-series use the same one).

Minimum VRAM by model size — absolute floors; longer context and larger batch push it up. On OOM, first drop batch size to 1–3. Context-length benchmarks are on the upstream benchmarks page.

| Params | QLoRA (4-bit) | LoRA (16-bit) |
|---|---|---|
| 3B | 3.5 GB | 8 GB |
| 7B | 5 GB | 19 GB |
| 8B | 6 GB | 22 GB |
| 9B | 6.5 GB | 24 GB |
| 11B | 7.5 GB | 29 GB |
| 14B | 8.5 GB | 33 GB |
| 27B | 22 GB | 64 GB |
| 32B | 26 GB | 76 GB |
| 40B | 30 GB | 96 GB |
| 70B | 41 GB | 164 GB |
| 81B | 48 GB | 192 GB |
| 90B | 53 GB | 212 GB |
| 405B | 237 GB | 950 GB |

## Is fine-tuning right for you? (FAQ)

- **Fine-tuning vs RAG:** upstream's position is that fine-tuning can do most of what RAG does, but not vice versa — knowledge and behaviour are embedded in the weights, so there is no retrieval dependency at inference, responses skip the retrieval step, tone/format control is precise, and a fine-tuned model is a reliable fallback if retrieval fails. RAG still wins for frequently changing facts. Combining both usually gives the best accuracy and fewest hallucinations.
- **Does fine-tuning add new knowledge?** Yes — if the dataset contains new domain information, the model learns it. "RAG is always better" usually traces to poorly configured fine-tuning (wrong LoRA parameters, insufficient training); Unsloth auto-selects parameter configurations, but a good-quality dataset is still on you.
- **Cost:** LoRA/QLoRA is cheap — free Colab/Kaggle notebooks or a local GPU suffice. Full fine-tuning and pretraining are the expensive routes and are usually unnecessary.
- **LoRA vs QLoRA:** LoRA trains small 16-bit adapter matrices with the base model frozen; QLoRA adds 4-bit quantization of the base weights for far lower memory. Start with QLoRA — Unsloth's dynamic 4-bit quants make the accuracy gap vs 16-bit LoRA negligible in upstream's testing. There is no single best configuration; experiment per dataset.

## Notebooks

Pre-made Colab and Kaggle notebooks are the beginner route; the catalog is at https://github.com/unslothai/notebooks and in the notebooks detail file. Categories in the snapshot: standard fine-tuning (gpt-oss-20B, DeepSeek-OCR, Qwen3/Qwen3-VL, Gemma 3/3n, Granite 4.0, Phi-4, Llama 3.1/3.2), GRPO/GSPO reasoning RL (including vision GSPO), TTS/STT (Sesame-CSM, Orpheus, Whisper, Llasa, Spark, Oute), vision/multimodal, and use-case notebooks (tool calling, DPO/ORPO/KTO, continued pretraining, Ollama export, synthetic data, BERT classification, customer-support agent, automatic kernel creation). Large-model notebooks (gpt-oss-120B, Qwen3-32B, Llama 3.3-70B, Gemma 3-27B) exceed Colab's free 15 GB VRAM tier and need a Colab subscription/credits (80 GB GPUs can fine-tune ~120B models). Kaggle mirrors most Colab notebooks. In Colab, run cells in order without skipping; the free tier GPU in the snapshot is a T4.

## Models

Unsloth publishes Dynamic GGUF, 4-bit, and 16-bit models on Hugging Face under `unsloth/`. GGUFs run in Ollama, Open WebUI, and llama.cpp; instruct 4-bit/16-bit safetensors are for inference or fine-tuning; base models are usually for fine-tuning. The full catalog (GGUF+4-bit, instruct 16-bit, and base tabs, by family: DeepSeek, Llama, Gemma, Qwen, Mistral, Phi, GLM, and others) is in the model-catalog detail file — search it for the exact repo name, and note the upstream link errors flagged at its top. Snapshot "new & recommended" families included gpt-oss, DeepSeek-V3.1, Qwen3-VL, Qwen3-2507, Qwen3-Coder, Granite 4.0, GLM-4.6, Kimi K2, Gemma 3n, DeepSeek-R1-0528, Magistral, and Phi-4 reasoning.

## Install and update

Recommended (Linux/WSL):

```bash
pip install unsloth
pip install --upgrade unsloth unsloth_zoo   # standard update
```

In Jupyter/Colab notebooks, prefix pip commands with `!`.

- Latest main branch: `pip uninstall unsloth unsloth_zoo -y && pip install --no-deps git+https://github.com/unslothai/unsloth_zoo.git && pip install --no-deps git+https://github.com/unslothai/unsloth.git`
- Dependency trouble / update without dependency changes: force-reinstall both repos with `pip install --upgrade --force-reinstall --no-cache-dir --no-deps git+https://github.com/unslothai/unsloth.git` and the same for `unsloth-zoo.git` (upstream spells the zoo repo both ways).
- Old version: `pip install --force-reinstall --no-cache-dir --no-deps unsloth==2025.1.5` (example; pick a release from GitHub releases).
- Advanced pip (not with Conda): torch/CUDA-specific extras such as `unsloth[cu121-torch240]`, with `-ampere` variants for A100/H100/RTX 3090+; the snapshot matrix covers torch 2.1–2.5 and CUDA 11.8/12.1/12.4, plus a manual detector snippet — in the install detail file. Upstream also offers a `wget … | python` auto-install script; review it before running anything piped into Python.

### Docker

```bash
docker run -d -e JUPYTER_PASSWORD="<choose-one>" \
  -p 8888:8888 -p 2222:22 \
  -v $(pwd)/work:/workspace/work \
  --gpus all \
  unsloth/unsloth
```

Requires Docker plus the NVIDIA Container Toolkit (install commands in the detail file). Jupyter Lab is then at http://localhost:8888, with example notebooks under the `unsloth-notebooks` tab. Container layout: `/workspace/work/` (your mounted work — mount a volume or work is lost between runs), `/workspace/unsloth-notebooks/`, `/home/unsloth/`. Runs as non-root `unsloth`; env vars `JUPYTER_PASSWORD` (default `unsloth`), `JUPYTER_PORT` (8888), `SSH_KEY`, `USER_PASSWORD` (default `unsloth`, for sudo) — change the defaults. SSH is key-only: `ssh -i ~/.ssh/container_key -p 2222 unsloth@localhost`. Upstream claims ~7 GB compressed.

### Windows

`pip install unsloth` works on Windows only with PyTorch already installed. Four routes, full steps in the install detail file:

1. **Docker** — easiest, no dependency issues (same image/command as above).
2. **Direct** — latest NVIDIA driver; Visual Studio with C++ components (list and `vs_installer.exe modify` command in the detail file); CUDA Toolkit; Miniconda; PyTorch matched to your CUDA; then `pip install "unsloth[windows] @ git+https://github.com/unslothai/unsloth.git"`. Notes: Triton comes from the `woct0rdho/triton-windows` fork (needs PyTorch ≥2.4, CUDA 12); set `dataset_num_proc=1` in `SFTTrainer` to avoid a crash. Troubleshooting: check `nvcc`, `python -m xformers.info`, `python -m bitsandbytes`, and Python/CUDA/torch/triton/xformers version compatibility.
3. **PowerShell script** — CUDA Toolkit, C++ Build Tools with `CC`/`CXX` pointing at `cl.exe`, Miniconda, then run upstream's `unsloth_windows.ps1` as admin (review first) and `conda activate unsloth_env`.
4. **WSL** — `wsl -d ubuntu`, `sudo apt update && sudo apt upgrade -y`, `sudo apt install python3-pip`, `pip install unsloth`; optionally `pip3 install notebook` and import a Colab notebook.

vLLM does not support Windows directly — GRPO/vLLM work needs WSL or Linux.

### AMD

Supports Radeon RX and MI300X (192 GB). Snapshot route (verify pins upstream): optional venv; `pip install --upgrade torch==2.8.0 pytorch-triton-rocm torchvision torchaudio torchao==0.13.0 xformers --index-url https://download.pytorch.org/whl/rocm6.4`; then `pip install --no-deps unsloth unsloth-zoo`, the zoo from git, and `pip install "unsloth[amd] @ git+https://github.com/unslothai/unsloth"`. RL examples (gpt-oss 2048 game, automatic kernel generation) ran on MI300X in the snapshot.

Important AMD caveat (Oct 2025 snapshot): bitsandbytes on AMD was under development (`HSA_STATUS_ERROR_EXCEPTION` errors), so Unsloth disables it internally for versions `0.48.2.dev0`+ — `load_in_4bit = True` becomes 16-bit LoRA, and pre-quantized 4-bit HF models don't work because AMD needs bitsandbytes blocksize 128, not 64; Unsloth instead downloads BF16 weights and quantizes on the fly. Full fine-tuning (`full_finetuning = True`) works. To force 4-bit, pass the exact 4-bit model name (e.g. `unsloth/gemma-3-4b-it-unsloth-bnb-4bit`) with `use_exact_model_name = True` in `FastLanguageModel.from_pretrained`.

### Conda

Only if you already use Conda; otherwise pip. Snapshot: `conda create --name unsloth_env python=3.11 pytorch-cuda=12.1 pytorch cudatoolkit xformers -c pytorch -c nvidia -c xformers -y`, `conda activate unsloth_env`, `pip install unsloth` (pytorch-cuda 11.8 or 12.1; python 3.10–3.12). Miniconda install commands are in the detail file.

### Colab example shape

The snapshot's gpt-oss-20B example: load a JSON dataset with `load_dataset`, `FastModel.from_pretrained(model_name="unsloth/gpt-oss-20b", max_seq_length=2048, load_in_4bit=True, load_in_8bit=False, load_in_16bit=False, full_finetuning=False)` (gated models take a `token=` — keep tokens out of files/chat), `FastLanguageModel.get_peft_model(r=16, target_modules=["q_proj","k_proj","v_proj","o_proj","gate_proj","up_proj","down_proj"], lora_alpha=16, lora_dropout=0, bias="none", use_gradient_checkpointing="unsloth", random_state=3407, use_rslora=False, loftq_config=None)`, then `SFTTrainer` with `SFTConfig(per_device_train_batch_size=2, gradient_accumulation_steps=4, warmup_steps=10, max_steps=60, logging_steps=1, optim="adamw_8bit", seed=3407)` and `trainer.train()`. Full code is in the install detail file.

## Detail Files

All under `~/workspace/custom-skills/fine-tuning-unsloth/references/`. Open with `muse.read` only the file matching the task and search within it; these are snapshot catalogs/detail, not read-whole documents.

- `get-started-notebooks-catalog.md` — every Colab and Kaggle notebook link from the snapshot, by category (standard, GRPO, TTS/STT, vision, large, use-case, older). Open when choosing or linking a notebook.
- `get-started-model-catalog.md` — every Hugging Face GGUF, 4-bit, 16-bit, and base-model link from the snapshot, by family, with known upstream link errors flagged. Open when you need an exact `unsloth/…` repo name.
- `get-started-install-detail.md` — full install routes: advanced pip torch/CUDA matrix and detector code, Docker advanced settings/SSH, Windows direct/PowerShell/WSL steps and troubleshooting, AMD install and RL examples, Conda, and the Colab example code. Open for platform-specific setup or install errors.

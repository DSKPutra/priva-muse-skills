# Hardware detail: DGX Spark, Blackwell/RTX 50, multi-GPU

Detail for `llms-full-saving-and-basics.md`, from an upstream docs.unsloth.ai snapshot. Versions/pins are as of that snapshot — verify upstream before relying on them.

## NVIDIA DGX Spark

128 GB unified memory; snapshot claim: local fine-tuning up to 200B parameters, gpt-oss-120b QLoRA 4-bit uses ~68 GB unified memory. At OpenAI DevDay 2025, gpt-oss-20b RL on Spark learned to auto-win 2048 (1,000 steps / 4 h to greatly outperform base; longer is better). Train in Docker or a venv; afterwards save/run/deploy on the Spark itself.

```bash
sudo apt update && sudo apt install -y wget
wget -O Dockerfile "https://raw.githubusercontent.com/unslothai/notebooks/main/Dockerfile_DGX_Spark"
docker build -f Dockerfile -t unsloth-dgx-spark .
docker run -it --gpus=all --net=host --ipc=host \
  --ulimit memlock=-1 --ulimit stack=67108864 \
  -v $(pwd):$(pwd) -v $HOME/.cache/huggingface:/root/.cache/huggingface \
  -w $(pwd) unsloth-dgx-spark
```

Snapshot Dockerfile (pins will age):

```dockerfile
FROM nvcr.io/nvidia/pytorch:25.09-py3
ENV CUDA_HOME=/usr/local/cuda-13.0/
ENV CUDA_PATH=$CUDA_HOME
ENV PATH=$CUDA_HOME/bin:$PATH
ENV LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
ENV C_INCLUDE_PATH=$CUDA_HOME/include:$C_INCLUDE_PATH
ENV CPLUS_INCLUDE_PATH=$CUDA_HOME/include:$CPLUS_INCLUDE_PATH
# triton from source for latest Blackwell support
RUN git clone https://github.com/triton-lang/triton.git && cd triton && \
    git checkout c5d671f91d90f40900027382f98b17a3e04045f6 && \
    pip install -r python/requirements.txt && pip install . && cd ..
# xformers from source for Blackwell (Spark is arch 12.1)
RUN git clone --depth=1 https://github.com/facebookresearch/xformers --recursive && \
    cd xformers && export TORCH_CUDA_ARCH_LIST="12.1" && python setup.py install && cd ..
RUN pip install unsloth unsloth_zoo bitsandbytes==0.48.0 transformers==4.56.2 trl==0.22.2
CMD ["/bin/bash"]
```

Inside the container, all Unsloth notebooks work (including 120b) — remove installation cells. RL 2048 notebook: `nb/gpt_oss_(20B)_Reinforcement_Learning_2048_Game_DGX_Spark.ipynb` in unslothai/notebooks.

```bash
NOTEBOOK_URL="https://raw.githubusercontent.com/unslothai/notebooks/refs/heads/main/nb/gpt_oss_(20B)_Reinforcement_Learning_2048_Game_DGX_Spark.ipynb"
wget -O "gpt_oss_20B_RL_2048_Game.ipynb" "$NOTEBOOK_URL"
jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser --allow-root
```

Video: AnythingLLM DGX Spark tutorial, https://www.youtube.com/watch?v=zs-J9sKxvoM&t=962s

## Blackwell, RTX 50 series

Supported: RTX 5060–5090, RTX PRO 6000, B200/B40/GB100/GB102; snapshot claim: every NVIDIA GPU from 2018+, including DGX Spark. NVIDIA blog: https://developer.nvidia.com/blog/train-an-llm-on-an-nvidia-blackwell-desktop-with-unsloth-and-scale-it/

Simplest: `pip install unsloth` (or `uv pip install unsloth`), optionally in a fresh venv (`python -m venv unsloth`). Docker: `unsloth/unsloth` is the only image — same image for Blackwell/50-series, no separate one.

xformers is optional (faster, less memory; otherwise PyTorch SDPA) but building from source is slow. If needed (arch 12.0 for RTX 50):

```bash
pip uninstall xformers -y
pip install ninja
export TORCH_CUDA_ARCH_LIST="12.0"
git clone --depth=1 https://github.com/facebookresearch/xformers --recursive
cd xformers && python setup.py install && cd ..
```

### uv (advanced; install order matters to overwrite bundled xformers/triton)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh && source $HOME/.local/bin/env
mkdir 'unsloth-blackwell' && cd 'unsloth-blackwell'
uv venv .venv --python=3.12 --seed && source .venv/bin/activate
uv pip install -U vllm --torch-backend=cu128   # cu128 required, else torch 2.7.0+cu126
uv pip install unsloth unsloth_zoo bitsandbytes
# if xformers resolving breaks, install without it:
uv pip install -qqq \
  "unsloth_zoo[base] @ git+https://github.com/unslothai/unsloth-zoo" \
  "unsloth[base] @ git+https://github.com/unslothai/unsloth"
# optional xformers build as above, then:
uv pip install -U transformers
```

### Conda/mamba (advanced)

Miniforge from https://github.com/conda-forge/miniforge/releases, then:

```bash
conda create --name unsloth-blackwell python==3.12 -y
conda activate unsloth-blackwell
pip install -U vllm --extra-index-url https://download.pytorch.org/whl/cu128
pip install unsloth unsloth_zoo bitsandbytes
# optional xformers build as above (TORCH_CUDA_ARCH_LIST="12.0")
pip install -U "triton>=3.3.1"   # required for Blackwell
uv pip install -U transformers   # snapshot's wording; pip install -U transformers also works
```

Replace `conda` with `mamba` throughout if using mamba.

### WSL notes

For xformers compilation under WSL, raise limits in `C:\Users\<user>\.wslconfig`, then `wsl --shutdown` from PowerShell:

```ini
[wsl2]
memory=16GB
processors=4
swap=2GB
localhostForwarding=true
```

```bash
export TORCH_CUDA_ARCH_LIST="12.0"
pip install -v --no-build-isolation -U git+https://github.com/facebookresearch/xformers.git@main#egg=xformers
```

## Multi-GPU training

Snapshot status: multi-GPU works through Accelerate/DeepSpeed (FSDP, DDP) with manual setup; simpler official support was "coming soon" — check current upstream. Example: Magistral-2509 Kaggle notebook fitting 24B multi-GPU.

DDP recipe:
1. Save training script as `train.py`; set `ddp_find_unused_parameters=False` in `SFTConfig`/`TrainingArguments`.
2. Run `accelerate launch train.py` or `torchrun --nproc_per_node N_GPUS -m train.py`.

Pipeline/model splitting across GPUs (e.g. 70B that won't fit one GPU):

```python
from unsloth import FastLanguageModel
model, tokenizer = FastLanguageModel.from_pretrained(
    "unsloth/Llama-3.3-70B-Instruct", load_in_4bit=True, device_map="balanced")
```

Community forks: `thad0ctor/unsloth-5090-multiple` (multi-GPU, esp. RTX 5090), `anhvth/opensloth` (multi-GPU + experimental). Tracking issue/PR: https://github.com/unslothai/unsloth/issues/2435

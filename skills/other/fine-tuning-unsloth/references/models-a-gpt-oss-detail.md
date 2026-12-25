# gpt-oss detail: Harmony, tutorial code, Flex Attention, SGLang

Detail split from `llms-full-models-a.md` (Unsloth docs snapshot, pages 33–40). Verify upstream before relying on version claims. Core settings, VRAM and commands are in the main file; this file holds the long code and derivations.

## Harmony vs jinja chat template

OpenAI's Harmony library tokenizes conversations to gpt-oss's preferred format; inference engines generally use a jinja template instead. Unsloth found these jinja issues versus Harmony: function/tool calls rendered with `tojson` backslash-escape speech marks and symbols when arguments are a string; extra newlines on some boundaries; tool-calling thoughts should carry the `analysis` tag, not `final`; `<|channel|>final` is for the final assistant message only, not thinking traces or tool calls. Unsloth's GGUF, BnB and BF16 uploads carry fixed templates that match Harmony character-for-character in their test.

To use Harmony directly via Unsloth, pass normal conversations (roles `user`/`assistant`/`tool`, optional `thinking`, `tool_calls` with `name`/`arguments`) to:

```python
from unsloth_zoo import encode_conversations_with_harmony

def encode_conversations_with_harmony(
    messages,
    reasoning_effort = "medium",   # low | medium | high: reasoning budget
    add_generation_prompt = True,
    tool_calls = None,
    developer_instructions = None, # like a system prompt
    model_identity = "You are ChatGPT, a large language model trained by OpenAI.",
)
```

Leave `model_identity` alone; custom values are untested. Reasoning effort trades latency for accuracy: low for fast simple tasks, medium balanced, high strongest and slowest.

Precision: gpt-oss was trained in BF16, so float16 machines (e.g. Tesla T4) get outliers/overflows and infinities if fp16 is the autocast dtype. MXFP4 is not natively supported on Ampere and older GPUs; Triton's `tl.dot_scaled` software-emulates it by upcasting microscaled operands to BF16. Unsloth does the MoE in bfloat16 (float32 where bf16 is unsupported) and moves operations such as the router to float32 on fp16 machines. MXFP4 inference notebook: https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/GPT_OSS_MXFP4_(20B)-Inference.ipynb

## Tutorial code (Colab and local share most of it)

Colab: run cells top to bottom, Run all first pass, re-run a cell that errors. Notebook: https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/gpt-oss-(20B)-Fine-tuning.ipynb

Local install is not plain `pip install unsloth` in the snapshot; it installs latest Torch/Triton/kernels:

```python
!pip install --upgrade -qqq uv
try: import numpy; install_numpy = f"numpy=={numpy.__version__}"
except: install_numpy = "numpy"
!uv pip install -qqq \
    "torch>=2.8.0" "triton>=3.4.0" {install_numpy} \
    "unsloth_zoo[base] @ git+https://github.com/unslothai/unsloth-zoo" \
    "unsloth[base] @ git+https://github.com/unslothai/unsloth" \
    torchvision bitsandbytes \
    git+https://github.com/huggingface/transformers \
    git+https://github.com/triton-lang/triton.git@05b2c186c1b6c9a08375389d5efe9cb4c401c075#subdirectory=python/triton_kernels
```

Load (linearized version; no other version works for QLoRA). Colab `max_seq_length = 1024`; local text says 2048 but its code also shows 1024. `load_in_4bit = False` (LoRA) requires `model_name = "unsloth/gpt-oss-20b-BF16"` and at least 43 GB VRAM. The tutorial notes `dtype` is explicitly changed to `float32` for correct training behaviour.

```python
from unsloth import FastLanguageModel
import torch
max_seq_length = 1024
dtype = None
fourbit_models = [
    "unsloth/gpt-oss-20b-unsloth-bnb-4bit",
    "unsloth/gpt-oss-120b-unsloth-bnb-4bit",
    "unsloth/gpt-oss-20b",   # MXFP4
    "unsloth/gpt-oss-120b",
]
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name = "unsloth/gpt-oss-20b",
    dtype = dtype,
    max_seq_length = max_seq_length,
    load_in_4bit = True,
    full_finetuning = False,
)
```

LoRA (about 1% of parameters trained; monitor loss to avoid overfitting):

```python
model = FastLanguageModel.get_peft_model(
    model,
    r = 8,  # suggested 8, 16, 32, 64, 128
    target_modules = ["q_proj", "k_proj", "v_proj", "o_proj",
                      "gate_proj", "up_proj", "down_proj"],
    lora_alpha = 16,
    lora_dropout = 0,
    bias = "none",
    use_gradient_checkpointing = "unsloth",
    random_state = 3407,
    use_rslora = False,
    loftq_config = None,
)
```

Data: `HuggingFaceH4/Multilingual-Thinking` (OpenAI cookbook dataset; CoT translated into four extra languages). Reasoning effort defaults to `low` in the tutorial text; set `reasoning_effort` to `low`/`medium`/`high` in `apply_chat_template`.

```python
def formatting_prompts_func(examples):
    convos = examples["messages"]
    texts = [tokenizer.apply_chat_template(convo, tokenize=False,
             add_generation_prompt=False) for convo in convos]
    return {"text": texts}

from datasets import load_dataset
dataset = load_dataset("HuggingFaceH4/Multilingual-Thinking", split="train")

from unsloth.chat_templates import standardize_sharegpt
dataset = standardize_sharegpt(dataset)
dataset = dataset.map(formatting_prompts_func, batched=True)
print(dataset[0]["text"])
```

Train: tutorial text says 60 steps for the example, code sets `max_steps = 30`; full run is `num_train_epochs = 1` with `max_steps = None`. Loss should decrease.

```python
from trl import SFTConfig, SFTTrainer
trainer = SFTTrainer(
    model = model, tokenizer = tokenizer, train_dataset = dataset,
    args = SFTConfig(
        per_device_train_batch_size = 1,
        gradient_accumulation_steps = 4,
        warmup_steps = 5,
        max_steps = 30,
        learning_rate = 2e-4,
        logging_steps = 1,
        optim = "adamw_8bit",
        weight_decay = 0.01,
        lr_scheduler_type = "linear",
        seed = 3407,
        output_dir = "outputs",
        report_to = "none",
    ),
)
```

Inference example (reasoning in French via system prompt):

```python
messages = [
    {"role": "system", "content": "reasoning language: French\n\nYou are a helpful assistant that can solve mathematical problems."},
    {"role": "user", "content": "Solve x^5 + 3x^4 - 10 = 3."},
]
inputs = tokenizer.apply_chat_template(
    messages, add_generation_prompt=True, return_tensors="pt",
    return_dict=True, reasoning_effort="medium",
).to(model.device)
from transformers import TextStreamer
_ = model.generate(**inputs, max_new_tokens=2048, streamer=TextStreamer(tokenizer))
```

Save/export: `save_method="merged_16bit"` (bf16 via on-demand MXFP4 dequantization) or `save_method="mxfp4"` (native; up to 75% less disk, 50% less VRAM, 5–10× faster merge, faster GGUF conversion). The snapshot's Colab snippet has a missing closing quote in `"mxfp4)` — write it correctly.

```python
model.save_pretrained_merged(save_directory, tokenizer, save_method="mxfp4")
model.push_to_hub_merged(repo_name, tokenizer=tokenizer, token=hf_token, save_method="mxfp4")
```

Then `python3 llama.cpp/convert_hf_to_gguf.py gpt-oss-finetuned-merged/ --outfile gpt-oss-finetuned-mxfp4.gguf`, optionally `llama.cpp/llama-quantize gpt-oss-finetuned.gguf gpt-oss-finetuned-Q8_0.gguf Q8_0`, and run with `--jinja -ngl 99 --threads -1 --ctx-size 16384 --temp 1.0 --top-p 1.0 --top-k 0`.

Two FAQ points not covered in the main file: fp4/MXFP4 training is supported by no framework in the snapshot — Unsloth QLoRA 4-bit is the route; RL/GRPO-GSPO for gpt-oss is supported, with a free Kaggle notebook (https://docs.unsloth.ai/new/gpt-oss-reinforcement-learning).

## Why QLoRA works at all (MXFP4 mechanics)

MXFP4 kernels have no backward pass (the Triton `W_TRANSPOSE` flag was unimplemented in the snapshot), so Unsloth mimics MXFP4 training via Bitsandbytes NF4 quantization. MoE experts are stored as `nn.Parameter`, not `nn.Linear` (20B: 4 of 32 experts per token, ~19B of 20B parameters; 120B: 4 of 128), which blocks quantization; Unsloth converts them to `nn.Linear` layers, slightly slower but trainable on small GPUs. Other libraries must upcast to bf16: snapshot claims minimum 65 GB VRAM to train 20b elsewhere vs 14 GB with Unsloth.

Direct native loading: patches allow loading `unsloth/gpt-oss-20b` (MXFP4) in under 24 GB VRAM and QLoRA fine-tuning it with `load_in_4bit=True`, then `get_peft_model` + SFT as above.

## Flex Attention and attention sinks (long context)

gpt-oss alternates sliding-window attention (128 tokens) and full attention. Sliding windows normally destroy long-context retrieval because attention concentrates on the first 1–4 tokens; OpenAI adds one learnable sink token (StreamingLLM, arXiv 2309.17453). Default implementation concatenates the sink logit, softmaxes, drops the sink column:

```python
combined_logits = torch.cat([attn_weights, sinks], dim=-1)
probs = F.softmax(combined_logits, dim=-1)
scores = probs[..., :-1]
```

Unsloth implements this with PyTorch Flex Attention (score modifier + masking function, auto-generated Triton kernels), moving the sink to index 0. Two correctness details: (1) HF/gpt-oss sliding window attends to the last N tokens, not N+1, so the mask is `q_idx - kv_idx < SLIDING_WINDOW`, not `<=` as in the default Flex Attention example; (2) with the sink in column 0, causal masking uses `(q_idx + 1) >= kv_idx` OR `kv_idx == 0`. Training loss matched standard HF runs in their check.

Alternative derivation without padding K/V: with `LSE(x) = logsumexp(x)`, sink attention equals plain softmax scaled by `exp(LSE) / (exp(s) + exp(LSE))`, using Flex Attention's `return_lse=True`. Higher error than zero-padding, so zero-padding stays default.

Bug fixes in this area: `swiglu_limit = 7.0` now applied in MXFP4 inference in transformers (HF PR 40197, with Unsloth); fp16-only GPUs (T4) had QLoRA loss diverge after ~60 steps (pure fp16 goes to infinity around step 50; MoE down-projections have huge outliers; activations must be saved in bf16/fp32 since fp16 max is 65504) — fixed in Unsloth, use the updated notebook. A100/H100 QLoRA and LoRA on f16 were unaffected.

Reference sink implementations: OpenAI `gpt_oss/torch/model.py` `sdpa(Q,K,V,S,sm_scale,sliding_window)` builds a causal + sliding mask, concatenates `S` to QK, softmaxes, drops last column. HF `modeling_gpt_oss.py` `eager_attention_forward` does the same via `module.sinks`, additionally subtracting the max logit before softmax to prevent BF16/FP16 overflow at batch > 1.

## SGLang serving (snapshot build recipes)

Build from source (`git clone https://github.com/sgl-project/sglang`, `pip install -e "python[all]"`), then per hardware with torch 2.8.0: ROCm 6.3 test index + build triton_kernels from source; Hopper cu126 + `sgl-kernel==0.3.2`; Blackwell cu128/cu129 + matching `sgl_kernel` 0.3.2 wheel from sgl-project releases. Launch `python3 -m sglang.launch_server --model-path ./gpt-oss-finetuned-merged/` and call `http://localhost:8000/v1/chat/completions` via the OpenAI client. These pins are snapshot-dated; check current SGLang docs first.

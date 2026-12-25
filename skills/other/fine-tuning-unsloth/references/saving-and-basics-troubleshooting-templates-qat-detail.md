# Checkpoints, troubleshooting, chat templates, QAT, env flags, continued pretraining, benchmarks detail

Detail for `llms-full-saving-and-basics.md`, from an upstream docs.unsloth.ai snapshot. Version claims are as of that snapshot — verify upstream before relying on them.

## Checkpoints, WandB, early stopping, evaluation

Checkpoint every N steps and resume from the latest:

```python
trainer = SFTTrainer(..., args=TrainingArguments(
    ..., output_dir="outputs", save_strategy="steps", save_steps=50))
trainer_stats = trainer.train(resume_from_checkpoint=True)
```

WandB: `pip install --upgrade wandb`, `wandb login <token>`, set `WANDB_PROJECT` and `WANDB_LOG_MODEL="checkpoint"`; in `TrainingArguments`: `report_to="wandb"`, `logging_steps=1`, `save_steps=100`, optional `run_name`. Resume from a WandB artifact:

```python
import wandb
run = wandb.init()
artifact = run.use_artifact('<username>/<project>/<run-id>', type='model')
trainer.train(resume_from_checkpoint=artifact.download())
```

Evaluation: always shuffle the split or evaluation is wrong. Eval is very slow at `eval_steps=1` — shrink the eval set (~100 rows) if needed.

```python
new_dataset = dataset.train_test_split(test_size=0.01, shuffle=True, seed=3407)
from trl import SFTTrainer, SFTConfig
trainer = SFTTrainer(args=SFTConfig(
    fp16_full_eval=True,            # halves eval memory; bf16_full_eval=True on bf16 machines
    per_device_eval_batch_size=2,   # lower (<=2) to avoid eval OOM
    eval_accumulation_steps=4,
    eval_strategy="steps", eval_steps=1),
    train_dataset=new_dataset["train"], eval_dataset=new_dataset["test"], ...)
```

Snapshot note: Unsloth sets the full-eval flags by default as of June 2025.

Early stopping on `eval_loss`:

```python
trainer = SFTTrainer(args=SFTConfig(
    fp16_full_eval=True, per_device_eval_batch_size=2, eval_accumulation_steps=4,
    output_dir="training_checkpoints", save_strategy="steps", save_steps=10,
    save_total_limit=3, eval_strategy="steps", eval_steps=10,
    load_best_model_at_end=True,          # required
    metric_for_best_model="eval_loss", greater_is_better=False),
    model=model, tokenizer=tokenizer,
    train_dataset=new_dataset["train"], eval_dataset=new_dataset["test"])
from transformers import EarlyStoppingCallback
trainer.add_callback(EarlyStoppingCallback(
    early_stopping_patience=3,    # evals to wait without improvement
    early_stopping_threshold=0.0))  # min improvement, e.g. 0.01
trainer.train()
```

## Troubleshooting & FAQs

First moves for version/dependency issues: use the Docker image (everything pre-installed), and update Unsloth:
`pip install --upgrade --force-reinstall --no-cache-dir --no-deps unsloth unsloth_zoo`

- **Good in Unsloth, poor/gibberish/endless/repeated after export** (Ollama, vLLM, llama.cpp): most common cause is the wrong chat template — inference must use the exact template used in training. Also check the correct EOS token, and whether the engine adds (or omits) a BOS/start-of-sequence token. Conversational notebooks force the template and fix most cases: Qwen3 14B `nb/Qwen3_(14B)-Reasoning-Conversational.ipynb`, Gemma 3 4B `nb/Gemma3_(4B).ipynb`, Llama 3.2 `nb/Llama3.2_(1B_and_3B)-Conversational.ipynb`, Phi-4 `nb/Phi_4-Conversational.ipynb`, Mistral v0.3 `nb/Mistral_v0.3_(7B)-Conversational.ipynb` (unslothai/notebooks).
- **GGUF / vLLM 16-bit save crashes (OOM):** lower `maximum_memory_usage` from default 0.75, e.g. `model.save_pretrained(..., maximum_memory_usage=0.5)`.
- **Safetensors vs bin:** Colab saves `.bin` (~4x faster); force safetensors with `safe_serialization=None` in `save_pretrained`/`push_to_hub`.
- **Q8_K_XL slower than Q8_0 on Mac:** Q8_K_XL upcasts some layers to BF16, and BF16 is slower than F16 on Mac; snapshot says conversion was being changed to default F16.
- **Download stuck at 90–95%:** set before any Unsloth import — `os.environ["UNSLOTH_STABLE_DOWNLOADS"]="1"` (synchronous downloads, more error output).
- **`RuntimeError: CUDA error: device-side assert triggered`:** restart, set before import `UNSLOTH_COMPILE_DISABLE=1` and `UNSLOTH_DISABLE_FAST_GENERATION=1`; file a bug report.
- **"All labels are -100, losses will be 0":** `train_on_responses_only` parts don't match the model. Llama 3.1/3.2/3.3: `instruction_part="<|start_header_id|>user<|end_header_id|>\n\n"`, `response_part="<|start_header_id|>assistant<|end_header_id|>\n\n"`. Gemma 2/3/3n: `instruction_part="<start_of_turn>user\n"`, `response_part="<start_of_turn>model\n"`. (From `unsloth.chat_templates import train_on_responses_only`; masking the prompt is claimed to add ~1% accuracy.)
- **"Some weights of Gemma3nForConditionalGeneration were not initialized":** critical — outputs will be wrong. Upgrade Unsloth (command above), then `pip install --upgrade --force-reinstall --no-cache-dir --no-deps transformers timm`; if it persists, file a bug report.
- **`NotImplementedError: A UTF-8 locale is required. Got ANSI`** (Colab): in a new cell, `import locale; locale.getpreferredencoding = lambda: "UTF-8"`.

Citing: model uploads, e.g. `@misc{unsloth_2025_qwen3_30b_a3b, author={Unsloth AI and Han-Chen, Daniel and Han-Chen, Michael}, title={Qwen3-30B-A3B-GGUF:Q8_K_XL}, year={2025}, publisher={Hugging Face}, howpublished={\url{https://huggingface.co/unsloth/Qwen3-30B-A3B-GGUF}}}`; package: `@misc{unsloth, author={Unsloth AI and Han-Chen, Daniel and Han-Chen, Michael}, title={Unsloth}, year={2025}, publisher={Github}, howpublished={\url{https://github.com/unslothai/unsloth}}}`.

## Chat templates

Source of truth: https://github.com/unslothai/unsloth/blob/main/unsloth/chat_templates.py
Notebooks: Conversational `nb/Llama3.2_(1B_and_3B)-Conversational.ipynb`; ChatML `nb/Llama3_(8B)-Ollama.ipynb`; Ollama https://colab.research.google.com/drive/1WZDi7APtQ9VsvOrQSSC5DDtxq159j8iZ?usp=sharing; text classification by Timotheeee https://github.com/timothelaborie/text_classification_scripts/blob/main/unsloth_classification.ipynb; multiple datasets by Flail https://colab.research.google.com/drive/1njCCbE1YVal9xC83hjdo2hiGItpY_D6t?usp=sharing; Titanic CSV/Excel example https://colab.research.google.com/drive/1VYkncZMfGFkeCEgN2IzbZIKEDkyQuJAS?usp=sharing

Multi-turn from single-turn data: Alpaca-style data is single-turn; `conversation_extension=N` randomly merges N rows into one conversation (longer = slower training, better chatbot). Set `output_column_name` to the output column, and always call `standardize_sharegpt` to get the correct format.

Customizable templates require `{INPUT}` and `{OUTPUT}`, optional `{SYSTEM}` (Alpaca, ChatML, Llama-3 styles all expressible this way; Llama-3 template only works with the instruct model).

Applying a template to a ChatML-style dataset:

```python
from unsloth.chat_templates import CHAT_TEMPLATES, get_chat_template, standardize_sharegpt
print(list(CHAT_TEMPLATES.keys()))
# snapshot example: ['unsloth','zephyr','chatml','mistral','llama','vicuna','vicuna_old',
#  'vicuna old','alpaca','gemma','gemma_chatml','gemma2','gemma2_chatml','llama-3','llama3',
#  'phi-3','phi-35','phi-3.5','llama-3.1','llama-31','llama-3.2','llama-3.3','llama-32',
#  'llama-33','qwen-2.5','qwen-25','qwen25','qwen2.5','phi-4','gemma-3','gemma3']
tokenizer = get_chat_template(tokenizer, chat_template="gemma-3")
def formatting_prompts_func(examples):
    convos = examples["conversations"]
    texts = [tokenizer.apply_chat_template(c, tokenize=False,
             add_generation_prompt=False) for c in convos]
    return {"text": texts}
from datasets import load_dataset
dataset = load_dataset("repo_name/dataset_name", split="train")
dataset = standardize_sharegpt(dataset)  # only if ShareGPT from/value format
dataset = dataset.map(formatting_prompts_func, batched=True)
```

ShareGPT mapping (`from`/`value`, human/gpt) and EOS mapping:

```python
tokenizer = get_chat_template(
    tokenizer, chat_template="chatml",  # zephyr, chatml, mistral, llama, alpaca, vicuna, vicuna_old, unsloth
    mapping={"role": "from", "content": "value", "user": "human", "assistant": "gpt"},
    map_eos_token=True)  # maps <|im_end|> to </s> without training
```

Fully custom template: pass a tuple `(custom_template, eos_token)`; the EOS token must appear inside the template. (The snapshot's worked Jinja example is mangled by GitBook markup — take a working example from upstream `chat_templates.py` instead of reconstructing it.)

## Quantization-Aware Training (QAT)

With PyTorch/TorchAO. Post-training quantization (PTQ) naively scales weights (e.g. int8: `a=127/max(abs(W))`, `qW=int8(round(W*a))`, dequantize `float16(qW)/a`) and loses accuracy, especially ≤4-bit. Dynamic GGUFs mitigate via calibration; QAT instead makes quantization trainable: fake-quantize weights (and optionally activations) during training — round to quantized values in high precision, immediately dequantize — then convert fake-quant ops to real quantize/dequantize for inference. Snapshot claims: recovers up to 70% of lost accuracy, +1–3% on GPQA/MMLU-Pro; Gemma3-4B GPQA recovery 66.9% (+1.0% raw), Gemma3-12B BBH 45.5% (+2.1%); no extra inference overhead, same disk/memory as naive quantization. Notebook: `nb/Qwen3_(4B)_Instruct-QAT.ipynb`.

QAT + LoRA (`qat_scheme`: `fp8-int4`, `fp8-fp8`, `int8-int4`, `int4`):

```python
from unsloth import FastLanguageModel
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/Qwen3-4B-Instruct-2507", max_seq_length=2048, load_in_16bit=True)
model = FastLanguageModel.get_peft_model(
    model, r=16, lora_alpha=32,
    target_modules=["q_proj","k_proj","v_proj","o_proj","gate_proj","up_proj","down_proj"],
    qat_scheme="int4")
```

Export: convert, then save in TorchAO PTQ format (runs in vLLM/Unsloth/etc.; also uploadable to HF):

```python
from torchao.quantization import quantize_
from torchao.quantization.qat import QATConfig
quantize_(model, QATConfig(step="convert"))

model.save_pretrained_torchao(model, "tokenizer",
    torchao_config=model._torchao_config.base_config)  # same config as QAT
from torchao.quantization import Int4WeightOnlyConfig
model.save_pretrained_torchao(model, "tokenizer", torchao_config=Int4WeightOnlyConfig())
from torchao.quantization import Int8DynamicActivationInt8WeightConfig
model.save_pretrained_torchao(model, "tokenizer",
    torchao_config=Int8DynamicActivationInt8WeightConfig())
```

`save_pretrained_torchao` without QAT is plain PTQ, e.g. dynamic float8:

```python
from torchao.quantization import PerRow, Float8DynamicActivationFloat8WeightConfig
torchao_config = Float8DynamicActivationFloat8WeightConfig(granularity=PerRow())
model.save_pretrained_torchao(torchao_config=torchao_config)
```

Mobile: QAT models export to ExecuTorch (example: `metascroy/Qwen3-4B-int8-int4-unsloth` on HF; fuller workflow was forthcoming in the snapshot).

Install (snapshot pins): `pip install --upgrade --no-cache-dir --force-reinstall unsloth unsloth_zoo` and `pip install torchao==0.14.0 fbgemm-gpu-genai==1.3.0`.

## Environment flags

Set via `os.environ[...] = "1"` (before importing Unsloth where relevant):

| Flag | Purpose |
|---|---|
| `UNSLOTH_RETURN_LOGITS` | Force returning logits (evaluation) |
| `UNSLOTH_COMPILE_DISABLE` | Disable auto compiler (debug wrong finetune results) |
| `UNSLOTH_DISABLE_FAST_GENERATION` | Disable fast generation for generic models |
| `UNSLOTH_ENABLE_LOGGING` | Auto-compiler logging: what gets compiled |
| `UNSLOTH_FORCE_FLOAT32` | On fp16 machines use fp32, not fp16 mixed precision (useful for Gemma 3) |
| `UNSLOTH_STUDIO_DISABLED` | Disable extra features |
| `UNSLOTH_COMPILE_DEBUG` | Extremely verbose `torch.compile` logs |
| `UNSLOTH_COMPILE_MAXIMUM` (`="0"`) | Maximum `torch.compile` optimizations — not recommended |
| `UNSLOTH_COMPILE_IGNORE_ERRORS` (`="1"`) | Snapshot wording: "can turn this off to enable fullgraph parsing" |
| `UNSLOTH_FULLGRAPH` (`="0"`) | Enable `torch.compile` fullgraph mode |
| `UNSLOTH_DISABLE_AUTO_UPDATES` | No forced `unsloth-zoo` updates |
| `UNSLOTH_STABLE_DOWNLOADS` | Synchronous downloads (stuck at 90–95%) |

If a model upload itself may be corrupted (unlikely), bypass Unsloth's mapping: `FastVisionModel.from_pretrained("Qwen/Qwen2-VL-7B-Instruct", use_exact_model_name=True)`.

## Continued pretraining (CPT)

Steering a base model into new domains/languages (law, medicine, under-trained languages) beyond its original trillions of tokens. Notebooks: text completion/raw text `nb/Mistral_(7B)-Text_Completion.ipynb`; learning another language `nb/Mistral_v0.3_(7B)-CPT.ipynb`. Blog: https://unsloth.ai/blog/contpretraining

Continue from a saved LoRA adapter (optimizer state resets; for optimizer state use checkpoints):

```python
from unsloth import FastLanguageModel
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="LORA_MODEL_NAME", max_seq_length=max_seq_length,
    dtype=dtype, load_in_4bit=load_in_4bit)
trainer = Trainer(...); trainer.train()
```

Train embeddings/head too — add `lm_head` and `embed_tokens` to target modules (on Colab Llama-3 8B may OOM; then add only `lm_head`), with a 2–10x smaller embedding learning rate:

```python
model = FastLanguageModel.get_peft_model(model, r=16, lora_alpha=16,
    target_modules=["q_proj","k_proj","v_proj","o_proj",
                    "gate_proj","up_proj","down_proj","lm_head","embed_tokens"])
from unsloth import UnslothTrainer, UnslothTrainingArguments
trainer = UnslothTrainer(..., args=UnslothTrainingArguments(
    ..., learning_rate=5e-5, embedding_learning_rate=5e-6))
```

## Benchmarks (snapshot)

Setup: H100/Blackwell, Alpaca dataset, batch 2, grad accum 4, rank 32, QLoRA on all linear layers. Detail: https://unsloth.ai/blog/llama3-3 and HF's https://huggingface.co/blog/unsloth-trl

| Model | VRAM | Speed vs HF+FA2 | VRAM reduction | Longer context |
|---|---|---|---|---|
| Llama 3.3 70B | 80 GB | 2x | >75% | 13x |
| Llama 3.1 8B | 80 GB | 2x | >70% | 12x |

Max context (4-bit QLoRA, rank 32, batch 1, padded sequences; gradient checkpointing + Apple CCE — more data, less VRAM):

Llama 3.1 8B Instruct — Unsloth vs HF+FA2: 8 GB: 2,972 vs OOM; 12 GB: 21,848 vs 932; 16 GB: 40,724 vs 2,551; 24 GB: 78,475 vs 5,789; 40 GB: 153,977 vs 12,264; 48 GB: 191,728 vs 15,502; 80 GB: 342,733 vs 28,454.

Llama 3.3 70B Instruct (80 GB A100): 48 GB: 12,106 vs OOM; 80 GB: 89,389 vs 6,916.

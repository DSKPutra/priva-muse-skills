# Unsloth RL detail: GSPO config example, DPO code, preference-optimization notebooks

Detail for `llms-full-reinforcement-learning.md`, from the snapshot's GSPO and DPO/ORPO/KTO pages. What GSPO is and how to enable it are in the main file.

## GSPO `GRPOConfig` example (vision model, as printed, one syntax fix)

The snapshot example was missing a comma after `report_to = "none"`; added here.

```python
training_args = GRPOConfig(
    output_dir = "vlm-grpo-unsloth",
    per_device_train_batch_size = 8,
    gradient_accumulation_steps = 4,
    learning_rate = 5e-6,
    adam_beta1 = 0.9,
    adam_beta2 = 0.99,
    weight_decay = 0.1,
    warmup_ratio = 0.1,
    lr_scheduler_type = "cosine",
    optim = "adamw_8bit",
    # beta = 0.00,
    epsilon = 3e-4,
    epsilon_high = 4e-4,
    num_generations = 8,
    max_prompt_length = 1024,
    max_completion_length = 1024,
    log_completions = False,
    max_grad_norm = 0.1,
    temperature = 0.9,
    num_train_epochs = 2, # For a quick test run, increase for full training
    report_to = "none", # Set to "wandb" if you want to log to Weights & Biases

    # GSPO is below:
    importance_sampling_level = "sequence",

    # Dr GRPO / GAPO etc
    loss_type = "dr_grpo",
)
```

Note the GSPO epsilons here (3e-4 / 4e-4) are far smaller than the GRPO/DAPO defaults (0.2 / 0.28) because sequence-level ratios are much tighter than token-level ones. Paper: arXiv 2507.18071 (Qwen/Alibaba).

## DPO code (Zephyr example)

Snapshot code, with its stray leading `python` line removed. `max_seq_length` and `YOUR_DATASET_HERE` are undefined in the source — set them (e.g. 2048 and a preference dataset with prompt/chosen/rejected).

```python
import os
os.environ["CUDA_VISIBLE_DEVICES"] = "0" # Optional set GPU device ID

from unsloth import FastLanguageModel, PatchDPOTrainer
from unsloth import is_bfloat16_supported
PatchDPOTrainer()
import torch
from transformers import TrainingArguments
from trl import DPOTrainer

model, tokenizer = FastLanguageModel.from_pretrained(
    model_name = "unsloth/zephyr-sft-bnb-4bit",
    max_seq_length = max_seq_length,
    dtype = None,
    load_in_4bit = True,
)

model = FastLanguageModel.get_peft_model(
    model,
    r = 64,
    target_modules = ["q_proj", "k_proj", "v_proj", "o_proj",
                      "gate_proj", "up_proj", "down_proj",],
    lora_alpha = 64,
    lora_dropout = 0, # Supports any, but = 0 is optimized
    bias = "none",    # Supports any, but = "none" is optimized
    # [NEW] "unsloth" uses 30% less VRAM, fits 2x larger batch sizes!
    use_gradient_checkpointing = "unsloth", # True or "unsloth" for very long context
    random_state = 3407,
    max_seq_length = max_seq_length,
)

dpo_trainer = DPOTrainer(
    model = model,
    ref_model = None,
    args = TrainingArguments(
        per_device_train_batch_size = 4,
        gradient_accumulation_steps = 8,
        warmup_ratio = 0.1,
        num_train_epochs = 3,
        fp16 = not is_bfloat16_supported(),
        bf16 = is_bfloat16_supported(),
        logging_steps = 1,
        optim = "adamw_8bit",
        seed = 42,
        output_dir = "outputs",
    ),
    beta = 0.1,
    train_dataset = YOUR_DATASET_HERE,
    # eval_dataset = YOUR_DATASET_HERE,
    tokenizer = tokenizer,
    max_length = 1024,
    max_prompt_length = 512,
)
dpo_trainer.train()
```

`PatchDPOTrainer()` must run before constructing the trainer; `ref_model = None` lets TRL derive the reference from the adapter-disabled model.

## Preference-optimization notebooks (snapshot links)

- ORPO: `colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Llama3_(8B)-ORPO.ipynb`
- DPO Zephyr: `colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Zephyr_(7B)-DPO.ipynb`
- KTO: `colab.research.google.com/drive/1MRgGtLWuZX4ypSfGguFgC-IblTvO2ivM`
- SimPO: `colab.research.google.com/drive/1Hs5oQDovOay4mFA6Y9lQhVJ8TnbFLFh2`
- GRPO: docs.unsloth.ai/unsloth-notebooks#grpo-reasoning-rl-notebooks
- Hugging Face TRL docs mention Unsloth acceleration on both the SFT trainer page (huggingface.co/docs/trl/main/en/sft_trainer) and DPO trainer page (huggingface.co/docs/trl/main/en/dpo_trainer).

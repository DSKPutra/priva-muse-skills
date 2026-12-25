# Unsloth RL detail: GRPO notebooks, GSM8K tutorial code, reward examples, saving

Detail for `llms-full-reinforcement-learning.md`, from the same docs.unsloth.ai snapshot (pages 20-21). Notebook names and links are snapshot-era — verify upstream before relying on them.

## GRPO notebook catalog (deduplicated across the RL guide, tutorial, and Standby pages)

Colab notebooks under `colab.research.google.com/github/unslothai/notebooks/blob/main/nb/` unless noted:

- `gpt-oss-(20B)-GRPO.ipynb` — gpt-oss-20b, GSPO; also the reward-hacking countermeasures notebook.
- `Qwen3_VL_(8B)-Vision-GRPO.ipynb` — Qwen3-VL-8B vision GSPO; `Qwen2_5_7B_VL_GRPO.ipynb` — Qwen2.5-VL vision GSPO.
- `Gemma3_(4B)-Vision-GRPO.ipynb` — Gemma 3 4B vision GSPO; `Gemma3_(1B)-GRPO.ipynb` — Gemma 3 1B.
- `Qwen3_(4B)-GRPO.ipynb` — Qwen3 4B, "Advanced" (proximity reward, base-model reasoning).
- `DeepSeek_R1_0528_Qwen3_(8B)_GRPO.ipynb` — DeepSeek-R1-0528-Qwen3-8B (noted for multilingual use).
- `Advanced_Llama3_2_(3B)_GRPO_LoRA.ipynb` — Llama 3.2 3B, "Advanced" LoRA.
- `Phi_4_(14B)-GRPO.ipynb`, `Qwen2.5_(3B)-GRPO.ipynb`, `Mistral_v0.3_(7B)-GRPO.ipynb`, `Llama3.1_(8B)-GRPO.ipynb`.
- The memory-efficient RL page says all GRPO notebooks then had Unsloth Standby and the other optimizations on by default; full list at docs.unsloth.ai/get-started/unsloth-notebooks.

## GSM8K tutorial data preparation

Dataset: `openai/gsm8k` ("main" split) by default; any question/answer dataset works, but the answer column must not reveal the reasoning used to derive it. The prompt forces `<reasoning>…</reasoning><answer>…</answer>` output:

```python
SYSTEM_PROMPT = """
Respond in the following format:
<reasoning>
...
</reasoning>
<answer>
...
</answer>
"""

XML_COT_FORMAT = """\
<reasoning>
{reasoning}
</reasoning>
<answer>
{answer}
</answer>
"""

import re
from datasets import load_dataset, Dataset

def extract_xml_answer(text: str) -> str:
    answer = text.split("<answer>")[-1]
    answer = answer.split("</answer>")[0]
    return answer.strip()

def extract_hash_answer(text: str) -> str | None:
    if "####" not in text:
        return None
    return text.split("####")[1].strip()

def get_gsm8k_questions(split="train") -> Dataset:
    data = load_dataset("openai/gsm8k", "main")[split]
    data = data.map(
        lambda x: {
            "prompt": [
                {"role": "system", "content": SYSTEM_PROMPT},
                {"role": "user", "content": x["question"]},
            ],
            "answer": extract_hash_answer(x["answer"]),
        }
    )
    return data

dataset = get_gsm8k_questions()
```

GSM8K answers end with `#### <number>`, which `extract_hash_answer` strips to the bare answer the reward functions compare against.

## Reward function examples

Simple arithmetic ("2 + 2" → "4"), rewards summed across functions:

- Number detected → +1; no number → -1.
- Number matches the correct answer → +3; incorrect → -3.

Email automation (inbound email → outbound email), each ±1: required keyword present; exact match to ideal response; too long → -1; recipient's name included; signature block (phone, email, address) present.

## Saving after GRPO

First save and reload the LoRA to see reasoning (`model.save_lora("grpo_saved_lora")`); the pre-save inference example shows none. Then:

```python
# 16-bit merged, local
model.save_pretrained_merged("model", tokenizer, save_method="merged_16bit")

# Push merged to Hugging Face Hub (token required)
model.push_to_hub_merged(
    "your-username/model-name", tokenizer, save_method="merged_16bit", token="your-token"
)

# GGUF for llama.cpp / Ollama
model.push_to_hub_gguf(
    "your-username/model-name",
    tokenizer,
    quantization_method=["q4_k_m", "q8_0", "q5_k_m"],
    token="your-token",
)
```

## Further reading and videos (snapshot links)

- Nathan Lambert's RLHF Book, policy-gradients chapter: rlhfbook.com/c/11-policy-gradients.html
- Yannic Kilcher's GRPO video: youtube.com/watch?v=bAWV_yrqx4w
- Unsloth 3-hour RL workshop, AI Engineer World's Fair 2025: youtube.com/watch?v=OkEGJ5G3foU; slides/material at docs.unsloth.ai/ai-engineers-2025 (also the PPO maths-derivation source).
- Docs pages named in the snapshot: supported models (docs.unsloth.ai/get-started/all-our-models), requirements (docs.unsloth.ai/get-started/beginner-start-here/unsloth-requirements), Windows install (docs.unsloth.ai/get-started/install-and-update/windows-installation), datasets guide (docs.unsloth.ai/get-started/fine-tuning-llms-guide/datasets-guide), LoRA hyperparameters (docs.unsloth.ai/get-started/fine-tuning-llms-guide/lora-hyperparameters-guide), running/saving (docs.unsloth.ai/basics/running-and-saving-models), vision RL (docs.unsloth.ai/new/vision-reinforcement-learning-vlm-rl), GRPO blog (unsloth.ai/blog/grpo), advanced GRPO notebook page (docs.unsloth.ai/basics/reinforcement-learning-guide/tutorial-train-your-own-reasoning-model-with-grpo).
- Tutorial videos: local GRPO on your own device (youtube.com/watch?v=SoPE1cUz3Hs); dataset prep + RL/GRPO basics (youtube.com/watch?t=3289s&v=bbFEYPx9Hpo); youtube.com/watch?v=juOh1afy-IE; youtube.com/watch?v=oF0_eMhzRaQ.

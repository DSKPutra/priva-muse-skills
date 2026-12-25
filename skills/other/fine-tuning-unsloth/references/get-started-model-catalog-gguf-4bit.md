# GGUF and 4-bit instruct models (Unsloth snapshot, 12 Dec 2026)

Columns: model | variant | GGUF repo | 4-bit instruct repo. Repo names are under `https://huggingface.co/unsloth/` unless a full URL is shown. `—` = no link listed in the 12 Dec 2026 snapshot, except in a “New” table where it can also mean the link repeats in the family table below. Rows in the snapshot's “New & recommended” table whose links repeat in a family table below are omitted here; the family row is the complete entry.

## New & recommended models

| Model | Variant | GGUF | Instruct 4-bit |
|---|---|---|---|
| gpt-oss | 120b | gpt-oss-120b-GGUF | gpt-oss-120b-unsloth-bnb-4bit |
| gpt-oss | 20b | gpt-oss-20b-GGUF | gpt-oss-20b-unsloth-bnb-4bit |
| Qwen3-VL | 2B-Instruct | Qwen3-VL-2B-Instruct-GGUF | Qwen3-VL-2B-Instruct-unsloth-bnb-4bit |
| Qwen3-VL | 2B-Thinking | Qwen3-VL-2B-Thinking-GGUF | Qwen3-VL-2B-Thinking-unsloth-bnb-4bit |
| Qwen3-VL | 4B-Instruct | Qwen3-VL-4B-Instruct-GGUF | Qwen3-VL-4B-Instruct-unsloth-bnb-4bit |
| Qwen3-VL | 4B-Thinking | Qwen3-VL-4B-Thinking-GGUF | Qwen3-VL-4B-Thinking-unsloth-bnb-4bit |
| Qwen3-VL | 8B-Instruct | Qwen3-VL-8B-Instruct-GGUF | Qwen3-VL-8B-Instruct-unsloth-bnb-4bit |
| Qwen3-VL | 8B-Thinking | Qwen3-VL-8B-Thinking-GGUF | Qwen3-VL-8B-Thinking-unsloth-bnb-4bit |
| Qwen3-VL | 30B-A3B-Instruct | Qwen3-VL-30B-A3B-Instruct-GGUF | — |
| Qwen3-VL | 30B-A3B-Thinking | Qwen3-VL-30B-A3B-Thinking-GGUF | — |
| Qwen3-VL | 32B-Instruct | Qwen3-VL-32B-Instruct-GGUF | Qwen3-VL-32B-Instruct-unsloth-bnb-4bit |
| Qwen3-VL | 32B-Thinking | Qwen3-VL-32B-Thinking-GGUF | Qwen3-VL-32B-Thinking-unsloth-bnb-4bit |
| Qwen3-VL | 235B-A22B-Instruct | Qwen3-VL-235B-A22B-Instruct-GGUF | — |
| Qwen3-VL | 235B-A22B-Thinking | Qwen3-VL-235B-A22B-Thinking-GGUF | — |
| Qwen3-2507 | 30B-A3B-Instruct | Qwen3-30B-A3B-Instruct-2507-GGUF | — |
| Qwen3-2507 | 30B-A3B-Thinking | Qwen3-30B-A3B-Thinking-2507-GGUF | — |
| Qwen3-2507 | 235B-A22B-Thinking | Qwen3-235B-A22B-Thinking-2507-GGUF/ | — |
| Qwen3-2507 | 235B-A22B-Instruct | Qwen3-235B-A22B-Instruct-2507-GGUF/ | — |
| Qwen3-Coder | 30B-A3B | Qwen3-Coder-30B-A3B-Instruct-GGUF | — |
| Qwen3-Coder | 480B-A35B | Qwen3-Coder-480B-A35B-Instruct-GGUF | — |
| Granite-4.0 | H-Small | granite-4.0-h-small-GGUF | granite-4.0-h-small-unsloth-bnb-4bit |
| GLM | 4.6 | GLM-4.6-GGUF | — |
| Kimi-K2-0905 | 1T | Kimi-K2-Instruct-0905-GGUF | — |
| Mistral | Magistral Small (2509) | Magistral-Small-2509-GGUF | Magistral-Small-2509-unsloth-bnb-4bit |
| Mistral | Magistral Small (2507) | Magistral-Small-2507-GGUF | Magistral-Small-2507-unsloth-bnb-4bit |
| FLUX.1 | Kontext-dev | FLUX.1-Kontext-dev-GGUF | — |
| Grok 2 | 270B | grok-2-GGUF | — |

## DeepSeek models

| Model | Variant | GGUF | Instruct 4-bit |
|---|---|---|---|
| DeepSeek-V3.1 | Terminus | DeepSeek-V3.1-Terminus-GGUF | — |
| DeepSeek-V3.1 | V3.1 | DeepSeek-V3.1-GGUF | — |
| DeepSeek-V3 | V3-0324 | DeepSeek-V3-0324-GGUF | — |
| DeepSeek-V3 | V3 | DeepSeek-V3-GGUF | — |
| DeepSeek-R1 | R1-0528 | DeepSeek-R1-0528-GGUF | — |
| DeepSeek-R1 | R1-0528-Qwen3-8B | DeepSeek-R1-0528-Qwen3-8B-GGUF | DeepSeek-R1-0528-Qwen3-8B-unsloth-bnb-4bit |
| DeepSeek-R1 | R1 | DeepSeek-R1-GGUF | — |
| DeepSeek-R1 | R1 Zero | DeepSeek-R1-Zero-GGUF | — |
| DeepSeek-R1 | Distill Llama 3 8 B | DeepSeek-R1-Distill-Llama-8B-GGUF | DeepSeek-R1-Distill-Llama-8B-unsloth-bnb-4bit |
| DeepSeek-R1 | Distill Llama 3.3 70 B | DeepSeek-R1-Distill-Llama-70B-GGUF | DeepSeek-R1-Distill-Llama-70B-bnb-4bit |
| DeepSeek-R1 | Distill Qwen 2.5 1.5 B | DeepSeek-R1-Distill-Qwen-1.5B-GGUF | DeepSeek-R1-Distill-Qwen-1.5B-unsloth-bnb-4bit |
| DeepSeek-R1 | Distill Qwen 2.5 7 B | DeepSeek-R1-Distill-Qwen-7B-GGUF | DeepSeek-R1-Distill-Qwen-7B-unsloth-bnb-4bit |
| DeepSeek-R1 | Distill Qwen 2.5 14 B | DeepSeek-R1-Distill-Qwen-14B-GGUF | DeepSeek-R1-Distill-Qwen-14B-unsloth-bnb-4bit |
| DeepSeek-R1 | Distill Qwen 2.5 32 B | DeepSeek-R1-Distill-Qwen-32B-GGUF | DeepSeek-R1-Distill-Qwen-32B-bnb-4bit |

## Llama models

| Model | Variant | GGUF | Instruct 4-bit |
|---|---|---|---|
| Llama 4 | Scout 17 B-16 E | Llama-4-Scout-17B-16E-Instruct-GGUF | Llama-4-Scout-17B-16E-Instruct-unsloth-bnb-4bit |
| Llama 4 | Maverick 17 B-128 E | Llama-4-Maverick-17B-128E-Instruct-GGUF | — |
| Llama 3.3 | 70 B | Llama-3.3-70B-Instruct-GGUF | Llama-3.3-70B-Instruct-bnb-4bit |
| Llama 3.2 | 1 B | Llama-3.2-1B-Instruct-GGUF | Llama-3.2-1B-Instruct-bnb-4bit |
| Llama 3.2 | 3 B | Llama-3.2-3B-Instruct-GGUF | Llama-3.2-3B-Instruct-bnb-4bit |
| Llama 3.2 | 11 B Vision | — | Llama-3.2-11B-Vision-Instruct-unsloth-bnb-4bit |
| Llama 3.2 | 90 B Vision | — | Llama-3.2-90B-Vision-Instruct-bnb-4bit |
| Llama 3.1 | 8 B | Llama-3.1-8B-Instruct-GGUF | Meta-Llama-3.1-8B-Instruct-bnb-4bit |
| Llama 3.1 | 70 B | — | Meta-Llama-3.1-70B-Instruct-bnb-4bit |
| Llama 3.1 | 405 B | — | Meta-Llama-3.1-405B-Instruct-bnb-4bit |
| Llama 3 | 8 B | — | llama-3-8b-Instruct-bnb-4bit |
| Llama 3 | 70 B | — | llama-3-70b-bnb-4bit |
| Llama 2 | 7 B | — | llama-2-7b-chat-bnb-4bit |
| Llama 2 | 13 B | — | llama-2-13b-bnb-4bit |
| CodeLlama | 7 B | — | codellama-7b-bnb-4bit |
| CodeLlama | 13 B | — | codellama-13b-bnb-4bit |
| CodeLlama | 34 B | — | codellama-34b-bnb-4bit |

## Gemma models

| Model | Variant | GGUF | Instruct 4-bit |
|---|---|---|---|
| Gemma 3n | E2B | gemma-3n-E2B-it-GGUF | gemma-3n-E2B-it-unsloth-bnb-4bit |
| Gemma 3n | E4B | gemma-3n-E4B-it-GGUF | gemma-3n-E4B-it-unsloth-bnb-4bit |
| Gemma 3 | 270M | gemma-3-270m-it-GGUF | gemma-3-270m-it |
| Gemma 3 | 1 B | gemma-3-1b-it-GGUF | gemma-3-1b-it-unsloth-bnb-4bit |
| Gemma 3 | 4 B | gemma-3-4b-it-GGUF | gemma-3-4b-it-unsloth-bnb-4bit |
| Gemma 3 | 12 B | gemma-3-12b-it-GGUF | gemma-3-12b-it-unsloth-bnb-4bit |
| Gemma 3 | 27 B | gemma-3-27b-it-GGUF | gemma-3-27b-it-unsloth-bnb-4bit |
| MedGemma | 4 B (vision) | medgemma-4b-it-GGUF | medgemma-4b-it-unsloth-bnb-4bit |
| MedGemma | 27 B (vision) | medgemma-27b-it-GGUF | medgemma-27b-text-it-unsloth-bnb-4bit |
| Gemma 2 | 2 B | gemma-2-it-GGUF | gemma-2-2b-it-bnb-4bit |
| Gemma 2 | 9 B | — | gemma-2-9b-it-bnb-4bit |
| Gemma 2 | 27 B | — | gemma-2-27b-it-bnb-4bit |

## Qwen models

| Model | Variant | GGUF | Instruct 4-bit |
|---|---|---|---|
| Qwen 3 | 0.6 B | Qwen3-0.6B-GGUF | Qwen3-0.6B-unsloth-bnb-4bit |
| Qwen 3 | 1.7 B | Qwen3-1.7B-GGUF | Qwen3-1.7B-unsloth-bnb-4bit |
| Qwen 3 | 4 B | Qwen3-4B-GGUF | Qwen3-4B-unsloth-bnb-4bit |
| Qwen 3 | 8 B | Qwen3-8B-GGUF | Qwen3-8B-unsloth-bnb-4bit |
| Qwen 3 | 14 B | Qwen3-14B-GGUF | Qwen3-14B-unsloth-bnb-4bit |
| Qwen 3 | 30 B-A3B | Qwen3-30B-A3B-GGUF | Qwen3-30B-A3B-bnb-4bit |
| Qwen 3 | 32 B | Qwen3-32B-GGUF | Qwen3-32B-unsloth-bnb-4bit |
| Qwen 3 | 235 B-A22B | Qwen3-235B-A22B-GGUF | — |
| Qwen 2.5 Omni | 3 B | Qwen2.5-Omni-3B-GGUF | — |
| Qwen 2.5 Omni | 7 B | Qwen2.5-Omni-7B-GGUF | — |
| Qwen 2.5 VL | 3 B | Qwen2.5-VL-3B-Instruct-GGUF | Qwen2.5-VL-3B-Instruct-unsloth-bnb-4bit |
| Qwen 2.5 VL | 7 B | Qwen2.5-VL-7B-Instruct-GGUF | Qwen2.5-VL-7B-Instruct-unsloth-bnb-4bit |
| Qwen 2.5 VL | 32 B | Qwen2.5-VL-32B-Instruct-GGUF | Qwen2.5-VL-32B-Instruct-unsloth-bnb-4bit |
| Qwen 2.5 VL | 72 B | Qwen2.5-VL-72B-Instruct-GGUF | Qwen2.5-VL-72B-Instruct-unsloth-bnb-4bit |
| Qwen 2.5 | 0.5 B | — | Qwen2.5-0.5B-Instruct-bnb-4bit |
| Qwen 2.5 | 1.5 B | — | Qwen2.5-1.5B-Instruct-bnb-4bit |
| Qwen 2.5 | 3 B | — | Qwen2.5-3B-Instruct-bnb-4bit |
| Qwen 2.5 | 7 B | — | Qwen2.5-7B-Instruct-bnb-4bit |
| Qwen 2.5 | 14 B | — | Qwen2.5-14B-Instruct-bnb-4bit |
| Qwen 2.5 | 32 B | — | Qwen2.5-32B-Instruct-bnb-4bit |
| Qwen 2.5 | 72 B | — | Qwen2.5-72B-Instruct-bnb-4bit |
| Qwen 2.5 Coder (128 K) | 0.5 B | Qwen2.5-Coder-0.5B-Instruct-128K-GGUF | Qwen2.5-Coder-0.5B-Instruct-bnb-4bit |
| Qwen 2.5 Coder (128 K) | 1.5 B | Qwen2.5-Coder-1.5B-Instruct-128K-GGUF | Qwen2.5-Coder-1.5B-Instruct-bnb-4bit |
| Qwen 2.5 Coder (128 K) | 3 B | Qwen2.5-Coder-3B-Instruct-128K-GGUF | Qwen2.5-Coder-3B-Instruct-bnb-4bit |
| Qwen 2.5 Coder (128 K) | 7 B | Qwen2.5-Coder-7B-Instruct-128K-GGUF | Qwen2.5-Coder-7B-Instruct-bnb-4bit |
| Qwen 2.5 Coder (128 K) | 14 B | Qwen2.5-Coder-14B-Instruct-128K-GGUF | Qwen2.5-Coder-14B-Instruct-bnb-4bit |
| Qwen 2.5 Coder (128 K) | 32 B | Qwen2.5-Coder-32B-Instruct-128K-GGUF | Qwen2.5-Coder-32B-Instruct-bnb-4bit |
| QwQ | 32 B | QwQ-32B-GGUF | QwQ-32B-unsloth-bnb-4bit |
| QVQ (preview) | 72 B | — | QVQ-72B-Preview-bnb-4bit |
| Qwen 2 (chat) | 1.5 B | — | Qwen2-1.5B-Instruct-bnb-4bit |
| Qwen 2 (chat) | 7 B | — | Qwen2-7B-Instruct-bnb-4bit |
| Qwen 2 (chat) | 72 B | — | Qwen2-72B-Instruct-bnb-4bit |
| Qwen 2 VL | 2 B | — | Qwen2-VL-2B-Instruct-unsloth-bnb-4bit |
| Qwen 2 VL | 7 B | — | Qwen2-VL-7B-Instruct-unsloth-bnb-4bit |
| Qwen 2 VL | 72 B | — | Qwen2-VL-72B-Instruct-bnb-4bit |

## Mistral models

| Model | Variant | GGUF | Instruct 4-bit |
|---|---|---|---|
| Mistral Small | 3.2-24 B (2506) | Mistral-Small-3.2-24B-Instruct-2506-GGUF | Mistral-Small-3.2-24B-Instruct-2506-unsloth-bnb-4bit |
| Mistral Small | 3.1-24 B (2503) | Mistral-Small-3.1-24B-Instruct-2503-GGUF | Mistral-Small-3.1-24B-Instruct-2503-unsloth-bnb-4bit |
| Mistral Small | 3-24 B (2501) | Mistral-Small-24B-Instruct-2501-GGUF | Mistral-Small-24B-Instruct-2501-unsloth-bnb-4bit |
| Magistral | Small-24 B (2506) | Magistral-Small-2506-GGUF | Magistral-Small-2506-unsloth-bnb-4bit |
| Devstral | Small-24 B (2507) | Devstral-Small-2507-GGUF | Devstral-Small-2507-unsloth-bnb-4bit |
| Devstral | Small-24 B (2505) | Devstral-Small-2505-GGUF | Devstral-Small-2505-unsloth-bnb-4bit |
| Pixtral | 12 B (2409) | — | Pixtral-12B-2409-bnb-4bit |
| Mistral Small | 2409-22 B | — | Mistral-Small-Instruct-2409-bnb-4bit |
| Mistral NeMo | 12 B (2407) | Mistral-Nemo-Instruct-2407-GGUF | Mistral-Nemo-Instruct-2407-bnb-4bit |
| Mistral Large | 2407 | — | Mistral-Large-Instruct-2407-bnb-4bit |
| Mistral 7 B | v0.3 | — | mistral-7b-instruct-v0.3-bnb-4bit |
| Mistral 7 B | v0.2 | — | mistral-7b-instruct-v0.2-bnb-4bit |
| Mixtral | 8 × 7 B | — | Mixtral-8x7B-Instruct-v0.1-unsloth-bnb-4bit |

## Phi models

| Model | Variant | GGUF | Instruct 4-bit |
|---|---|---|---|
| Phi-4 | Reasoning-plus | Phi-4-reasoning-plus-GGUF | Phi-4-reasoning-plus-unsloth-bnb-4bit |
| Phi-4 | Reasoning | Phi-4-reasoning-GGUF | phi-4-reasoning-unsloth-bnb-4bit |
| Phi-4 | Mini-Reasoning | Phi-4-mini-reasoning-GGUF | Phi-4-mini-reasoning-unsloth-bnb-4bit |
| Phi-4 | Phi-4 (instruct) | phi-4-GGUF | phi-4-unsloth-bnb-4bit |
| Phi-4 | mini (instruct) | Phi-4-mini-instruct-GGUF | Phi-4-mini-instruct-unsloth-bnb-4bit |
| Phi-3.5 | mini | — | Phi-3.5-mini-instruct-bnb-4bit |
| Phi-3 | mini | — | Phi-3-mini-4k-instruct-bnb-4bit |
| Phi-3 | medium | — | Phi-3-medium-4k-instruct-bnb-4bit |

## Other (GLM, Orpheus, Smol, Llava etc.) models

| Model | Variant | GGUF | Instruct 4-bit |
|---|---|---|---|
| GLM | 4.5-Air | GLM-4.5-Air-GGUF | — |
| GLM | 4.5 | GLM-4.5-GGUF | — |
| GLM | 4-32B-0414 | GLM-4-32B-0414-GGUF | — |
| Hunyuan | A13B | Hunyuan-A13B-Instruct-GGUF | — |
| Orpheus | 0.1-ft (3B) | https://app.gitbook.com/o/HpyELzcNe0topgVLGCZY/s/xhOjnexMCB3dmuQFQ2Zq/ | orpheus-3b-0.1-ft-unsloth-bnb-4bit |
| LLava | 1.5 (7 B) | — | llava-1.5-7b-hf-bnb-4bit |
| LLava | 1.6 Mistral (7 B) | — | llava-v1.6-mistral-7b-hf-bnb-4bit |
| TinyLlama | Chat | — | tinyllama-chat-bnb-4bit |
| SmolLM 2 | 135 M | SmolLM2-135M-Instruct-GGUF | SmolLM2-135M-Instruct-bnb-4bit |
| SmolLM 2 | 360 M | SmolLM2-360M-Instruct-GGUF | SmolLM2-360M-Instruct-bnb-4bit |
| SmolLM 2 | 1.7 B | SmolLM2-1.7B-Instruct-GGUF | SmolLM2-1.7B-Instruct-bnb-4bit |
| Zephyr-SFT | 7 B | — | zephyr-sft-bnb-4bit |
| Yi | 6 B (v1.5) | — | Yi-1.5-6B-bnb-4bit |
| Yi | 6 B (v1.0) | — | yi-6b-bnb-4bit |
| Yi | 34 B (chat) | — | yi-34b-chat-bnb-4bit |
| Yi | 34 B (base) | — | yi-34b-bnb-4bit |

# Models A detail: upload inventories, quant tables, benchmarks

Detail split from `llms-full-models-a.md` (Unsloth docs snapshot, pages 33–40). Sizes and scores are as of that snapshot; verify on Hugging Face / upstream before downloading or quoting.

## Qwen3-VL upload inventory

Repo pattern `unsloth/Qwen3-VL-<size>-<Instruct|Thinking>` with suffix `-GGUF` (Dynamic GGUF), `-unsloth-bnb-4bit`, or none (16-bit).

- GGUF: 2B, 4B, 8B, 30B-A3B, 32B, 235B-A22B — each Instruct and Thinking.
- 4-bit BnB: 2B, 4B, 8B, 32B only (no 30B/235B MoE) — each Instruct and Thinking.
- 16-bit: 2B-Instruct (no 2B-Thinking listed), 4B, 8B, 30B-A3B, 32B, 235B-A22B Instruct+Thinking.

## Granite 4.0 upload inventory

Collection: https://huggingface.co/collections/unsloth/granite-40-68ddf64b4a8717dc22a9322d

- Dynamic GGUF (`-GGUF` suffix): granite-4.0-h-350m, granite-4.0-350m, granite-4.0-h-1b, granite-4.0-1b, granite-4.0-h-small, granite-4.0-h-tiny, granite-4.0-h-micro, granite-4.0-micro.
- Dynamic 4-bit BnB (`-unsloth-bnb-4bit`): h-micro, micro only. FP8 Dynamic (`-FP8-Dynamic`): h-small, h-tiny.
- 16-bit Instruct (no suffix): same eight names as GGUF list.
- Roles: Nano/H-Nano 350M+1B on-device/edge; H-Small MoE 32B/9B active, enterprise, long-context sessions on entry GPUs like L40S; H-Tiny MoE 7B/1B active, fast/cheap high-volume; H-Micro dense 3B local/edge; Micro dense 3B fallback when Mamba2 is not fully supported.

## GLM-4.6 quant table (`unsloth/GLM-4.6-GGUF`)

| MoE bits | Quant | Disk | Detail bits |
|---|---|---|---|
| 1.66 | TQ1_0 | 84 GB | 1.92/1.56 |
| 1.78 | UD-IQ1_S | 96 GB | 2.06/1.56 |
| 1.93 | UD-IQ1_M | 107 GB | 2.5/2.06/1.56 |
| 2.42 | UD-IQ2_XXS | 115 GB | 2.5/2.06 |
| 2.71 | UD-Q2_K_XL | 135 GB | 3.5/2.5 |
| 3.12 | UD-IQ3_XXS | 145 GB | 3.5/2.06 |
| 3.5 | UD-Q3_K_XL | 158 GB | 4.5/3.5 |
| 4.5 | UD-Q4_K_XL | 204 GB | 5.5/4.5 |
| 5.5 | UD-Q5_K_XL | 252 GB | 6.5/5.5 |

The GLM page also mentions IQ4_NL (ARM) and Q4_1 (Apple) quants but links them under DeepSeek-V3.1-GGUF — likely a copy error in the snapshot; check the GLM repo tree.

## DeepSeek-V3.1 quant table (`unsloth/DeepSeek-V3.1-GGUF`, Terminus in `-Terminus-GGUF`)

| MoE bits | Quant | Disk | Detail bits |
|---|---|---|---|
| 1.66 | TQ1_0 | 170 GB | 1.92/1.56 |
| 1.78 | UD-IQ1_S | 185 GB | 2.06/1.56 |
| 1.93 | UD-IQ1_M | 200 GB | 2.5/2.06/1.56 |
| 2.42 | UD-IQ2_XXS | 216 GB | 2.5/2.06 |
| 2.71 | UD-Q2_K_XL | 251 GB | 3.5/2.5 |
| 3.12 | UD-IQ3_XXS | 273 GB | 3.5/2.06 |
| 3.5 | UD-Q3_K_XL | 296 GB | 4.5/3.5 |
| 4.5 | UD-Q4_K_XL | 384 GB | 5.5/4.5 |
| 5.5 | UD-Q5_K_XL | 481 GB | 6.5/5.5 |

Also uploaded: IQ4_NL (faster ARM), Q4_1 (faster Apple), BF16 (`unsloth/DeepSeek-V3.1-BF16`), original FP8 (`unsloth/DeepSeek-V3.1`). Dynamic 3-bit scored 75.6% on Aider Polyglot (10 Sep 2025 update).

## Qwen3-Coder-480B-A35B benchmarks (official, full BF16; snapshot)

Scores are for the full BF16 checkpoint (960 GB); MoE offload tricks still apply to the Q8/BF16 uploads.

Agentic coding — Qwen3-Coder-480B / Kimi-K2 / DeepSeek-V3-0324 / Claude 4 Sonnet / GPT-4.1:
Terminal-Bench 37.5/30.0/2.5/35.5/25.3; SWE-bench Verified OpenHands 500 turns 69.6/–/–/70.4/–; 100 turns 67.0/65.4/38.8/68.0/48.6; private scaffolding –/65.8/–/72.7/63.8; SWE-bench Live 26.3/22.3/13.0/27.7/–; Multilingual 54.7/47.3/13.0/53.3/31.5; Multi-SWE mini 25.8/19.8/7.5/24.8/–; flash 27.0/20.7/–/25.0/–; Aider-Polyglot 61.8/60.0/56.9/56.4/52.4; Spider2 31.1/25.2/12.8/31.1/16.5.

Agentic browser use — same column order:
WebArena 49.9/47.4/40.0/51.1/44.3; Mind2Web 55.8/42.7/36.0/47.4/49.6.

Agentic tool use — Qwen / Kimi-K2 / DeepSeek-V3 / Claude Sonnet-4 / GPT-4.1:
BFCL-v3 68.7/65.2/56.9/73.3/62.9; TAU-Bench Retail 77.5/70.7/59.1/80.5/–; TAU-Bench Airline 60.0/53.5/40.0/60.0/–.

# Models C detail: GGUF quant tables and GPU layer offload

Detail for `llms-full-models-c.md`, from the docs.unsloth.ai snapshot (pages 48–55). Verify repos and sizes upstream before relying on them; several snapshot numbers contradict each other, flagged inline. "Details" is the per-layer bit mix (non-MoE/MoE) as printed.

## Llama 4 Scout (109B, `unsloth/Llama-4-Scout-17B-16E-Instruct-GGUF`)

Full unquantized 113 GB. Calibration ~250K tokens. Best results at 2.42-bit IQ2_XXS or larger.

| MoE bits | Type | Disk | Details |
|---|---|---|---|
| 1.78 | IQ1_S | 33.8 GB | 2.06/1.56 bit |
| 1.93 | IQ1_M | 35.4 GB | 2.5/2.06/1.56 |
| 2.42 | IQ2_XXS | 38.6 GB | 2.5/2.06 bit |
| 2.71 | Q2_K_XL | 42.2 GB | 3.5/2.5 bit |
| 3.5 | Q3_K_XL | 52.9 GB | 4.5/3.5 bit |
| 4.5 | Q4_K_XL | 65.6 GB | 5.5/4.5 bit |

Also: `unsloth/Llama-4-Scout-17B-16E-Instruct-unsloth-dynamic-bnb-4bit` (vision/router/some layers unquantized), `-unsloth-bnb-4bit`, and `-unsloth-bnb-8bit`.

## Llama 4 Maverick (402B, `unsloth/Llama-4-Maverick-17B-128E-Instruct-GGUF`)

Full 422 GB. Calibration ~1M tokens. MoE layers 1, 3, 45 could not be calibrated and were left at 3/4 bit.

| MoE bits | Type | Disk |
|---|---|---|
| 1.78 | IQ1_S | 122 GB |
| 1.93 | IQ1_M | 128 GB |
| 2.42 | IQ2_XXS | 140 GB |
| 2.71 | Q2_K_XL | 151 GB (printed "151B" in snapshot) |
| 3.5 | Q3_K_XL | 193 GB |
| 4.5 | Q4_K_XL | 243 GB |

## Kimi K2 (1T, `unsloth/Kimi-K2-Instruct-GGUF`; 0905: `unsloth/Kimi-K2-Instruct-0905-GGUF`)

Full/Q8 1.09 TB (needs ~8×H200). Recommended balance: UD-Q2_K_XL. Also `unsloth/Kimi-K2-Instruct-BF16`. Snapshot inconsistency: the intro calls the 245 GB quant "1.8-bit" (the table's 1.66-bit TQ1_0) and a download comment calls UD-TQ1_0 281 GB (the table's IQ1_S size) — trust the table/repo.

| MoE bits | Type | Disk | Details |
|---|---|---|---|
| 1.66 | UD-TQ1_0 | 245 GB | 1.92/1.56 bit |
| 1.78 | UD-IQ1_S | 281 GB | 2.06/1.56 bit |
| 1.93 | UD-IQ1_M | 304 GB | 2.5/2.06/1.56 |
| 2.42 | UD-IQ2_XXS | 343 GB | 2.5/2.06 bit |
| 2.71 | UD-Q2_K_XL | 381 GB | 3.5/2.5 bit |
| 3.12 | UD-IQ3_XXS | 417 GB | 3.5/2.06 bit |
| 3.5 | UD-Q3_K_XL | 452 GB | 4.5/3.5 bit |
| 4.5 | UD-Q4_K_XL | 588 GB | 5.5/4.5 bit |
| 5.5 | UD-Q5_K_XL | 732 GB | 6.5/5.5 bit |

## Grok 2 (270B, `unsloth/grok-2-GGUF`)

Full precision 539 GB; 8-bit ~300 GB. Recommended UD-Q2_K_XL or above. Snapshot inconsistency: intro/tutorial call the 3-bit Q3_K_XL 118 GB, the table says 126 GB — check the repo.

| MoE bits | Type | Disk | Details |
|---|---|---|---|
| 1.66 | TQ1_0 | 81.8 GB | 1.92/1.56 bit |
| 1.78 | IQ1_S | 88.9 GB | 2.06/1.56 bit |
| 1.93 | IQ1_M | 94.5 GB | 2.5/2.06/1.56 |
| 2.42 | IQ2_XXS | 99.3 GB | 2.5/2.06 bit |
| 2.71 | Q2_K_XL | 112 GB | 3.5/2.5 bit |
| 3.12 | IQ3_XXS | 117 GB | 3.5/2.06 bit |
| 3.5 | Q3_K_XL | 126 GB | 4.5/3.5 bit |
| 4.5 | Q4_K_XL | 155 GB | 5.5/4.5 bit |
| 5.5 | Q5_K_XL | 191 GB | 6.5/5.5 bit |

## DeepSeek-V3-0324 (671B, `unsloth/DeepSeek-V3-0324-GGUF`)

Original float8 715 GB; Q4_K_M ~404 GB. Suggested: 2.71-bit Q2_K_XL, 2.42-bit also works well. Snapshot inconsistencies: text says the 1.78-bit quant is ~151 GB vs 173 GB in the table; the download snippet uses repo `unsloth/DeepSeek-V3-0324-GGUF-UD` while table links use `DeepSeek-V3-0324-GGUF` — check which repo exists before downloading.

| MoE bits | Type | Disk | Accuracy | Details |
|---|---|---|---|---|
| 1.78 | IQ1_S | 173 GB | Ok | 2.06/1.56 bit |
| 1.93 | IQ1_M | 183 GB | Fair | 2.5/2.06/1.56 |
| 2.42 | IQ2_XXS | 203 GB | Suggested | 2.5/2.06 bit |
| 2.71 | Q2_K_XL | 231 GB | Suggested | 3.5/2.5 bit |
| 3.5 | Q3_K_XL | 320 GB | Great | 4.5/3.5 bit |
| 4.5 | Q4_K_XL | 406 GB | Best | 5.5/4.5 bit |

## DeepSeek-R1 (671B, `unsloth/DeepSeek-R1-GGUF`)

| MoE bits | Type | Disk | Accuracy | Details |
|---|---|---|---|---|
| 1.58 | UD-IQ1_S | 131 GB | Fair | MoE all 1.56 bit; `down_proj` mix 2.06/1.56 |
| 1.73 | UD-IQ1_M | 158 GB | Good | MoE all 1.56 bit; `down_proj` 2.06 bit |
| 2.22 | UD-IQ2_XXS | 183 GB | Better | MoE all 2.06 bit; `down_proj` mix 2.5/2.06 |
| 2.51 | UD-Q2_K_XL | 212 GB | Best | MoE all 2.5 bit; `down_proj` mix 3.5/2.5 |

## Devstral and QwQ-32B uploads (no quant tables in snapshot)

- Devstral-Small-2507: `unsloth/Devstral-Small-2507-GGUF`, `unsloth/Devstral-Small-2507-unsloth-bnb-4bit`; 2505 equivalents with `2505`. `UD` prefix = dynamic quant; non-UD still uses the calibration dataset. Tutorial quant: UD-Q4_K_XL, plus `mmproj-F16` for experimental vision.
- QwQ-32B: `unsloth/QwQ-32B-GGUF` (tutorial Q4_K_M), `unsloth/QwQ-32B-unsloth-bnb-4bit` (dynamic 4-bit), `unsloth/QwQ-32B-bnb-4bit`, `unsloth/QwQ-32B` (16-bit).

## GPU layer offload for 61-layer DeepSeek models

`--n-gpu-layers` values after rounding down; reduce by 1 if out of memory. On a 128 GB unified-memory Mac, ~59 layers, reducing if it OOMs.

DeepSeek-R1:

| Quant | File | 24 GB GPU | 80 GB GPU | 2×80 GB |
|---|---|---|---|---|
| 1.58 bit | 131 GB | 7 | 33 | all 61 |
| 1.73 bit | 158 GB | 5 | 26 | 57 |
| 2.22 bit | 183 GB | 4 | 22 | 49 |
| 2.51 bit | 212 GB | 2 | 19 | 32 |

DeepSeek-V3-0324 (snapshot reuses R1-style bit labels that don't match its quant table above):

| Quant | File | 24 GB GPU | 80 GB GPU | 2×80 GB |
|---|---|---|---|---|
| 1.73 bit | 173 GB | 5 | 25 | 56 |
| 2.22 bit | 183 GB | 4 | 22 | 49 |
| 2.51 bit | 212 GB | 2 | 19 | 32 |

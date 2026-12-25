# Gemma 3 / 3n detail: uploads, float16 fixes, MatFormer

Detail for `llms-full-models-b.md`, from the docs.unsloth.ai snapshot (pages 41–42). Verify repos upstream before relying on them.

## Gemma 3 uploads (all under `unsloth/`, optimal configs)

GGUF: `unsloth/gemma-3-270m-it-GGUF`, `gemma-3-1b-it-GGUF`, `gemma-3-4b-it-GGUF`, `gemma-3-12b-it-GGUF`, `gemma-3-27b-it-GGUF`.
Dynamic 4-bit instruct: `gemma-3-270m-it-unsloth-bnb-4bit`, `gemma-3-1b-it-bnb-4bit`, `gemma-3-4b-it-bnb-4bit`, `gemma-3-27b-it-bnb-4bit`. The snapshot's 12B 4-bit cell links to `gemma-3-27b-it-unsloth-bnb-4bit` — that looks like a copy error; check Hugging Face for the real 12B repo.
16-bit instruct: `gemma-3-270m-it`, `gemma-3-1b`, `gemma-3-4b`, `gemma-3-12b`, `gemma-3-27b`.
Collection: https://huggingface.co/collections/unsloth/gemma-3-67d12b7e8816ec6efa7e4e5b

## Gemma 3n uploads (instruct)

Dynamic 2.0 GGUF (text only): `unsloth/gemma-3n-E2B-it-GGUF`, `gemma-3n-E4B-it-GGUF`.
Dynamic 4-bit (fine-tune): `gemma-3n-E2B-it-unsloth-bnb-4bit`, `gemma-3n-E4B-it-unsloth-bnb-4bit`.
16-bit: `gemma-3n-E2B-it`, `gemma-3n-E4B-it`.
All uploads incl. base: https://huggingface.co/collections/unsloth/gemma-3n-685d3874830e49e1c93f9339

## Why float16 breaks Gemma 3, and Unsloth's fix

On float16-only GPUs (Tesla T4, RTX 20 series, V100) gradients and activations become infinity in mixed precision: Gemma 3 (1B–27B) activations exceed float16's maximum of 65504. Bfloat16 (RTX 30 series and up, A100, H100) reaches ~10^38, so newer GPUs do not hit this. Float32 is not the answer — its matrix multiplications run 4–10x slower.

Unsloth's three-part fix: (1) keep intermediate activations in bfloat16 (float32 would use 2x VRAM/RAM; via async gradient checkpointing); (2) do matrix multiplies in float16 with tensor cores, manually upcasting/downcasting without PyTorch mixed-precision autocast; (3) upcast operations that need no matmul (layernorms) to float32.

## Gemma 3n GGUF fixes

Two Ollama-specific GGUF issues were fixed with Michael (Ollama) and Xuan-Son Nguyen (Hugging Face); redownload old quants: (1) `add_shared_kv_layers` was encoded as float32, awkward to decode in Ollama — changed to uint32 (llama.cpp PR 14450, https://github.com/ggml-org/llama.cpp/pull/14450). (2) The `per_layer_token_embd` layer was made Q8_0 in all quants because lower precision errored in Ollama, at a size cost; later testing (Matt/WBB2500) confirmed Q4_0, Q4_1, Q5_0 and Q5_1 embeddings also work in Ollama, so the small 2/3/4-bit quants shrank again and no longer need Q8_0.

## Gemma 3n infinities: Conv2D weights

Gemma 3n does not have Gemma 3's activation-range issue, yet still produced infinities on FP16 GPUs. Plotting absolute maximum weight entries showed Conv2D convolutional weights are much larger than the rest, e.g. `msfa.ffn.pw_proj.conv.weight` max 98.0, `blocks.2.21.attn.key.down_conv.weight` 37.0, `blocks.2.32.pw_exp.conv.weight` 34.75, `blocks.2.30.pw_exp.conv.weight` and `blocks.2.34.pw_exp.conv.weight` 33.75. Hypothesis: during Conv2D, large weights multiply and sum and by chance exceed 65504; bfloat16 is unaffected.

Fix: instead of upcasting all Conv2D weights to float32 (more VRAM), use autocast on the fly to upcast weights and inputs to float32 so accumulation happens in float32 inside the matmul, without storing upcast weights.

## Gradient checkpointing and large initial loss

Gemma 3n's vision encoder reuses hidden states, which prevents applying Unsloth's gradient checkpointing to the vision encoder (it would have cut VRAM significantly); Unsloth's automatic compiler still optimizes the model.

Fine-tuning loss starts large, around 6–7, then drops quickly. Unsloth's hypothesis: multimodal models generally behave this way — Llama 3.2 Vision starts at 3–4, Pixtral around 8, Qwen 2.5 VL around 4, and a quantized Qwen 2.5 VL 72B showed perplexity around 30 while performing fine; Gemma 3n's added audio may amplify the starting loss. An implementation bug was considered unlikely since inference works.

## MatFormer architecture

Gemma 3n uses Matryoshka Transformer (MatFormer, https://arxiv.org/abs/2310.07707): each block nests FFNs of progressively smaller sizes (typically S, S/2, S/4, S/8), and training randomly forwards inputs through sub-blocks so each learns equally. At inference you can pick a smaller sub-block per layer — or mix and match sizes across layers, even per input — getting most of the large model's performance at a fraction of the size, with exponentially many sub-models from one training run. Per-layer embeddings can be cached to cut inference memory. The E2B model is a sub-network inside the E4B (5.44B total) obtained by per-layer-embedding caching plus skipping the audio and vision components for text-only use. Model overview: https://ai.google.dev/gemma/docs/gemma-3n

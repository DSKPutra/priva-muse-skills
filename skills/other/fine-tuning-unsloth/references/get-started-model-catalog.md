# Unsloth model catalog (snapshot)

Hugging Face GGUF, 4-bit, 16-bit, and base-model repo names extracted from the upstream docs.unsloth.ai snapshot installed 12 Dec 2026. It is a snapshot, not a live list: verify availability upstream before relying on a repo name. The full tables are in the detail files at the end; this file is the index, the naming rules, and the known errors.

All repos are under `https://huggingface.co/unsloth/` unless a full URL is shown. The GGUFs are [Dynamic](https://docs.unsloth.ai/basics/unsloth-dynamic-2.0-ggufs) GGUFs.

## Choosing a format

- **GGUF** — run the model in tools like Ollama, Open WebUI, and llama.cpp.
- **Instruct 4-bit** (safetensors) — inference or fine-tuning.
- **Instruct 16-bit** — inference or fine-tuning. The snapshot text also mentions 8-bit instruct models, but lists no 8-bit rows.
- **Base 16-bit / 4-bit** — usually used for fine-tuning.

## Repo naming — do not guess

Most names follow `<Model>-GGUF`, `<Model>-unsloth-bnb-4bit` or `<Model>-bnb-4bit`, and the plain `<Model>` for 16-bit, but both 4-bit suffixes are in use, capitalisation varies (`Phi-4-reasoning-GGUF` vs `phi-4-reasoning-unsloth-bnb-4bit`, `Qwen3-…` vs `gemma-3-…`), and some names break the pattern entirely: Gemma 3 270M's 4-bit repo is plain `gemma-3-270m-it` with no suffix; MedGemma 27B's GGUF is `medgemma-27b-it-GGUF` but its 4-bit repo is `medgemma-27b-text-it-unsloth-bnb-4bit`; Gemma 2 2B's GGUF is `gemma-2-it-GGUF`. Take the exact name from the detail files.

## Known upstream errors in this snapshot

- The 16-bit Gemma 3n table swaps the E2B/E4B links: the E2B row points to `gemma-3n-E4B-it` and the E4B row to `gemma-3n-E2B-it`.
- Qwen3-30B-A3B-Base 4-bit is named both `Qwen3-30B-A3B-Base-bnb-4bit` (new-models table) and `Qwen3-30B-A3B-Base-unsloth-bnb-4bit` (Qwen family table); both are kept in the base detail file.
- The Llama 4 Scout base 4-bit link in the new-models table points at the instruct repo `Llama-4-Scout-17B-16E-Instruct-unsloth-bnb-4bit`; the Llama family table lists no Scout base 4-bit repo.
- The Orpheus GGUF link points at GitBook (`https://app.gitbook.com/o/HpyELzcNe0topgVLGCZY/s/xhOjnexMCB3dmuQFQ2Zq/`), not Hugging Face; its 4-bit repo is `orpheus-3b-0.1-ft-unsloth-bnb-4bit`.

## What the snapshot calls new & recommended

These labels are as of the 12 Dec 2026 snapshot. In the detail files a model normally appears once, in its family table where one exists, so a model named here may not have a separate “new” row there; the contradictory entries noted above are the exception.

- **GGUF + 4-bit:** [gpt-oss](https://docs.unsloth.ai/models/gpt-oss-how-to-run-and-fine-tune) 120b, 20b; [DeepSeek-V3.1](https://docs.unsloth.ai/models/deepseek-v3.1-how-to-run-locally) Terminus and V3.1 (GGUF only); [Qwen3-VL](https://docs.unsloth.ai/models/qwen3-vl-how-to-run-and-fine-tune) 2B/4B/8B/32B Instruct and Thinking, 30B-A3B and 235B-A22B Instruct and Thinking (the A3B/A22B variants GGUF only); [Qwen3-2507](https://docs.unsloth.ai/models/qwen3-how-to-run-and-fine-tune/qwen3-2507) 30B-A3B and 235B-A22B Instruct and Thinking (GGUF only); Qwen3-Coder 30B-A3B, 480B-A35B (GGUF only); Granite-4.0 H-Small; GLM 4.6 and 4.5-Air (GGUF only); Kimi-K2-0905 1T (GGUF only); Gemma 3n E2B, E4B; DeepSeek-R1-0528 (GGUF only) and R1-0528-Qwen3-8B; Mistral Magistral Small 2509 and 2507, Mistral Small 3.2 24B (2506); FLUX.1 Kontext-dev (GGUF only); Qwen3 0.6B, 1.7B, 4B, 8B, 14B, 32B, 30B-A3B, and 235B-A22B (GGUF only); Llama 4 Scout 17B 16E, Maverick 17B 128E (GGUF only); Grok 2 270B (GGUF only); Qwen2.5-Omni 3B, 7B (GGUF only); Phi-4 Reasoning-plus, Reasoning.
- **Instruct 16-bit:** gpt-oss 20b, 120b; Gemma 3n E2B, E4B (links swapped, see above); DeepSeek-R1-0528, R1-0528-Qwen3-8B; Mistral Small 3.2/3.1/3.0 24B (2506/2503/2501), Magistral Small (2506); Qwen3 0.6B, 1.7B, 4B, 8B, 14B, 32B, 30B-A3B, 235B-A22B; Llama 4 Scout, Maverick; Qwen2.5-Omni 3B, 7B; Phi-4 Reasoning-plus, Reasoning.
- **Base:** Gemma 3n E2B, E4B; Qwen3-Base 0.6B, 1.7B, 4B, 8B, 14B, 30B-A3B (no 32B or 235B base listed); Llama 4 Scout, Maverick (16-bit; see the Scout 4-bit error above).

## Coverage by family

- **GGUF + 4-bit:** DeepSeek (V3.1, V3, R1 and its Llama/Qwen distills), Llama (4, 3.3, 3.2 incl. Vision, 3.1, 3, 2, CodeLlama), Gemma (3n, 3 incl. 270M, MedGemma, 2), Qwen (3, 2.5 Omni, 2.5 VL, 2.5, 2.5 Coder 128K, QwQ, QVQ preview, 2, 2 VL), Mistral (Small 3.2/3.1/3, Magistral, Devstral, Pixtral, NeMo, Large, 7B, Mixtral), Phi (4, 3.5, 3), and GLM, Hunyuan A13B, Orpheus, LLava, TinyLlama, SmolLM 2, Zephyr-SFT, Yi — plus the new-only models above.
- **Instruct 16-bit:** DeepSeek V3 and R1 with its distills (no V3.1), Llama (no CodeLlama, Llama 2 7B only), Gemma (3n, 3 without 270M, 2; no MedGemma), Qwen (3, 2.5 Omni/VL/Coder, 2.5, QwQ, QVQ preview with no repo listed, 2, 2 VL; no Qwen3-VL, Qwen3-2507, or Qwen3-Coder), Mistral (Small 3.2/3.1/3.0 and Magistral 2506 in the new table; older Small/Large/7B, Pixtral, Mixtral, NeMo, Devstral Small 2505 in the family table), Phi, plus TTS/STT: Orpheus-3B ft and pretrained, Sesame-CSM 1B, Whisper Large V3, Llasa-TTS 1B, Spark-TTS 0.5B, Oute-TTS 1B.
- **Base:** Llama (4, 3.3, 3.2, 3.1 8B/70B, 3 8B, 2), Qwen (3, 2.5, 2), Gemma (3 `-pt`, 2; Gemma 3n in the new table), Mistral (Small 24B base 2501, NeMo base, 7B v0.3/v0.2, Pixtral base), TinyLlama 1.1B, Orpheus-3B pretrained. Apart from the erroneous Scout link above, base 4-bit repos exist only for Qwen, Gemma 3/3n, Mistral 7B, Llama 3 8B, Llama 2, TinyLlama, and Orpheus; the rest are 16-bit only in this snapshot.

## Detail Files

- `~/workspace/custom-skills/fine-tuning-unsloth/references/get-started-model-catalog-gguf-4bit.md` — every GGUF and 4-bit instruct repo name by family. Open with `muse.read` when you need an exact GGUF or 4-bit repo name.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/get-started-model-catalog-16bit.md` — every 16-bit instruct repo name by family, including TTS/STT. Open with `muse.read` when you need an exact 16-bit repo name.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/get-started-model-catalog-base.md` — every base 16-bit and 4-bit repo name by family. Open with `muse.read` when you need an exact base-model repo name.

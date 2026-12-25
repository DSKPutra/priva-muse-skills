# TTS, Dynamic 2.0 GGUFs, and vision detail

Detail for `llms-full-saving-and-basics.md`, from an upstream docs.unsloth.ai snapshot. Benchmark/model claims are as of that snapshot — verify upstream before relying on them.

## Text-to-speech (TTS) fine-tuning

Snapshot claim: 1.5x faster, 50% less memory than other implementations with Flash Attention 2. Supported: Sesame CSM, Orpheus, and transformers models (CrisperWhisper, Spark, …); speech-to-text (STT) e.g. OpenAI Whisper. Models: https://huggingface.co/collections/unsloth/text-to-speech-tts-models-68007ab12522e96be1e02155

Notebooks (Colab, unslothai/notebooks): Sesame-CSM 1B `nb/Sesame_CSM_(1B)-TTS.ipynb`; Orpheus 3B `nb/Orpheus_(3B)-TTS.ipynb`; Whisper Large V3 `nb/Whisper.ipynb`; Spark-TTS 0.5B `nb/Spark_TTS_(0_5B).ipynb`; Llasa 1B `nb/Llasa_TTS_(1B).ipynb`; Oute 1B `nb/Oute_TTS_(1B).ipynb`.

If output caps at 10 seconds, raise `max_new_tokens` above its default 125 (125 tokens ≈ 10 s of audio).

Model choice: smaller is preferred for latency; under 3B is often ideal.
- **Sesame CSM-1B** is a base model: no fixed voice identities, needs audio context per speaker. Speaker ID 0 varies across generations; ID tokens give consistency within a conversation, not across generations — supply reference clips/prior utterances for a consistent voice. Base-model fine-tuning needs more compute. Unsloth added sampling options and an audio-context example for CSM voice consistency.
- **Orpheus-TTS 3B / Orpheus-ft** is fine-tuned on 8 professional voice actors, so consistency is built in; Llama-based, built-in emotion cues (laughs, sighs), exports via llama.cpp so it works across inference engines. Its tokenizer already has audio special tokens — no separate vocoder; it outputs audio tokens decoded to waveform. For unsupported models you can only save LoRA adapter safetensors.

Loading (LoRA 16-bit; `load_in_8bit=True` for 8-bit, `full_finetuning=True` for FFT if VRAM allows):

```python
from unsloth import FastModel
model, tokenizer = FastModel.from_pretrained(
    "unsloth/orpheus-3b-0.1-pretrained", load_in_4bit=False)
```

### Dataset

Minimum: audio clips + transcripts. Example: Elise, ~3 h single-speaker English, ~1,200 samples, ~328 MB. `MrDragonFox/Elise` has emotion tags (`<sigh>`, `<laughs>`) as special tokens; `Jinsaryko/Elise` is the untagged base. Fields: `audio`, `text`, metadata. Priority is full annotation and normalization, not just tone/cadence/pitch.

```python
from datasets import load_dataset, Audio
dataset = load_dataset("MrDragonFox/Elise", split="train")
dataset = dataset.cast_column("audio", Audio(sampling_rate=24000))  # Orpheus rate
```

Orpheus tags: `<laugh> <chuckle> <sigh> <cough> <sniffle> <groan> <yawn> <gasp>` (Elise card lists e.g. 336 "laughs", 156 "sighs"). Annotate manually if your data lacks tags.

Custom data: WAV/FLAC folder + CSV (`filename,text`, tags inline), then `load_dataset("csv", data_files="mydata.csv", split="train")` and `cast_column("filename", Audio(sampling_rate=24000))`. Normalize transcripts (no characters the tokenizer doesn't know, except tags); resample all audio to the model's rate. Multi-speaker via speaker-ID token or embeddings is beyond the guide.

### Training

All TTS notebooks use LoRA 16-bit with `load_in_4bit=False` for accuracy.

```python
from unsloth import FastLanguageModel
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/orpheus-3b-0.1-ft", max_seq_length=2048,
    dtype=None, load_in_4bit=False)  # dtype None = auto; fp16 T4/V100, bf16 Ampere+
dataset = load_dataset("MrDragonFox/Elise", split="train")
```

Stream/chunk if memory is tight or data large; 3 h fits in RAM.

Caveat from the snapshot itself: a text-only preprocess (tokenize transcript, labels = input_ids) is a simplification and will **not** teach audio. Proper Orpheus fine-tuning needs audio tokens as labels — encode clips with Orpheus's audio codec into `<custom_token_x>` sequences (see Orpheus repo's data-processing/`encode_audio`), unless Unsloth's processor abstracts audio tokenization for the model. Verify which path your Unsloth version supports before training.

```python
from transformers import TrainingArguments, Trainer
from unsloth import is_bfloat16_supported
trainer = Trainer(model=model, train_dataset=dataset, args=TrainingArguments(
    per_device_train_batch_size=1, gradient_accumulation_steps=4,
    warmup_steps=5, max_steps=60,  # or num_train_epochs=1, max_steps=None
    learning_rate=2e-4, fp16=not is_bfloat16_supported(), bf16=is_bfloat16_supported(),
    logging_steps=1, optim="adamw_8bit", weight_decay=0.01,
    lr_scheduler_type="linear", seed=3407, output_dir="outputs", report_to="none"))
trainer.train()
model.save_pretrained("lora_model"); tokenizer.save_pretrained("lora_model")  # LoRA only
```

Pushing instead: `model.push_to_hub("your_name/lora_model", token=...)` plus the tokenizer equivalent, or `trainer.push_to_hub()` / a `--push_model` CLI flag. Batch size >1 may error on multi-GPU; pin `CUDA_VISIBLE_DEVICES=0`. On a Colab T4, a few epochs over 3 h took an estimated 1–2 h. After saving, test, then convert to GGUF via llama.cpp if supported.

Zero-shot cloning vs fine-tuning: zero-shot (e.g. 30 s with XTTS, also Orpheus/CSM) captures tone/timbre but not pacing, phrasing, prosody, or vocal quirks — speech follows the model's style. Fine-tuning (LoRA) is for personalized/expressive replication.

## Unsloth Dynamic 2.0 GGUFs

Dynamic 2.0 selectively quantizes every possible layer with per-model combinations (Gemma 3's scheme differs from Llama 4's), calibrated on >1.5M tokens of hand-curated chat data. Unlike Dynamic 1.x (MoE-only, e.g. DeepSeek-R1 1.58-bit), it works on MoE and non-MoE. Adds Q4_NL, Q5.1, Q5.0, Q4.1, Q4.0 for Apple Silicon/ARM. Runs in llama.cpp, Ollama, Open WebUI, etc.; Dynamic 4-bit safetensors were to benefit later. Snapshot update 10 Sept 2025: Dynamic 3-bit DeepSeek V3.1 GGUF scored 75.6% on Aider Polyglot. Unsloth also cites bug-fix collaborations with Qwen3, Meta Llama 4, Mistral Devstral, Google Gemma 1–3, Microsoft Phi-3/4.

Released at snapshot (HF `unsloth/…-GGUF` unless noted): Qwen3 0.6B/1.7B/4B/8B/14B/30B-A3B/32B/235B-A22B, DeepSeek-R1-0528-Qwen3-8B; DeepSeek R1-0528, V3-0324 (`-GGUF-UD`), R1-Distill-Llama-8B; Gemma 3 4B/12B/27B + 12B QAT; GLM-4-32B-0414, MAI-DS-R1, QwQ-32B; Llama 4 Scout/Maverick, Llama 3.1 8B Instruct; Magistral-Small-2506, Mistral-Small-3.1-24B-Instruct-2503.

### Why KL divergence

Per "Accuracy is Not All You Need" (arXiv 2407.09141): pruning/quantization flips answers both ways, so MMLU can stay flat while the model changes; matching the original model means minimizing mean KL divergence at minimal disk cost. Perplexity is the wrong metric (output token values can cancel). KLD closer to 0 = closer to full precision.

Calibration overfitting: most frameworks calibrate and test on Wikipedia, inflating scores; text-only calibration also fails instruct models with chat templates (fine for base). Unsloth calibrates for chat but benchmarks KLD on standard Wikipedia sets (Calibration_v3/v5 gists, incl. wikitext) for a fair comparison against imatrix.

### MMLU replication pitfalls

Naive 5-shot MMLU implementations gave e.g. 35% where ~68.2% was expected (Llama 3.1 8B, Gemma 3 12B also affected). Llama tokenizes `"A"` and `"_A"` differently — counting both: 67.8% → 68.2%. Llama 3's harness appends "The best answer is". Unsloth rebuilt MMLU from hendrycks/test and verified against reported numbers; their eval framework matched official Llama 4 / Gemma 3 scores for apples-to-apples Dynamic 2.0 vs QAT vs imatrix comparisons.

### Gemma 3 QAT benchmarks (snapshot)

Google's Gemma 3 QAT: Q4_0 GGUF (all layers Q4_0, `w = q * block_scale`, 32-weight blocks) and an int4 (presumably TorchAO-style) version.

| Metric | 1B | 4B | 12B | 27B |
|---|---|---|---|---|
| MMLU 5-shot | 26.12% | 55.13% | 67.07% (67.15% BF16) | 70.64% (71.5% BF16) |
| Disk | 0.93 GB | 2.94 GB | 7.52 GB | 16.05 GB |
| Efficiency | 1.20 | 10.26 | 5.59 | 2.84 |

Efficiency = (MMLU 5-shot − 25) / disk GB; minus 25 because random choice on 4 options scores 25%.

KLD vs base (baseline → Dynamic 2.0): IQ1_S 1.035688/5.83GB → 0.972932/6.06; IQ1_M 0.832252/6.33 → 0.800049/6.51; IQ2_XXS 0.535764/7.16 → 0.521039/7.31; IQ2_M 0.26554/8.84 → 0.258192/8.96; Q2_K_XL 0.229671/9.78 → 0.220937/9.95; Q3_K_XL 0.087845/12.51 → 0.080617/12.76; Q4_K_XL 0.024916/15.41 → 0.023701/15.64. Q2_K_XL cuts KLD ~7.5%.

Gemma 3 27B MMLU (Unsloth / Unsloth+QAT / GB / efficiency): IQ1_S 41.87/43.37/6.06/3.03; IQ1_M 48.10/47.23/6.51/3.42; IQ2_XXS 59.20/56.57/7.31/4.32; IQ2_M 66.47/64.47/8.96/4.40; Q2_K 68.50/67.60/9.78/4.35; Q2_K_XL 68.70/67.77/9.95/4.30; IQ3_XXS 68.27/67.07/10.07/4.18; Q3_K_M 70.70/69.77/12.51/3.58; Q3_K_XL 70.87/69.50/12.76/3.49; Q4_K_M 71.23/71.00/15.41/2.98; Q4_K_XL 71.47/71.07/15.64/2.94; Q5_K_M 71.77/71.23/17.95/2.58; Q6_K 71.87/71.60/20.64/2.26; Q8_0 71.60/71.53/26.74/1.74; Google QAT —/70.64/17.2/2.65. Claim: Dynamic 4-bit is 2 GB smaller with +1% accuracy vs QAT; 2-bit Q2_K_XL is efficiency-strong.

### Llama 4 fixes and running Scout

Fixes: Scout RoPE-scaling config change in llama.cpp (PR 12889); QK-norm epsilon must come from config (1e-05, not 1e-06) in llama.cpp and transformers (PR 37418); QK norm wrongly shared across heads (vLLM PR 16311) — MMLU-Pro 68.58% → 71.53%.

Run Scout: build llama.cpp (see export detail), `snapshot_download` `unsloth/Llama-4-Scout-17B-16E-Instruct-GGUF` with `allow_patterns=["*IQ2_XXS*"]`, then:

```bash
./llama.cpp/llama-cli \
  --model unsloth/Llama-4-Scout-17B-16E-Instruct-GGUF/Llama-4-Scout-17B-16E-Instruct-UD-IQ2_XXS.gguf \
  --threads 32 --ctx-size 16384 --n-gpu-layers 99 -ot ".ffn_.*_exps.=CPU" \
  --seed 3407 --prio 3 --temp 0.6 --min-p 0.01 --top-p 0.9 -no-cnv \
  --prompt "<|header_start|>user<|header_end|>\n\nCreate a Flappy Bird game.<|eot|><|header_start|>assistant<|header_end|>\n\n"
```

## Vision fine-tuning

For tasks plain LLMs do poorly, e.g. object/movement detection. Notebooks: Qwen3-VL 8B `nb/Qwen3_VL_(8B)-Vision.ipynb`; Gemma 3 4B `nb/Gemma3_(4B)-Vision.ipynb`; Llama 3.2 Vision 11B radiography `nb/Llama3.2_(11B)-Vision.ipynb`; Qwen2.5-VL 7B handwriting→LaTeX `nb/Qwen2.5_VL_(7B)-Vision.ipynb`; Pixtral 12B general Q&A `nb/Pixtral_(12B)-Vision.ipynb` (concatenate general Q&A with niche data to avoid forgetting). VLMs can also be trained with RL.

Use images of one size, 300–1000 px, to bound time/resources. Choose which parts train (all on by default):

```python
model = FastVisionModel.get_peft_model(
    model,
    finetune_vision_layers=True, finetune_language_layers=True,
    finetune_attention_modules=True, finetune_mlp_modules=True,
    r=16, lora_alpha=16, lora_dropout=0, bias="none", random_state=3407,
    use_rslora=False, loftq_config=None, target_modules="all-linear",
    modules_to_save=["lm_head", "embed_tokens"])
```

Dataset format (example: `unsloth/Radiology_mini`, sampled ROCO, 1,978 rows, fields image/image_id/caption/cui):

```python
instruction = "You are an expert radiographer. Describe accurately what you see in this image."
def convert_to_conversation(sample):
    return {"messages": [
        {"role": "user", "content": [
            {"type": "text", "text": instruction},
            {"type": "image", "image": sample["image"]}]},
        {"role": "assistant", "content": [
            {"type": "text", "text": sample["caption"]}]},
    ]}
converted_dataset = [convert_to_conversation(s) for s in dataset]
```

Multi-image (e.g. Qwen3-VL): use that list comprehension, not `ds.map(...)` — map triggers dataset standardization/Arrow rules that are strict for image columns.

Pre-finetune inference check:

```python
FastVisionModel.for_inference(model)
messages = [{"role": "user", "content": [
    {"type": "image"}, {"type": "text", "text": instruction}]}]
input_text = tokenizer.apply_chat_template(messages, add_generation_prompt=True)
inputs = tokenizer(image, input_text, add_special_tokens=False,
                   return_tensors="pt").to("cuda")
from transformers import TextStreamer
_ = model.generate(**inputs, streamer=TextStreamer(tokenizer, skip_prompt=True),
                   max_new_tokens=128, use_cache=True, temperature=1.5, min_p=0.1)
```

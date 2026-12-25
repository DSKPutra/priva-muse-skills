# Tutorial detail: fine-tune Llama-3 with Unsloth and run it in Ollama

Detail for `llms-full-fine-tuning.md`, from the same docs.unsloth.ai snapshot (pages 15-19 of the former `llms-full.md` dump). The original tutorial's code cells were screenshots, so exact cell code is not recoverable from the snapshot — use the notebook. Model settings, LoRA parameters, dataset handling, training, inference and saving are covered once in the main document and the datasets detail file; this file keeps only the tutorial-specific steps.

## Notebooks

- Main tutorial (Llama-3 8B + Ollama, free Colab GPU): `colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Llama3_(8B)-Ollama.ipynb`
- CSV/Excel fine-tuning + Ollama (includes the Titanic example): `colab.research.google.com/drive/1VYkncZMfGFkeCEgN2IzbZIKEDkyQuJAS`
- Alpaca dataset example: `colab.research.google.com/drive/1WZDi7APtQ9VsvOrQSSC5DDtxq159j8iZ`

Colab requires a Google login. Run cells in chronological order without skipping; if a cell errors, rerun the cell that was skipped (Ctrl+Enter also runs a cell). "Run all" skips the customization steps and is a reasonable first try. The install cell pulls the Unsloth GitHub package plus dependencies; running the model-selection cell prints Unsloth version, model name and GPU memory.

Snapshot context for the tutorial's defaults: Llama-3 (15 trillion training tokens), Mistral, Phi-3 (trained using GPT-4 output) and Gemma (13 trillion tokens) were the popular choices; any Hugging Face model name can be typed in and Unsloth errors if unsupported. The tutorial estimates 4-bit fine-tuning costs 1-2% accuracy, so on large GPUs (e.g. H100) set `load_in_4bit = False` for that last accuracy. Ollama runs the finished model locally as a background server you send requests to.

## Custom chat templates in the tutorial flow

After `to_sharegpt` merges columns into one prompt, a custom template needs an `{INPUT}` field for the instruction and an `{OUTPUT}` field for the model's output, with an optional `{SYSTEM}` field for a system prompt. Snapshot examples (shown as images only): Alpaca format, OpenAI ChatML format, the Llama-3 template itself (which only works with the instruct version of Llama-3), and a Titanic survival-prediction template in the CSV/Excel notebook.

## Exporting to Ollama

1. Install Ollama inside the Colab notebook (cell in the notebook).
2. Export to llama.cpp GGUF: in the quantization list, set exactly one row to `True` — the first row is suggested, exporting quickly to `Q8_0` (8-bit); `q4_k_m` is the other popular choice. Setting every row to `True` means waiting a very long time. Export takes roughly 5-10 minutes. GGUF background: github.com/ggerganov/llama.cpp; manual export instructions: github.com/unslothai/unsloth/wiki#manually-saving-to-gguf.
3. Start Ollama in the background: normally `ollama serve` in a terminal; in Colab the notebook uses `subprocess` because Colab dislikes asynchronous calls.
4. Unsloth auto-creates the `Modelfile` Ollama requires, including the settings and the chat template used for fine-tuning; it can be printed to inspect. Ollama then creates the model from that Modelfile (notebook cell).
5. Call the model through the Ollama server, or interactively: open the Colab terminal (left sidebar), press Enter twice to clear stray output if needed, then `ollama run unsloth_model`; Ctrl+D exits.

Unsloth's headline claims in the snapshot: fine-tuning 2x faster with 70% less VRAM and no accuracy degradation, and 2x faster native inference via `FastLanguageModel.for_inference(model)`. Treat these as vendor claims from the snapshot, not verified figures.

## Detail Files

- `~/workspace/custom-skills/fine-tuning-unsloth/references/llms-full-fine-tuning.md` — main document: model choice, datasets, hyperparameters, training and saving. Open with `muse.read` first for any fine-tuning task.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/fine-tuning-datasets-detail.md` — format examples, synthetic data, `to_sharegpt`, vision data. Open with `muse.read` when formatting or generating a dataset.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/fine-tuning-lora-detail.md` — batch/alpha/target-module evidence and over/underfitting notes. Open with `muse.read` when tuning or diagnosing a run.

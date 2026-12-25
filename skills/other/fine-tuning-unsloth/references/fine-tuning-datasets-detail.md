# Unsloth datasets detail: formats, chat templates, synthetic data, to_sharegpt, vision

Detail for `llms-full-fine-tuning.md`, from the same docs.unsloth.ai snapshot (pages 15-19 of the former `llms-full.md` dump). Model, notebook and template-list claims are as of that snapshot — verify upstream before relying on them.

## Format examples

Raw corpus (continued pretraining) is one continuous text field, preserving natural flow:

```json
{"text": "Pasta carbonara is a traditional Roman pasta dish..."}
```

Alpaca-style instruction (single turn; `Input` optional, usually the user query):

```json
{"Instruction": "Task we want the model to perform.",
 "Input": "Optional user query.",
 "Output": "The expected result."}
```

ShareGPT (multi-turn; `conversations`, alternating `from: human` / `from: gpt`, each with `value`):

```json
{"conversations": [
  {"from": "human", "value": "Can you help me make pasta carbonara?"},
  {"from": "gpt", "value": "Would you like the traditional Roman recipe, or a simpler version?"}]}
```

ChatML / OpenAI style (Hugging Face default, most used; `messages`, alternating `role: user` / `role: assistant`, each with `content`):

```json
{"messages": [
  {"role": "user", "content": "What is 1+1?"},
  {"role": "assistant", "content": "It's 2!"}]}
```

## Applying a chat template

Snapshot list of `CHAT_TEMPLATES` keys (check the installed version for the current list):

```
unsloth, zephyr, chatml, mistral, llama, vicuna, vicuna_old, vicuna old, alpaca,
gemma, gemma_chatml, gemma2, gemma2_chatml, llama-3, llama3, phi-3, phi-35,
phi-3.5, llama-3.1, llama-31, llama-3.2, llama-3.3, llama-32, llama-33,
qwen-2.5, qwen-25, qwen25, qwen2.5, phi-4, gemma-3, gemma3
```

Check the installed list with `from unsloth.chat_templates import CHAT_TEMPLATES; print(list(CHAT_TEMPLATES.keys()))`; the `get_chat_template` + `formatting_prompts_func` + `standardize_sharegpt` workflow itself is in the main document. Only call `standardize_sharegpt` when a ShareGPT `from`/`value` dataset must become `role`/`content` for a ChatML-expecting model.

Why Unsloth's template rather than the tokenizer's own: the `chat_template` shipped by original model owners sometimes contains errors and is slow to be fixed; Unsloth checks and fixes it for its uploads, and its `get_chat_template` / `apply_chat_template` add data-manipulation features (docs.unsloth.ai/basics/chat-templates). If a template is unsupported, file a feature request on the Unsloth GitHub issues forum and use the tokenizer's own `apply_chat_template` as a workaround meanwhile. If data is already Alpaca-formatted, follow the Llama 3.1 Alpaca notebook (colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Llama3.1_(8B)-Alpaca.ipynb); to convert raw data to Alpaca, script it or have a local LLM generate instruction/output per example.

## Synthetic data

Use a large teacher for quality (snapshot examples: Llama 3.3 70B locally, GPT-4.5 via API); vLLM, Ollama or llama.cpp can generate locally but collecting and re-prompting is manual. Goals: produce new data, diversify against overfitting, or augment/structure existing data into the chosen format. Provide at least 10 seed examples so the teacher learns structure and context. Example prompts from the snapshot:

- Existing dataset: "Using the dataset example I provided, follow the structure and generate conversations based on the examples."
- No dataset: "Create 10 examples of product reviews for Coca-Coca classified as either positive, negative, or neutral." (sic)
- Unformatted dataset: "Structure my dataset so it is in a QA ChatML format for fine-tuning. Then generate 5 synthetic data examples with the same topic and format."

Clean generated data (drop or fix irrelevant/poor responses), balance it so the model does not overfit one slice, then feed the cleaned set back for another, better-guided round.

Meta Synthetic Dataset notebook (colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Meta_Synthetic_Data_Llama3_2_(3B).ipynb): auto-parses PDFs, websites and YouTube videos, uses Meta's Synthetic Data Kit with Llama 3.2 (3B) to generate QA pairs, cleans and filters automatically, then fine-tunes with Unsloth + Llama — fully local, no API calls.

Multiple datasets can also be trained directly with the Multiple Datasets notebook (colab.research.google.com/drive/1njCCbE1YVal9xC83hjdo2hiGItpY_D6t) instead of standardizing and concatenating them first.

## Alpaca, multi-column data and `to_sharegpt`

The GPT-4 Alpaca dataset (huggingface.co/datasets/vicgalle/alpaca-gpt4; original at github.com/tatsu-lab/stanford_alpaca) has 52,000 instruction/input/output rows. Combining each row into one large prompt and training on it is supervised instruction fine-tuning.

Chat-style models take one prompt, so multi-column data (the snapshot's example is Titanic: age, class, fare, embarked, …) must be merged into a single prompt. Unsloth's `to_sharegpt` does this:

- Enclose each column name in curly braces: `{Age}`.
- Enclose optional text in double brackets: `[[Their fare is {Fare}.]]` — if the column is empty, the whole segment is skipped instead of printing EMPTY.
- Set `output_column_name` to the target/prediction column (`output` for Alpaca).

Example: rows (Embarked=S, Age=23, Fare=empty) and (Embarked=empty, Age=18, Fare=7.25) with optional segments become "The passenger embarked from S. Their age is 23." and "Their age is 18. Their fare is $7.25."

`conversation_extension=N` turns single-turn data multi-turn: it randomly selects N rows and merges them into one conversation (N=3 merges 3 rows). Longer merges train slower but can make the chatbot better. In this flow, always call `standardize_sharegpt` afterwards to put the dataset in the correct format.

## Vision datasets

Format each example as messages where the user content holds text plus image, and the assistant content holds the answer text; multiple turns are allowed:

```python
instruction = "You are an expert radiographer. Describe accurately what you see in this image."

def convert_to_conversation(sample):
    conversation = [
        {"role": "user",
         "content": [{"type": "text", "text": instruction},
                     {"type": "image", "image": sample["image"]}]},
        {"role": "assistant",
         "content": [{"type": "text", "text": sample["caption"]}]},
    ]
    return {"messages": conversation}

converted_dataset = [convert_to_conversation(sample) for sample in dataset]
```

Snapshot example: sampled ROCO radiography set (huggingface.co/datasets/unsloth/Radiology_mini), 1,978 rows with features `image`, `image_id`, `caption`, `cui` — X-rays, CT scans and ultrasounds with expert captions. Check what the base vision model already does before fine-tuning:

```python
FastVisionModel.for_inference(model)

image = dataset[0]["image"]
messages = [{"role": "user", "content": [
    {"type": "image"},
    {"type": "text", "text": instruction}]}]
input_text = tokenizer.apply_chat_template(messages, add_generation_prompt=True)
inputs = tokenizer(image, input_text, add_special_tokens=False,
                   return_tensors="pt").to("cuda")

from transformers import TextStreamer
text_streamer = TextStreamer(tokenizer, skip_prompt=True)
_ = model.generate(**inputs, streamer=text_streamer, max_new_tokens=128,
                   use_cache=True, temperature=1.5, min_p=0.1)
```

Full walkthrough: Llama 3.2 Vision notebook (colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Llama3.2_(11B)-Vision.ipynb).

## Detail Files

- `~/workspace/custom-skills/fine-tuning-unsloth/references/llms-full-fine-tuning.md` — main document: model choice, core dataset workflow, hyperparameters, training and saving. Open with `muse.read` first for any fine-tuning task.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/fine-tuning-lora-detail.md` — batch/alpha/target-module evidence and over/underfitting notes. Open with `muse.read` when tuning or diagnosing a run.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/fine-tuning-ollama-tutorial.md` — Llama-3 + Ollama notebooks and GGUF export steps. Open with `muse.read` when exporting to Ollama.

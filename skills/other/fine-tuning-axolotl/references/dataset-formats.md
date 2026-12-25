# Axolotl - Dataset Formats

Axolotl is configured by a single YAML file and supports three kinds of
training, each with its own dataset format: pre-training, supervised
fine-tuning (SFT), and preference-based post-training (e.g. DPO, ORPO, PRMs;
see the RLHF docs for those formats). JSONL is the recommended file format
for flexibility and simplicity; other formats supported by
`Dataset.load_dataset` (csv, parquet, arrow, SQL, WebDataset) also load, and
the dataset-loading docs cover sources beyond local files.

Sources: https://docs.axolotl.ai/docs/dataset-formats/ and its `pretraining`,
`conversation`, `template_free`, `tokenized`, `inst_tune`, and
`stepwise_supervised` pages.

## Pre-training

For large text corpora. No prompt template or roles; the only required
field is `text`:

```json
{"text": "first row"}
{"text": "second row"}
```

Axolotl normally loads the whole dataset into memory; for large datasets it
streams batches instead, from the Hugging Face hub or local files:

```yaml
pretraining_dataset: hf_org/name
```

```yaml
pretraining_dataset:
  - path: json
    data_files:
      - A.jsonl
      - B.jsonl
      - C.jsonl
```

Full per-dataset fields: `name`, `path`, `split`, `text_column` (the column
holding the data, usually `text`), `type: pretrain`, `trust_remote_code`,
and `skip` (rows to skip from the beginning).

Streaming tips:

- With streaming, Axolotl does not know the dataset size or when to stop, so
  `max_steps: int` is required. One step is
  `sequence_len * micro_batch_size * gradient_accumulation_steps * total_num_gpus`
  tokens.
- Leave `group_by_length` off when downloading from the Hugging Face hub; it
  would download the entire, potentially very large, dataset.

Small dataset that fits in memory: use the completion format instead
(`datasets: [{path: hf_org/name, type: completion}]`). The whole dataset is
pre-tokenized rather than tokenized on demand while streaming, so
tokenization can run separately on a CPU-only machine and the result moved
to a GPU machine to save cost. Completion splits texts longer than the
context length into multiple smaller prompts; `pretraining_dataset` does
not.

## Supervised fine-tuning: choosing a format

Work backwards from the dataset you have:

1. Already tokenized? Use a pre-tokenized dataset.
2. Want to format it yourself and choose each section to mask? Use
   template-free.
3. Conversation format, a list of messages? Use conversation
   (`chat_template`).
4. Instruct format, `{instruction, response}`? Use an instruction dataset.
5. None of these: preprocess into one of the above, or open a GitHub
   Discussion.

Datasets can be mixed and matched within and across these approaches. With
a declared format such as Alpaca or ChatML, Axolotl knows which part is
input (human) and which is output (assistant); `train_on_inputs: false`
masks the input labels so the model learns to predict outputs only.

### Pre-tokenized

Bring your own tokenized dataset with three keys — `input_ids`,
`attention_mask`, `labels` (`-100` in `labels` masks a token). Add BOS/EOS
tokens yourself and mask them appropriately.

```json
{"input_ids":[271,299,99],"attention_mask":[1,1,1],"labels":[271,-100,99]}
{"input_ids":[87,227,8383,12],"attention_mask":[1,1,1,1],"labels":[87,227,8383,12]}
```

```yaml
datasets:
  - path: /path/to/your/file.jsonl
    ds_type: json
    type: # see the tokenized docs page for the type value
```

### Template-free (`input_output`)

Granular control over prompt formatting, special tokens, and masking while
Axolotl handles tokenization — useful when prompts differ per sample and no
single template fits. Unlike `type: completion`, also template-free,
`input_output` lets you mask segments. Each row has `segments`, a list of
`{text, label}`; `label: false` masks that segment:

```json
{"segments": [
  {"label": true,  "text": "<s>Hello\n"},
  {"label": true,  "text": "hi there!. "},
  {"label": false, "text": "goodbye "},
  {"label": true,  "text": "farewell</s>"}
]}
```

```yaml
train_on_inputs: false # mask segments of your data
datasets:
  - path: output.jsonl
    type: input_output
```

EOS, BOS, spaces, and newlines are entirely up to you: segments are
concatenated as-is and the tokenizer adds nothing. Verify the materialized
output with `axolotl preprocess config.yaml --debug`, which prints
`decoded_token(label, token_id)` — e.g. `<s>(1, 1)`; label `-100` means the
token is ignored in training.

### Conversation (`chat_template`)

Messages are a list of `{role, content}`. A `chat_template` is a Jinja2
template that formats that list into a prompt; training with the same
template used at inference keeps the two environments consistent. ChatML,
for example, separates speakers with `<|im_start|>` / `<|im_end|>`
delimiters. Older datasets in ShareGPT format and newer ones in OpenAI
format are both supported, with customizable keys — but ShareGPT itself is
deprecated in favour of `chat_template` (migration config in the advanced
detail file).

```json
{"messages": [{"role": "...", "content": "..."}, {"role": "...", "content": "..."}]}
```

Three things to decide: which template, what the dataset's keys and roles
are, and what to mask (only assistant messages, only the last message, or
nothing).

Template choice (`chat_template:`):

- A named template Axolotl supports, e.g. `chatml`, or `gemma` to override
  the tokenizer's template.
- `tokenizer_default` (the default): the template in `tokenizer_config.json`.
  If the tokenizer has none, training errors with "chat_template choice is
  tokenizer_default but tokenizer's chat_template is null."
- `tokenizer_default_fallback_chatml`: tokenizer template, falling back to
  ChatML when absent.
- A custom Jinja template of your own (see the conversation docs page for
  the config key).

Keys and roles default to OpenAI format (`messages`, `role`, `content`;
roles `system`, `user`, `assistant`), so an OpenAI-format dataset needs no
key config. Otherwise set `field_messages` and `message_property_mappings`
(e.g. `role: from`, `content: value` for ShareGPT-shaped rows). Some
templates hardcode roles (Gemma: `user` and `assistant`), so dataset roles
may need mapping — defaults cover common datasets, but a `KeyError` means
adding a mapping, e.g. `gpt`/`model` → `assistant`, `human` → `user`.

Masking:

- `roles_to_train: ["assistant"]` is the default — train on all assistant
  messages, mask the rest. Add roles to train on more (e.g. `narrator`,
  which then also needs a role mapping).
- `train_on_eos` (`turn` / `last` / `all`) controls which EOS tokens train;
  non-assistant turns' EOS tokens are masked. If EOS appears only at the end
  of a prompt, `last` equals `turn`, so defaults can usually be omitted.
- Templates may hardcode EOS/EOT tokens different from the tokenizer's (e.g.
  ChatML's `<|im_end|>`); set them explicitly. `tokenizer.eos_token` must
  match the template's EOS, else set `eos_token` under `special_tokens:`.
  EOT-token, tool-use, fine-grained-turn, and Qwen3 reasoning-split options
  are in the advanced detail file.

Skeleton:

```yaml
chat_template: gemma # overwrites the tokenizer's chat_template
datasets:
  - path: ...
    type: chat_template
    roles_to_train: ["assistant"] # default value
    train_on_eos:
```

Check the result with `axolotl preprocess config.yaml --debug`: each entry
is label then token_id, `-100` on masked (non-assistant) portions and
label == token_id on trained portions. Many `Could not find content __
boundary` warnings during preprocessing point to the chat-template FAQ.

### Instruction

Single-turn instruction-following data: an instruction and one response,
versus multi-turn chat. The common Alpaca shape is
`{"instruction": "...", "input": "...", "output": "..."}`, where
`instruction` is the question, `input` is optional additional information,
and `output` is the response; neither `input` nor a system prompt is
required. Many built-in instruction types exist (names, row shapes, and
example rows in the instruction-types detail file).

A custom instruction format needs no code changes: point the field settings
at your columns and pick the output prompt format — e.g. output in
`mistral_v1` format with `field_instruction` actually named `input` in the
data and `field_input` empty because the sample has no input. What matters
is knowing the target prompt format and how the fields map onto it.

### Stepwise supervised

For chain-of-thought datasets where each example has multiple completion
steps and a preference label per step:

```json
{
  "prompt": "Which number is larger, 9.8 or 9.11?",
  "completions": [
    "The fractional part of 9.8 is 0.8, while the fractional part of 9.11 is 0.11.",
    "Since 0.11 is greater than 0.8, the number 9.11 is larger than 9.8."
  ],
  "labels": [true, false]
}
```

## Detail Files

- `~/workspace/custom-skills/fine-tuning-axolotl/references/dataset-formats-conversation-advanced.md`
  — ShareGPT-to-`chat_template` migration config, EOT vs EOS tokens, tool
  use in a separate column, fine-grained token/turn training
  (`message_field_training*`), and the Qwen3 reasoning split. Open with
  `muse.read` when a conversation dataset uses tools, custom EOT tokens, or
  per-turn training control.
- `~/workspace/custom-skills/fine-tuning-axolotl/references/dataset-formats-instruction-types.md`
  — built-in instruction type names (`alpaca`, `jeopardy`, `oasst`,
  `gpteacher`, `reflection`, `explainchoice`, `concisechoice`,
  `summarizetldr`, `alpaca_chat`), the row shapes described upstream, and
  example rows. Open with `muse.read` when choosing an instruction
  `type`; verify the exact type for a row shape on the upstream
  instruction-tuning page.

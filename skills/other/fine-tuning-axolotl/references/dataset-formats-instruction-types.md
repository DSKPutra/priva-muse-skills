# Axolotl — Instruction Dataset Types

Source: https://docs.axolotl.ai/docs/dataset-formats/inst_tune.html

Built-in instruction `type` names named on that page: `alpaca`, `jeopardy`,
`oasst`, `gpteacher`, `reflection`, `explainchoice`, `concisechoice`,
`summarizetldr`, `alpaca_chat`.

The row shapes below are listed without a mapping to type names; check the
source page (or the config docs) for the exact `type` for a given row shape
before using one.

## Row shapes described

- `instruction`; `input` (optional) — used by two types
- `instruction` with reflect; `input` (optional)
- `question`, `choices`, (`solution` OR `explanation`) — used by two types
- Basic instruct for Alpaca chat
- Question and answer for Alpaca chat
- Question and answer for Alpaca chat, for concise answers
- Question and answer for Alpaca chat, for `load_camel_ai`
- Support for OpenOrca datasets with included system prompts, instruct
- In-context question answering from an article
- In-context question answering (alternate)
- In-context question answering from an article, with a default response for
  no answer from context
- Instruction and revision
- Instruction, adds additional EOS tokens
- A preprocessed instruction dataset also has a YAML config example on the
  page; full config options are in the config docs.

## Example rows

```json
{"instruction": "...", "input": "...", "output": "..."}
{"question": "...", "category": "...", "answer": "..."}
{"INSTRUCTION": "...", "RESPONSE": "..."}
{"instruction": "...", "input": "...", "response": "..."}
```

For a custom instruction format without code changes — renaming fields such
as `field_instruction` / `field_input` and choosing the output prompt format
(e.g. `mistral_v1`) — see the Instruction section of
`dataset-formats.md` and the Custom Instruct Prompt Format docs upstream.

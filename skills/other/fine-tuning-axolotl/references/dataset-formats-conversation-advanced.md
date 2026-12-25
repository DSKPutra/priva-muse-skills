# Axolotl — Conversation Datasets, Advanced Options

Source: https://docs.axolotl.ai/docs/dataset-formats/conversation.html
Core `chat_template` setup, keys, role mapping, and masking are in
`dataset-formats.md`; this file holds the less-common options.

## Migrating from ShareGPT (deprecated)

ShareGPT format is deprecated; use `chat_template`. Old vs new:

```yaml
# old
chat_template: chatml
datasets:
  - path: ...
    type: sharegpt
    conversation: chatml

# new (tokenizer's chat_template)
datasets:
  - path: ...
    type: chat_template
    field_messages: conversations
    message_property_mappings:
      role: from
      content: value

# new (named template such as chatml, gemma)
chat_template: chatml
datasets:
  - path: ...
    type: chat_template
    field_messages: conversations
    message_property_mappings:
      role: from
      content: value
```

## EOT tokens distinct from EOS

- Each token in `eot_tokens` must be a single token in the tokenizer, or the
  tokenizer splits it and behaviour is unexpected. Add such tokens under
  `tokens:`, or (recommended) override unused added tokens via
  `added_tokens_overrides:`.
- See the config docs for the exact `train_on_eos` `turn` / `last` / `all`
  semantics.

## Tool use

- Instead of passing tools in the system prompt, put tools in a separate
  column and let the `chat_template` build them in dynamically. Tools must
  follow JSON schema.
- If tool arguments share a name with different types (e.g. `"time": string`
  and `"time": number`), save `arguments:` as a JSON string to prevent
  dataset casting issues.
- Check the template in use for whether it supports tools and which role the
  tool answer takes; in the Llama 4 example it is the `tool` or `ipython`
  role; the source page has the full Llama 4 example config.

## Fine-grained token/turn training

`message_field_training` and `message_field_training_detail` give
fine-grained control over which tokens and turns train in a conversation.
Setting both at once is not necessary; the source page has a sample row and
config.

## Qwen3 reasoning split

For the Qwen3 template only, reasoning can be split out of `content` and
passed to the template as a separate field; the source page shows the
before/after content.

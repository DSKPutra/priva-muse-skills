# Axolotl API detail — Preference (DPO/KTO/ORPO/Bradley-Terry) prompt strategies

11 modules from the scraped Axolotl API snapshot. No version or scrape date was recorded in the source; check https://docs.axolotl.ai/docs/api/ against the installed Axolotl version before relying on internal signatures. Code signatures omit the `axolotl.` package prefix, as in the source.

---

## prompt_strategies.bradley_terry.llama3

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.bradley_terry.llama3.html

- Functions
  - icr

chatml transforms for datasets with system, input, chosen, rejected to match llama3 chat template

chatml transforms for datasets with system, input, chosen, rejected ex. https://huggingface.co/datasets/argilla/distilabel-intel-orca-dpo-pairs

```python
prompt_strategies.bradley_terry.llama3.icr(cfg, **kwargs)
```

---

## prompt_strategies.dpo.chat_template

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.dpo.chat_template.html

- Functions
  - argilla_chat

DPO prompt strategies for using tokenizer chat templates.

DPO chat template strategy for argilla-style datasets.

For argilla-style datasets where chosen/rejected contain full conversations instead of single response messages. Extracts the conversation history from the chosen field and formats both chosen/rejected responses using the configured chat template.

{ “chosen”: [ {“role”: “user”, “content”: “…”}, {“role”: “assistant”, “content”: “…”} ], “rejected”: [ {“role”: “user”, “content”: “…”}, {“role”: “assistant”, “content”: “…”} ] }

```python
prompt_strategies.dpo.chat_template.argilla_chat(cfg, dataset_idx=0, **kwargs)
```

---

## prompt_strategies.dpo.chatml

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.dpo.chatml.html

- Functions
  - argilla_chat
  - icr
  - intel
  - ultra

DPO strategies for chatml

for argilla/dpo-mix-7k conversations

chatml transforms for datasets with system, input, chosen, rejected ex. https://huggingface.co/datasets/argilla/distilabel-intel-orca-dpo-pairs

For Intel Orca DPO Pairs

for ultrafeedback binarized conversations

```python
prompt_strategies.dpo.chatml.argilla_chat(cfg, **kwargs)
```

```python
prompt_strategies.dpo.chatml.icr(cfg, **kwargs)
```

```python
prompt_strategies.dpo.chatml.intel(cfg, **kwargs)
```

```python
prompt_strategies.dpo.chatml.ultra(cfg, **kwargs)
```

---

## prompt_strategies.dpo.llama3

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.dpo.llama3.html

- Functions
  - argilla_chat
  - icr
  - intel
  - ultra

DPO strategies for llama-3 chat template

for argilla/dpo-mix-7k conversations

chatml transforms for datasets with system, input, chosen, rejected ex. https://huggingface.co/datasets/argilla/distilabel-intel-orca-dpo-pairs

For Intel Orca DPO Pairs

for ultrafeedback binarized conversations

```python
prompt_strategies.dpo.llama3.argilla_chat(cfg, **kwargs)
```

```python
prompt_strategies.dpo.llama3.icr(cfg, **kwargs)
```

```python
prompt_strategies.dpo.llama3.intel(cfg, **kwargs)
```

```python
prompt_strategies.dpo.llama3.ultra(cfg, **kwargs)
```

---

## prompt_strategies.dpo.passthrough

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.dpo.passthrough.html

DPO prompt strategies passthrough/zero-processing strategy

---

## prompt_strategies.dpo.user_defined

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.dpo.user_defined.html

User-defined DPO strategies

---

## prompt_strategies.dpo.zephyr

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.dpo.zephyr.html

DPO strategies for zephyr

---

## prompt_strategies.kto.chatml

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.kto.chatml.html

- Functions
  - argilla_chat
  - intel
  - ultra

KTO strategies for chatml

for argilla/kto-mix-15k conversations

For Intel Orca KTO ex: argilla/distilabel-intel-orca-kto

for ultrafeedback binarized conversations ex: argilla/ultrafeedback-binarized-preferences-cleaned-kto

```python
prompt_strategies.kto.chatml.argilla_chat(cfg, **kwargs)
```

```python
prompt_strategies.kto.chatml.intel(cfg, **kwargs)
```

```python
prompt_strategies.kto.chatml.ultra(cfg, **kwargs)
```

---

## prompt_strategies.kto.llama3

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.kto.llama3.html

- Functions
  - argilla_chat
  - intel
  - ultra

KTO strategies for llama-3 chat template

for argilla/kto-mix-15k conversations

For Intel Orca KTO ex: argilla/distilabel-intel-orca-kto

for ultrafeedback binarized conversations ex: argilla/ultrafeedback-binarized-preferences-cleaned-kto

```python
prompt_strategies.kto.llama3.argilla_chat(cfg, **kwargs)
```

```python
prompt_strategies.kto.llama3.intel(cfg, **kwargs)
```

```python
prompt_strategies.kto.llama3.ultra(cfg, **kwargs)
```

---

## prompt_strategies.kto.user_defined

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.kto.user_defined.html

User-defined KTO strategies

---

## prompt_strategies.orpo.chat_template

**URL:** https://docs.axolotl.ai/docs/api/prompt_strategies.orpo.chat_template.html

- Classes
  - Message
  - MessageList
  - ORPODatasetParsingStrategy
    - Methods
      - get_chosen_conversation_thread
      - get_prompt
      - get_rejected_conversation_thread
  - ORPOPrompter

chatml prompt tokenization strategy for ORPO

Strategy to parse chosen rejected dataset into messagelist

Dataset structure mappings

Map the data to extract everything up to the last turn

Single Turn prompter for ORPO

rejected_input_ids input_ids rejected_attention_mask attention_mask rejected_labels labels

chatml transforms for datasets with system, input, chosen, rejected

```python
prompt_strategies.orpo.chat_template.Message()
```

```python
prompt_strategies.orpo.chat_template.MessageList()
```

```python
prompt_strategies.orpo.chat_template.ORPODatasetParsingStrategy()
```

```python
prompt_strategies.orpo.chat_template.ORPODatasetParsingStrategy.get_chosen_conversation_thread(
    prompt,
)
```
# Models A detail: chat templates and server examples

Detail split from `llms-full-models-a.md` (Unsloth docs snapshot, pages 33–40). Prefer the template shipped in the Unsloth GGUF (`--jinja`) over hand-writing these; they are here for debugging and custom serving.

## gpt-oss

EOS is `<|return|>`. Valid channels: analysis, commentary, final; every message carries a channel.

```
<|start|>system<|message|>You are ChatGPT, a large language model trained by OpenAI.
Knowledge cutoff: 2024-06
Current date: 2025-08-05

Reasoning: medium

# Valid channels: analysis, commentary, final. Channel must be included for every message.<|end|><|start|>user<|message|>Hello<|end|><|start|>assistant<|channel|>final<|message|>Hi there!<|end|><|start|>user<|message|>What is 1+1?<|end|><|start|>assistant
```

## Granite 4.0

```
<|start_of_role|>system<|end_of_role|>You are a helpful assistant. Please ensure responses are professional, accurate, and safe.<|end_of_text|>
<|start_of_role|>user<|end_of_role|>Please list one IBM Research laboratory located in the United States. You should only output its name and location.<|end_of_text|>
<|start_of_role|>assistant<|end_of_role|>Almaden Research Center, San Jose, California<|end_of_text|>
```

## DeepSeek-V3.1 (hybrid think / non-think)

A BOS is forcibly added and EOS separates interactions. To avoid double BOS, call `tokenizer.encode(..., add_special_tokens=False)`; for llama.cpp/GGUF skip BOS (auto-added). Unsloth templates accept both `thinking=` and `enable_thinking=`; non-Unsloth templates can crash llama.cpp's minja renderer (`split method must have between 1 and 1 positional arguments...`).

Non-thinking (default per settings section; the thinking-mode heading in the snapshot contradicts this — check the template default): first-turn prefix

```
<｜begin▁of▁sentence｜>{system prompt}<｜User｜>{query}<｜Assistant｜></think>
```

Multi-turn context appends `{response}<｜end▁of▁sentence｜>` per turn; next prefix is `<｜User｜>{query}<｜Assistant｜></think>`.

Thinking: same but prefix ends `<｜Assistant｜><think>`. In multi-turn context the last turn's `<think>` is dropped while `</think>` is retained in every past turn.

Tool calling works in non-thinking mode only: `<｜begin▁of▁sentence｜>{system prompt}{tool_description}<｜User｜>{query}<｜Assistant｜></think>`.

## Qwen3-Coder

Non-thinking only; no `<think>` blocks; `enable_thinking=False` not required.

```
<|im_start|>user
Hey there!<|im_end|>
<|im_start|>assistant
What is 1+1?<|im_end|>
<|im_start|>user
2<|im_end|>
<|im_start|>assistant
```

Tool calling:

```
<|im_start|>user
What's the temperature in San Francisco now? How about tomorrow?<|im_end|>
<|im_start|>assistant
<tool_call>
<function=get_current_temperature>
<parameter=location>
San Francisco, CA, USA
</parameter>
</function>
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
{"temperature": 26.1, "location": "San Francisco, CA, USA", "unit": "celsius"}
</tool_response>
<|im_end|>
```

Building the prompt with the tokenizer (480B example; placeholder function returns a fixed 26.1 — replace with a real one):

```python
from transformers import AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("unsloth/Qwen3-Coder-480B-A35B-Instruct")
messages = [
    {"role": "user", "content": "What's the temperature in San Francisco now? How about tomorrow?"},
    {"content": "", "role": "assistant", "function_call": None, "tool_calls": [
        {"id": "ID", "function": {"arguments": {"location": "San Francisco, CA, USA"},
                                  "name": "get_current_temperature"}, "type": "function"},
    ]},
    {"role": "tool", "content": '{"temperature": 26.1, "location": "San Francisco, CA, USA", "unit": "celsius"}',
     "tool_call_id": "ID"},
]
prompt = tokenizer.apply_chat_template(messages, tokenize=False)
```

480B-A35B template fix (llama.cpp issue 14915): replace the first UD-Q2_K_XL file from the GGUF repo, re-run `snapshot_download` to override, or pass `--chat-template-file` with https://huggingface.co/unsloth/Qwen3-Coder-480B-A35B-Instruct/raw/main/chat_template.jinja

## llama-server + OpenAI client (GLM-4.6 / DeepSeek-V3.1 pattern)

```bash
./llama.cpp/llama-server \
    --model unsloth/GLM-4.6-GGUF/GLM-4.6-UD-TQ1_0.gguf \
    --alias "unsloth/GLM-4.6" \
    --threads -1 --n-gpu-layers 999 \
    -ot ".ffn_.*_exps.=CPU" \
    --prio 3 --temp 1.0 --top-p 0.95 --top-k 40 \
    --ctx-size 16384 --port 8001 --jinja
```

DeepSeek variant: model `DeepSeek-V3.1-Terminus-UD-TQ1_0.gguf`, alias `unsloth/DeepSeek-V3.1-Terminus`, `--min_p 0.01`, no temp/top-p/top-k in the snapshot command (set 0.6/0.95 per recommended settings).

```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:8001/v1", api_key="sk-no-key-required")
completion = client.chat.completions.create(
    model="unsloth/GLM-4.6",
    messages=[{"role": "user", "content": "What is 2+2?"}],
)
print(completion.choices[0].message.content)
```

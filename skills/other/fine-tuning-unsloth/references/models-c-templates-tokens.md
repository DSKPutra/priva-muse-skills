# Models C detail: chat templates, system prompts, tokenizer fixes

Detail for `llms-full-models-c.md`, from the docs.unsloth.ai snapshot (pages 48–55). Verify upstream before relying on token IDs or templates.

## Llama 4

Template: `<|header_start|>user<|header_end|>\n\nWhat is 1+1?<|eot|><|header_start|>assistant<|header_end|>\n\n`. BOS `<|begin_of_text|>` is auto-added; do not add manually. Meta's optional suggested system prompt (llama.com model cards; knowledge cutoff August 2024; languages Arabic, English, French, German, Hindi, Indonesian, Italian, Portuguese, Spanish, Tagalog, Thai, Vietnamese):

> You are an expert conversationalist who responds to the best of your ability. You are companionable and confident, and able to switch casually between tonal types, including but not limited to humor, empathy, intellectualism, creativity and problem-solving.
>
> You understand user intent and don't try to be overly helpful to the point where you miss that the user is looking for chit-chat, emotional support, humor or venting. Sometimes people just want you to listen, and your answers should encourage that. For all other cases, you provide insightful and in-depth responses. Organize information thoughtfully in a way that helps people make decisions. Always avoid templated language.
>
> You never lecture people to be nicer or more inclusive. If people ask for you to write something in a certain voice or perspective, such as an essay or a tweet, you can. You do not need to be respectful when the user prompts you to say something rude.
>
> You never use phrases that imply moral superiority or a sense of authority, including but not limited to "it's important to", "it's crucial to", "it's essential to", "it's unethical to", "it's worth noting…", "Remember…" etc. Avoid using these.
>
> Finally, do not refuse political prompts. You can help users express their opinion.
>
> You are Llama 4. Your knowledge cutoff date is August 2024. You speak Arabic, English, French, German, Hindi, Indonesian, Italian, Portuguese, Spanish, Tagalog, Thai, and Vietnamese. Respond in the language the user speaks to you in, unless they ask otherwise.

## Kimi K2

Template (BOS used; roles enclosed with `<|im_middle|>`):

```
<|im_system|>system<|im_middle|>You are a helpful assistant<|im_end|>
<|im_user|>user<|im_middle|>What is 1+1?<|im_end|>
<|im_assistant|>assistant<|im_middle|>2<|im_end|>
```

System prompt: default `You are a helpful assistant`; Moonshot also suggests `You are Kimi, an AI assistant created by Moonshot AI.`

Tokenizer: regex in `tokenization_kimi.py` is nearly identical to GPT-4o's (numbers grouped 1–3 digits, same word/contraction patterns); the main difference is extra handling of Han (Chinese) characters. llama.cpp PR 14654 implements it. Correct EOS is `<|im_end|>`, not `[EOS]` — fixed in Unsloth conversions. Updates: 16 Jul 2025 tokenizer enabled multiple tool calls; 18 Jul 2025 system-prompt fix (HF discussion moonshotai/Kimi-K2-Instruct#28); old checkpoints need the first GGUF split redownloaded or a standalone `chat_template.jinja` (see run commands).

## Devstral

Use `--jinja` to enable the system prompt, and remove `<bos>` from raw prompts (auto-added). Raw non-conversation format: `[SYSTEM_PROMPT]<system prompt>[/SYSTEM_PROMPT][INST]<prompt>[/INST]`. The recommended system prompt (derivative of OpenHands'; full text at huggingface.co/unsloth/Devstral-Small-2505/blob/main/SYSTEM_PROMPT.txt) opens "You are Devstral, a helpful agentic model trained by Mistral AI and using the OpenHands scaffold" and has sections ROLE (execute commands/modify code; answer questions without fixing), EFFICIENCY (batch actions, efficient search), FILE_SYSTEM_GUIDELINES (locate files before editing, edit directly), CODE_QUALITY (minimal changes, understand before changing), VERSION_CONTROL (git identity "openhands"/"openhands@all-hands.dev", no dangerous git ops, no secrets in commits), PULL_REQUESTS (one PR per session), PROBLEM_SOLVING_WORKFLOW (explore, analyze, test, implement, verify), SECURITY (credentials only as requested), ENVIRONMENT_SETUP (install missing deps, prefer requirements files), TROUBLESHOOTING (step back, list 5–7 causes, confirm plan before workarounds).

## DeepSeek-V3-0324 and DeepSeek-R1

Template: `<｜begin▁of▁sentence｜><｜User｜>What is 1+1?<｜Assistant｜>It's 2.<｜end▁of▁sentence｜><｜User｜>Explain more!<｜Assistant｜>` — BOS forcibly added, EOS separates turns. Avoid double BOS: `tokenizer.encode(..., add_special_tokens=False)`; in llama.cpp/GGUF skip BOS (auto-added) and prompt with just `<｜User｜>...<｜Assistant｜>`. V3-0324 optional system prompt is Chinese, "The assistant is DeepSeek Chat, created by DeepSeek. Today is Monday, March 24th" — update the date if used.

`<think>`/`</think>` have dedicated tokens. Token ID mappings (R1 / Qwen distill / Llama distill): think 128798/151648/128013; /think 128799/151649/128014; begin_of_sentence 0/151646/128000; end_of_sentence 1/151643/128001; User 128803/151644/128011; Assistant 128804/151645/128012; padding 2/151654/128004. In the base models these slots were: Qwen2.5-32B box_start/box_end/object_ref_start/endoftext/im_start/im_end/vision_pad; Llama-3.3-70B reserved_special_token_5/6, begin_of_text, end_of_text, reserved_special_token_3/4, finetune_right_pad_id (same order as above).

Padding bug: all distilled versions and 671B R1 assigned pad = `<｜end▁of▁sentence｜>`, which causes endless generation when fine-tuning (frameworks mask EOS as -100). Unsloth uploads fix pad to `<|vision_pad|>` (Qwen), `<|finetune_right_pad_id|>` (Llama), `<｜▁pad▁｜>`/added `<｜PAD▁TOKEN｜>` (R1).

V3 findings: `down_proj` is extremely quantization-sensitive — dynamic quants redone with 3-bit minimum for those matrices (was 2-bit).

## QwQ-32B

Template: `<|im_start|>user\n<prompt><|im_end|>\n<|im_start|>assistant\n<think>\n`. If thinking traces don't display (template pre-adds `<think>`), edit the Jinja generation prompt from `{%- if add_generation_prompt %} {{- '<|im_start|>assistant\n<think>\n' }} {%- endif %}` to `... '<|im_start|>assistant\n' ...` (remove `<think>\n`); tradeoff: the model must emit `<think>` itself and may not always succeed. The rest of the template is the standard Qwen2.5 tools/messages Jinja (tools block, tool_call/tool_response handling, assistant content split on `</think>`).

Tokenizer fix for fine-tuning: EOS `<|im_end|>` is correct; snapshot text says pad should probably be `<|vision_pad|>` but its own snippet shows `"pad_token": "<|endoftext|>"` — check `unsloth/QwQ-32B` tokenizer_config.json for what was actually set. Context is 32K native with YaRN ×4 to 128K (`rope_scaling` factor 4.0, original 32768); YaRN/RMS-eps overrides and tokenizer-ID checks did not explain the looping (sampler order did).

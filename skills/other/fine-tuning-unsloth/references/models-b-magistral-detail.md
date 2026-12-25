# Magistral detail: uploads, system prompts, test prompts, FP8

Detail for `llms-full-models-b.md`, from the docs.unsloth.ai snapshot (page 47). Verify upstream before relying on it.

## Uploads (all under `unsloth/`, Dynamic)

GGUF: `unsloth/Magistral-Small-2509-GGUF` (newest in snapshot), `Magistral-Small-2507-GGUF`, `Magistral-Small-2506-GGUF`.
Dynamic 4-bit (fine-tune/deploy): same three versions with `-unsloth-bnb-4bit` suffix.
Dynamic Float8 (2509 only): `Magistral-Small-2509-FP8-Dynamic` (vLLM format) and `Magistral-Small-2509-FP8-torchao` (TorchAO format), both for vLLM deployment; TorchAO FP8 in vLLM: https://docs.vllm.ai/en/latest/features/quantization/torchao.html

## Recommended system prompt — Magistral 2509 / 2507

```
First draft your thinking process (inner monologue) until you arrive at a response. Format your response using Markdown, and use LaTeX for any mathematical equations. Write both your thoughts and the response in the same language as the input.

Your thinking process must follow the template below:[THINK]Your thoughts or/and draft, like working through an exercise on scratch paper. Be as casual and as long as you want until you are confident to generate the response. Use the same language as the input.[/THINK]Here, provide a self-contained response.
```

## Recommended system prompt — Magistral 2506

```
A user will ask you to solve a task. You should first draft your thinking process (inner monologue) until you have derived the final answer. Afterwards, write a self-contained summary of your thoughts (i.e. your summary should be succinct but contain all the critical steps you needed to reach the conclusion). You should use Markdown to format your response. Write both your thoughts and summary in the same language as the task posed by the user. NEVER use \boxed{} in your response.

Your thinking process must follow the template below:
<think>
Your thoughts or/and draft, like working through an exercise on scratch paper. Be as casual and as long as you want until you are confident to generate a correct answer.
</think>

Here, provide a concise summary that reflects your reasoning and presents a clear final answer to the user. Don't mention that this is a summary.

Problem:
```

## Languages

English, French, German, Greek, Hindi, Indonesian, Italian, Japanese, Korean, Malay, Nepali, Polish, Portuguese, Romanian, Russian, Serbian, Spanish, Swedish, Turkish, Ukrainian, Vietnamese, Arabic, Bengali, Chinese, Farsi.

## Mistral vibe-check prompts

Easy (should always work): `How many "r" are in strawberry?` · `John is one of 4 children. The first sister is 4 years old. Next year, the second sister will be twice as old as the first sister. The third sister is two years older than the second sister. The third sister is half the ago of her older brother. How old is John?` · `9.11 and 9.8, which is greater?`
Medium (usually correct): `Think about 5 random numbers. Verify if you can combine them with addition, multiplication, subtraction or division to 133` · `Write 4 sentences, each with at least 8 words. Now make absolutely sure that every sentence has exactly one word less than the previous sentence.` · `If it takes 30 minutes to dry 12 T-shirts in the sun, how long does it take to dry 33 T-shirts?`
Hard (sometimes correct): `Pick 5 random words each with at least 10 letters. Print them out. Reverse each word and print it out. Then extract letters that are alphabetically sorted smaller than "g" and print them. Do not use code.` · `Exactly how many days ago did the French Revolution start? Today is June 4th, 2025.`

Snapshot sample outputs: strawberry answered 3 r's after a very long repetitive trace ending `\boxed{3}`; French Revolution answered 86,157 days (from 14 Jul 1789 to 4 Jun 2025) after a similarly long trace. Tests were designed against the full unquantized model.

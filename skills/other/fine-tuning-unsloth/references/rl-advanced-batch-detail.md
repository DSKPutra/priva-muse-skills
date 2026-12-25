# Unsloth RL detail: GRPO batch-flow examples and the truncated-completion KL issue

Detail for `llms-full-reinforcement-learning.md`, from the snapshot's Advanced RL Documentation page. Formulas and parameter definitions are in the main file; this file keeps the worked examples.

## Batch-flow examples

Notation: `[0,0,0]` is one microbatch of 3 samples, all generations of prompt 0. A new generation cycle starts every `steps_per_generation` steps; an optimizer update fires every `gradient_accumulation_steps` steps.

### Example 1 — updates twice per generation cycle

```
num_gpus = 1
per_device_train_batch_size = 3
gradient_accumulation_steps = 2
steps_per_generation = 4
effective_batch_size = 4 * 3 * 1 = 12
num_generations = 3
```

Cycle A: step 0 `[0,0,0]`, step 1 `[1,1,1]` → optimizer update, step 2 `[2,2,2]`, step 3 `[3,3,3]` → optimizer update. Cycle B repeats with prompts 4-7.

### Example 2 — one update per generation cycle

```
num_gpus = 1
per_device_train_batch_size = 3
steps_per_generation = gradient_accumulation_steps = 4
effective_batch_size = 4 * 3 * 1 = 12
num_generations = 3
```

Cycle A: steps 0-3 are `[0,0,0]`, `[1,1,1]`, `[2,2,2]`, `[3,3,3]`, with the optimizer update only at step 3. Cycle B repeats with prompts 4-7.

### Example 3 — generations not aligned to microbatches

```
num_gpus = 1
per_device_train_batch_size = 3
steps_per_generation = gradient_accumulation_steps = 4
effective_batch_size = 4 * 3 * 1 = 12
num_generations = 4
unique_prompts = effective_batch_size / num_generations = 3
```

Cycle A: step 0 `[0,0,0]`, step 1 `[0,1,1]`, step 2 `[1,1,3]`, step 3 `[3,3,3]` → optimizer update. (As printed in the snapshot; note prompt 2 never appears and prompt 3 appears four times across steps 2-3 — treat the exact arrangement as illustrative, not a scheduling guarantee.) Cycle B is the same pattern shifted by 4: `[4,4,4]`, `[4,5,5]`, `[5,5,6]`, `[6,6,6]`.

### Example 4 — two prompts per microbatch

```
num_gpus = 1
per_device_train_batch_size = 6
steps_per_generation = gradient_accumulation_steps = 2
effective_batch_size = 2 * 6 * 1 = 12
num_generations = 3
unique_prompts = 4
```

Cycle A: step 0 `[0,0,0, 1,1,1]`, step 1 `[2,2,2, 3,3,3]` → optimizer update. Cycle B: `[4,4,4, 5,5,5]`, `[6,6,6, 7,7,7]`.

## `mask_truncated_completions` KL NaN

DAPO recommends excluding truncated completions from the loss, but the snapshot's advanced page warns to leave the flag off because of a KL bug:

```python
# If mask_truncated_completions is enabled, zero out truncated completions in completion_mask
if self.mask_truncated_completions:
    truncated_completions = ~is_eos.any(dim=1)
    completion_mask = completion_mask * (~truncated_completions).unsqueeze(1).int()
```

When many completions are truncated this can zero out every `completion_mask` entry, making `n_mask_per_reward = 0` and KL NaN. Source cited: github.com/unslothai/unsloth-zoo/blob/e705f7cb50aa3470a0b6e36052c61b7486a39133/unsloth_zoo/rl_replacements.py#L184. The guide/tutorial pages' hint blocks still show `mask_truncated_completions=True` as an option to try; the advanced page's warning is the later, more specific guidance.

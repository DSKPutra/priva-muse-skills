# Unsloth LoRA detail: gradient accumulation, alpha/rank, target modules, verifying updates

Detail for `llms-full-fine-tuning.md`, from the same docs.unsloth.ai snapshot (pages 15-19 of the former `llms-full.md` dump). Claims are as of that snapshot — verify upstream before relying on them.

## Effective batch size equivalences

Effective batch size = `batch_size * gradient_accumulation_steps`. For 32 samples per update, all of these update identically but differ hugely in hardware cost: `32×1`, `16×2`, `8×4`, `4×8`, `2×16`, `1×32`. The first uses the most VRAM and will OOM on most GPUs; the last uses the least VRAM at slightly slower training. To avoid OOM, prefer a smaller `batch_size` and raise `gradient_accumulation_steps` to reach the target effective batch size (recommended 16, e.g. 2×8; workable range 4-16).

Unsloth claims its gradient-accumulation bug fixes make batch size and accumulation fully equivalent (unsloth.ai/blog/gradient): before the fix, combinations with the same effective batch size (b1/g16, b2/g8, b4/g4, b8/g2, b16/g1 at effective 16) produced diverging loss curves under standard accumulation; after it, the curves align regardless of how the effective size is reached.

## Alpha, rank and rsLoRA

LoRA merges as Ŵ = W + (alpha / rank) × AB, so keep alpha/rank at least 1: set `lora_alpha = r` (ratio 1, reliable baseline) or `lora_alpha = 2 * r` (ratio 2, learns more aggressively). Rank-Stabilized LoRA (arxiv.org/abs/2312.03732) instead scales by alpha / sqrt(rank), theoretically optimal among the scalings compared in that paper; enable with `use_rslora = True`, which can improve stability at higher ranks. LoftQ (arxiv.org/abs/2310.08659), via `loftq_config`, initializes the LoRA matrices from the top-r singular vectors of the pretrained weights — can improve accuracy but may spike memory at training start.

One inconsistency in the snapshot: the underfitting advice says rank should at least equal alpha, while the alpha guidance recommends alpha = r or 2r. Follow the alpha guidance (alpha = r or 2r) and treat the underfitting line as "raise both together".

## Target modules evidence

Per the QLoRA paper (arxiv.org/pdf/2305.14314) and Unsloth's experiments, apply LoRA to both attention (`q_proj, k_proj, v_proj, o_proj`) and MLP/FFN (`gate_proj, up_proj, down_proj`) layers; targeting all major linear layers is what lets LoRA approach full fine-tuning quality. In the snapshot's RougeL comparison, QLoRA-All (attention + FFN) performed best overall, ahead of QLoRA-FFN only, then QLoRA-Attention only. Removing modules to save memory is strongly advised against — the savings are minimal.

Training on completions only (masking user/instruction tokens) is also from the QLoRA paper: roughly a 1% / few-percentage-point accuracy gain, especially for multi-turn conversational fine-tunes; the snapshot's conversational notebooks apply it (colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Llama3.2_(1B_and_3B)-Conversational.ipynb). The `train_on_responses_only` code for Llama and Gemma header formats is in the main document.

## Verifying LoRA weight updates

Do not use `np.allclose()` to check whether adapter weights changed after training: it can miss subtle but meaningful changes, particularly in LoRA A, which starts from small Gaussian values, under loose tolerances. Instead use checksum/hash comparison (e.g. MD5), the sum of absolute differences between tensors, manual tensor statistics (mean, variance), or `np.array_equal()` where exact equality is the question. (Snapshot credits github.com/unslothai/unsloth issue 3035 contributors.)

## Over/underfitting notes beyond the main document

The remedy lists are in the main document; three specifics live here. First, learning-rate direction depends on run length both ways: a high rate often overfits short runs while longer runs may tolerate it, and raising the rate can fix underfitting on short runs where lowering it helps long ones — experiment rather than assuming. Second, `lora_dropout` ~0.1 is a weaker remedy than it looks: research cited in the snapshot (arxiv.org/abs/2410.09692) finds dropout an unreliable regularizer for the short runs typical of fine-tuning, and `lora_dropout = 0` is Unsloth's optimized path. Third, for underfitting the snapshot puts useful rank typically at 4-64, larger for smaller models and more complex datasets — narrower than the 8-128 menu in the defaults.

## Detail Files

- `~/workspace/custom-skills/fine-tuning-unsloth/references/llms-full-fine-tuning.md` — main document: model choice, datasets, hyperparameter defaults, training and saving. Open with `muse.read` first for any fine-tuning task.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/fine-tuning-datasets-detail.md` — format examples, synthetic data, `to_sharegpt`, vision data. Open with `muse.read` when formatting or generating a dataset.
- `~/workspace/custom-skills/fine-tuning-unsloth/references/fine-tuning-ollama-tutorial.md` — Llama-3 + Ollama notebooks and GGUF export steps. Open with `muse.read` when exporting to Ollama.

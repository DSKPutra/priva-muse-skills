# Axolotl — API

Index to a scraped snapshot of 150 pages from https://docs.axolotl.ai/docs/api/ (module page: `.../api/<module>.html`). No version or scrape date was recorded, so verify signatures — especially `monkeypatch.*`, `kernels.*`, collators — against the installed version; this is a map, not a stable public API. Signatures omit the `axolotl.` prefix. Most use is YAML-driven via the CLI; this surface is what it calls and plugins hook into. Full sections are in the detail files at the end — open only the one you need.

## CLI

`cli.main` defines the Click commands: train/fine-tune, `evaluate`, `fetch` (example configs, DeepSpeed configs), `inference` (optionally Gradio), `merge_lora`, merge sharded FSDP weights, and `preprocess`. Each command module follows the same pattern — `do_cli(config=Path(...), **kwargs)` parses config/CLI args, then a `do_*` function does the work:

- `cli.train.do_train(cfg, cli_args)` — loads dataset(s), calls `axolotl.train.train`, then the plugin manager's `post_train_unload`.
- `cli.evaluate.do_evaluate(cfg, cli_args)` — loads dataset(s), calls `evaluate.evaluate(cfg, dataset_meta)`, writes metrics to disk.
- `cli.inference.do_inference(cfg, cli_args)` / `do_inference_gradio(...)` — generation loop or Gradio UI, optional chat template. `cli.preprocess.do_preprocess(cfg, cli_args)` preprocesses the dataset.
- `cli.merge_lora.do_merge_lora(cfg)` — `merge_and_unload` of LoRA adapters into the base model. Note `do_cli` overwrites config values to make merging work (`load_in_8bit=False`, `load_in_4bit=False`, `flash_attention=False`, etc.).
- `cli.quantize.do_quantize(config, cli_args)` — torchao post-training quantization.
- `cli.vllm_serve.do_vllm_serve(config, cli_args)` — vLLM server for online RL; args class `AxolotlScriptArguments(reasoning_parser='', enable_reasoning=None)`.
- `cli.merge_sharded_fsdp_weights.merge_fsdp_weights(checkpoint_dir, output_path, safe_serialization=False, remove_checkpoint_dir=False)` — CPU-bound merge of `SHARDED_STATE_DICT` checkpoints to `model.safetensors`/`pytorch_model.bin`.
- `cli.delinearize_llama4.do_cli(model, output)` — converts a patched/linearized Llama-4 HF model (separated projections) back to fused-projection HF format.

Also:
- `cli.config` — `load_cfg(config, **kwargs)` loads/validates config and does setup; `check_remote_config(config)` accepts an HTTPS URL, parses JSON then YAML (YAML preferred), writes a local file and returns its path; `choose_config(path)` picks among `.yml`/`.yaml` files, prompting if several; `prepare_plugins(cfg)` registers plugins.
- `cli.args` — dataclasses `TrainerCliArgs`, `EvaluateCliArgs`, `InferenceCliArgs(prompter)`, `PreprocessCliArgs` (debug/download/iterable options), `QuantizeCliArgs(base_model, weight_dtype, activation_dtype, quantize_embedding, group_size, output_dir, hub_model_id)`, `VllmServeCliArgs`.
- `cli.utils.train` — `build_command`, `generate_config_files(config, sweep)`, `launch_training(cfg_file, launcher, cloud, kwargs, ...)`.
- `cli.utils.sweeps.generate_sweep_configs(base_config, sweeps_config)` — recursively expands sweep values into configs; `_` holds lists of override dicts, e.g. `{'learning_rate': [0.1, 0.01], '_': [{'load_in_8bit': True, 'adapter': 'lora'}, {'load_in_4bit': True, 'adapter': 'qlora'}]}`.
- `cli.utils.fetch.fetch_from_github(dir_prefix, dest_dir=None, max_workers=5)` syncs a repo directory (new/changed only); `cli.utils.load.load_model_and_tokenizer(cfg, inference=False)`; `cli.utils.args` builds Click options from Pydantic/dataclass fields and drops `None` kwargs; `cli.checks` warns on missing accelerate config and checks HF token (skipped if `HF_HUB_OFFLINE=1`); `cli.cloud.modal_.ModalCloud(config, app=None)`/`run_cmd(cmd, run_folder, volumes=None)` run on Modal with volume reload/commit (`cli.cloud.base.Cloud` is the abstract base); `cli.art` prints the logo.

Top-level: `train` (`execute_training(cfg, trainer, resume_from_checkpoint)`, model card, untrained-token fix, saving configs/model, RL reference model, signal handler), `evaluate` (`evaluate_dataset(trainer, dataset, dataset_type, flash_optimum=False)`), `convert` (JSON↔JSONL classes), `logging_config` (`configure_logging()`; WARNING+ generally, `axolotl.*` at INFO+, via `LOG_LEVEL`/`AXOLOTL_LOG_LEVEL`).

## Config schemas (`utils.schemas.*`)

Pydantic subsets composing the YAML config; `AxolotlInputConfig` wraps all options, `AxolotlConfigWCapabilities` validates GPU capabilities.

- `datasets`: `SFTDataset`, `DPODataset`, `KTODataset`, `PretrainingDataset`, `StepwiseSupervisedDataset`, `UserDefinedDPOType`.
- `training`: `HyperparametersConfig`, `JaggedLRConfig` (ReLoRA), `LrGroup`. `model`: `ModelInputConfig`, `ModelOutputConfig`, `SpecialTokensConfig`. `peft`: `LoraConfig`, `PeftConfig`, `LoftQConfig`, `ReLoRAConfig`.
- `enums`: `ChatTemplate`, `CustomSupportedOptimizers`, `RLType`, `RingAttnFunc`. `trl`: `TRLConfig`. `multimodal`: `MultiModalConfig`.
- `integrations`: `CometConfig`, `GradioConfig`, `LISAConfig`, `MLFlowConfig`, `OpenTelemetryConfig`, `RayConfig`, `WandbConfig`.
- `utils.handle_legacy_message_fields_logic(data)` — backwards compatibility: legacy `message_field_role`/`message_field_content` map onto the newer `message_property_mappings: {role: ..., content: ..., <extra>: ...}` system.

## Trainers and builders (`core.*`)

- `core.trainers.base.AxolotlTrainer(*args, bench_data_collator=None, eval_data_collator=None, dataset_tags=None, **kwargs)` extends HF `Trainer`; overrides `log`, `store_metrics(metrics, train_eval='train', reduction='mean')`, and `push_to_hub` to force-add dataset tags (same override in `core.trainers.dpo.trainer.AxolotlDPOTrainer`).
- `core.trainers.trl`: `AxolotlCPOTrainer`, `AxolotlKTOTrainer`, `AxolotlORPOTrainer`, `AxolotlPRMTrainer`, `AxolotlRewardTrainer` — TRL trainers with Axolotl helpers.
- `core.trainers.grpo.trainer`: `AxolotlGRPOTrainer`, `AxolotlGRPOSequenceParallelTrainer(model, reward_funcs, args, train_dataset, eval_dataset, processing_class, callbacks, optimizers, peft_config, ...)`. Its sampler (`grpo.sampler.SequenceParallelRepeatRandomSampler`) gives sequence-parallel ranks identical data and repeats indices/batches for multiple completions/updates.
- `core.trainers.mamba.AxolotlMambaTrainer` (Mamba loss handling); `integrations.kd.trainer.AxolotlKDTrainer` (knowledge distillation, overrides `compute_loss`).
- Mixins: `mixins.optimizer` (`OptimizerMixin`, `OptimizerInitMixin` for TRL trainers without `optimizer_cls_and_kwargs`), `mixins.scheduler.SchedulerMixin.create_scheduler(num_training_steps, optimizer=None)`, `mixins.rng_state_loader.RngLoaderMixin` (temporary checkpoint-resume RNG fix pending transformers PR 37162).
- Builders: `core.builders.base.TrainerBuilderBase(cfg, model, tokenizer, processor=None)`; `builders.causal.HFCausalTrainerBuilder` (causal/reward via TRL); `builders.rl.HFRLTrainerBuilder` (TRL RLHF).
- `core.training_args`: `AxolotlTrainingArguments` plus `AxolotlCPOConfig(simpo_gamma=None)`, `AxolotlKTOConfig`, `AxolotlORPOConfig`, `AxolotlPRMConfig`, `AxolotlRewardConfig`. The causal args duplicate HF `TrainingArguments` because it has no default `output_dir`, so it cannot be a mixin.
- Chat internals: `core.chat.messages` (`Chats`, `Messages`, `MessageContents`, roles/content types incl. image/audio/tool calls, `PreferenceChats`, `ChatFormattedChats`), `core.chat.format.{chatml,llama3x,shared}`, `core.datasets.chat.TokenizedChatDataset`, `core.datasets.transforms.chat_builder.chat_message_transform_builder(train_on_inputs=False, conversations_field='messages', message_field_role=None, message_field_content=None, message_field_training=None)`.

## Datasets, prompt strategies

- `common.datasets.load_datasets(cfg, cli_args=None, debug=False)` and `load_preference_datasets(cfg, cli_args=None)` return `TrainDatasetMeta(train_dataset, eval_dataset=None, total_num_steps=None)`; `sample_dataset(dataset, num_samples)` samples with replacement. `utils.data.sft.prepare_datasets(cfg, tokenizer, processor=None)` prepares SFT train/eval sets; `datasets.TokenizedPromptDataset` wraps a text-file stream; `utils.data.streaming` handles streaming datasets.
- Chat-template strategy (`prompt_strategies.chat_template`): `ChatTemplatePrompter(tokenizer, chat_template, processor=None, max_length=2048, field_messages='messages', field_system='system', field_tools='tools', field_thinking='reasoning_content', message_property_mappings=None, drop_system_message=False, ...)` with `build_prompt(conversation, add_generation_prompt=False, images=None, tools=None)`; `ChatTemplateStrategy(prompter, tokenizer, train_on_inputs, sequence_len, roles_to_train=None, train_on_eos=None, train_on_eot=None, eot_tokens=None, split_thinking=False)`. Mistral variants and a config loader exist.
- `prompt_strategies.user_defined.UserDefinedDatasetConfig` for YAML-defined formats (defaults: fields `system`/`instruction`/`input`/`output`, format `'{instruction} {input} '`).
- `prompt_strategies.stepwise_supervised` expects columns `prompt`, `completions` (list of steps), `labels` (per-step correctness) — for CoT/reward modelling; options include `step_separator='\n'`, `train_on_last_step_only=False`.
- `prompt_strategies.llama2_chat` uses dataset `type: llama2_chat` with `{'conversations': [{'from': 'human', 'value': ...}, {'from': 'gpt', 'value': ...}]}` (optional leading `system`); the docs warn not to set `special_tokens:` unless sure. `prompt_strategies.orcamini` uses `type: orcamini`, system prompt marked `### System:`, not suited/tested for multi-turn.
- Other SFT strategies: `input_output`, `completion`, `alpaca_w_system` (incl. OpenOrca), `alpaca_chat`, `alpaca_instruct`, `pygmalion`, `metharme`, `messages.chat`, `base`; `prompt_tokenizers` strategies mostly take `(prompter, tokenizer, train_on_inputs=False, sequence_len=2048)`.
- Preference strategies: `dpo.chatml`, `dpo.llama3`, `dpo.zephyr`, `dpo.passthrough` (zero processing), `dpo.user_defined`, `dpo.chat_template.argilla_chat(cfg, dataset_idx=0)` (chosen/rejected are full conversations; history taken from `chosen`), `kto.chatml` / `kto.llama3` / `kto.user_defined`, `orpo.chat_template` (`ORPODatasetParsingStrategy`, `ORPOPrompter`), `bradley_terry.llama3.icr`. The chatml/llama3 DPO and KTO modules expose `argilla_chat`, `icr`, `intel`, `ultra` transforms for Argilla/Intel-Orca/UltraFeedback-style data.

## Loading, adapters, plugins

- `loaders.model.ModelLoader(cfg, tokenizer, inference=False, reference_model=False).load()` orchestrates device mapping, quantization, attention, adapters, optimizations. `loaders.patch_manager.PatchManager(cfg, model_config, inference=False)` applies pre-load, post-plugin-pre-load and post-load patches.
- `loaders.tokenizer.load_tokenizer(cfg)`; `modify_tokenizer_files(tokenizer_path, token_mappings, output_dir)` rewrites added-token strings and returns the new path — only for reserved tokens added to the tokenizer, not existing vocab.
- `loaders.adapter`: `setup_quantized_meta_for_peft(model)` / `setup_quantized_peft_meta_for_training(model)` swap `quant_state.to` for a dummy and back so PEFT does not move quant state to the meta device (LoRA/QLoRA loading).
- Also `loaders.processor` (multimodal), `loaders.constants`, `models.mamba.modeling_mamba`.
- Plugins (`integrations.base`): subclass `BasePlugin`; hooks: `register`, `load_datasets`, `pre_model_load`, `post_model_build` (before adapters), `pre_lora_load`, `post_lora_load`, `post_model_load`, `post_trainer_create`, `create_optimizer`, `create_lr_scheduler`, `add_callbacks_pre_trainer`, `add_callbacks_post_trainer`, `post_train`, `post_train_unload` (all taking `cfg`, plus `model`/`trainer` where relevant), plus collator/trainer/input-args/training-args getters. `PluginManager` is a singleton; plugin names are `module_name.class_name`, imported dynamically; first non-`None` wins for optimizer/scheduler/collator/trainer. Plugins can live anywhere installed. `BaseOptimizerFactory.get_decay_parameter_names(model)` filters decay by layer type and `bias`/`norm` names.
- Integration args: `spectrum.args.SpectrumArgs`, `liger.args.LigerArgs`, `lm_eval.args.LMEvalArgs`, `cut_cross_entropy.args.CutCrossEntropyArgs`, plus `grokfast.optimizer`.

## Utilities

- `utils.freeze.freeze_layers_except(model, regex_patterns)` freezes everything except matches, in place. Periods in patterns are literal, not wildcards; anchor with `^` and end with `\)` to match a whole name, and an optional index range follows, e.g. `^model.embed_tokens.weight\([:32000]`.
- `utils.schedulers`: `get_cosine_schedule_with_min_lr(optimizer, num_warmup_steps, num_training_steps, min_lr_ratio=0.0)`, cosine with quadratic warmup, `RexLR`, `InterpolatingLogScheduler`, `JaggedLRRestartScheduler` (per-ReLoRA-restart warmups). `utils.optimizers.adopt.adopt(...)` is the ADOPT functional optimizer.
- `utils.quantization` (torchao): `get_quantization_config(weight_dtype, activation_dtype=None, group_size=None)`, `prepare_model_for_qat(...)`, `convert_qat_model(model, quantize_embedding=False)`, `quantize_model(...)`; `utils.callbacks.qat.QATCallback(cfg)` toggles fake quantization.
- `utils.trainer.setup_trainer(cfg, train_dataset, eval_dataset, model, tokenizer, processor, total_num_steps, model_ref=None, peft_config=None)`; `drop_long_seq(sample, sequence_len=2048, min_sequence_len=2)` and `add_position_ids` / `add_pose_position_ids(sample, max_context_len=32768, split_on_token_ids=None, chunks=2)` handle single-example and batched data.
- `utils.distributed`: `barrier`, `cleanup_distributed`, `is_distributed`, `is_main_process` (True when not distributed), `compute_and_broadcast(fn, rank=0)`, gather/reduce-broadcast helpers, rank-0-first context. `utils.ctx_managers.sequence_parallel.SequenceParallelContextManager` slices batches across a sequence-parallel group via forward hooks.
- `utils.lora.get_lora_merged_state_dict(model)` (merged weights, model untouched); `utils.model_shard_quant.load_and_quantize(...)` for FSDP CPU/meta loading; `utils.chat_templates`, `utils.tokenization` (RL-debug token colours), `utils.dict` (`DictDefault`, `remove_none_values`), `utils.bench.check_cuda_device(default_value)`.
- Data/callbacks: collators (`utils.collators.batching` pads inputs/labels/position_ids for packed sequences, `label_pad_token_id=-100`; `mm_chat`, `mamba`, `core`), `utils.samplers.multipack.MultipackBatchSampler` (first-fit-decreasing or sequential packing), callbacks for perplexity (`stride=512`), MLflow/Comet config saving, LISA, QAT, profiling.

## Monkey patches and kernels

- `monkeypatch.lora_kernels.apply_lora_kernel_patches(model, cfg)` applies Triton LoRA MLP/attention kernels; it skips patching unless adapters have no dropout and no bias. `kernels.lora`, `kernels.swiglu` (`x * sigmoid(x) * up`), `kernels.geglu` (in-place backward), `kernels.quantize.dequantize(W, quant_state=None, out=None)` (fast NF4 via bitsandbytes, CUDA streams on bnb >0.43.3), `kernels.utils`.
- Multipack: `monkeypatch.data.batch_dataset_fetcher` apply/remove dataloader patch for packed-index batches; `monkeypatch.multipack` (packing v2), `mixtral`, `llama_patch_multipack` (SDPA), `monkeypatch.utils` (`get_cu_seqlens`, `mask_2d_to_4d`).
- Flash-attention hijacks: `llama_attn_hijack_flash`, `llama_attn_hijack_xformers`, `mistral_`, `stablelm_`, `btlm_`, `llama_expand_mask`; `transformers_fa_utils` casts PEFT-upcast layer-norm outputs back to fp16/bf16.
- Memory/training patches: gradient-checkpoint offload to CPU (`offload_cpu`, small perf cost) or disk (`offload_disk` DISCO, async save + prefetch thread), `monkeypatch.relora.ReLoRACallback(cfg)` (merges LoRA and saves full checkpoints, minus the initial full fine-tune), `monkeypatch.trainer_fsdp_optim.patch_training_loop_for_fsdp()` (FSDP optimizer-save fix for transformers 4.47.0), `monkeypatch.unsloth_` optimizations.

## Module index (150)

- CLI/entry: cli.args, cli.art, cli.checks, cli.cloud.base, cli.cloud.modal_, cli.config, cli.delinearize_llama4, cli.evaluate, cli.inference, cli.main, cli.merge_lora, cli.merge_sharded_fsdp_weights, cli.preprocess, cli.quantize, cli.train, cli.utils, cli.utils.args, cli.utils.fetch, cli.utils.load, cli.utils.sweeps, cli.utils.train, cli.vllm_serve, train, evaluate, convert, logging_config, API Reference index.
- Core: core.builders.base, core.builders.causal, core.builders.rl, core.chat.format.chatml, core.chat.format.llama3x, core.chat.format.shared, core.chat.messages, core.datasets.chat, core.datasets.transforms.chat_builder, core.trainers.base, core.trainers.dpo.trainer, core.trainers.grpo.sampler, core.trainers.grpo.trainer, core.trainers.mamba, core.trainers.mixins.optimizer, core.trainers.mixins.rng_state_loader, core.trainers.mixins.scheduler, core.trainers.trl, core.trainers.utils, core.training_args.
- Prompt (SFT/chat): prompt_strategies.alpaca_chat, alpaca_instruct, alpaca_w_system, base, chat_template, completion, input_output, llama2_chat, messages.chat, metharme, orcamini, pygmalion, stepwise_supervised, user_defined, prompt_tokenizers (all under prompt_strategies. unless shown).
- Prompt (preference): prompt_strategies.bradley_terry.llama3, dpo.chat_template, dpo.chatml, dpo.llama3, dpo.passthrough, dpo.user_defined, dpo.zephyr, kto.chatml, kto.llama3, kto.user_defined, orpo.chat_template.
- Loaders/integrations: loaders.adapter, loaders.constants, loaders.model, loaders.patch_manager, loaders.processor, loaders.tokenizer, integrations.base, integrations.cut_cross_entropy.args, integrations.grokfast.optimizer, integrations.kd.trainer, integrations.liger.args, integrations.lm_eval.args, integrations.spectrum.args, models.mamba.modeling_mamba.
- Schemas: utils.schemas.config, datasets, enums, integrations, model, multimodal, peft, training, trl, utils.
- Utilities: common.architectures, common.const, utils.bench, utils.chat_templates, utils.ctx_managers.sequence_parallel, utils.dict, utils.distributed, utils.freeze, utils.lora, utils.model_shard_quant, utils.optimizers.adopt, utils.quantization, utils.schedulers, utils.tokenization, utils.trainer.
- Data/callbacks: common.datasets, datasets, utils.callbacks.comet_, lisa, mlflow_, perplexity, profiler, qat, utils.collators.batching, utils.collators.core, utils.collators.mamba, utils.collators.mm_chat, utils.data.sft, utils.data.streaming, utils.samplers.multipack.
- Monkeypatch/kernels: kernels.geglu, kernels.lora, kernels.quantize, kernels.swiglu, kernels.utils, monkeypatch.btlm_attn_hijack_flash, data.batch_dataset_fetcher, gradient_checkpointing.offload_cpu, gradient_checkpointing.offload_disk, llama_attn_hijack_flash, llama_attn_hijack_xformers, llama_expand_mask, llama_patch_multipack, lora_kernels, mistral_attn_hijack_flash, mixtral, multipack, relora, stablelm_attn_hijack_flash, trainer_fsdp_optim, transformers_fa_utils, unsloth_, utils.

## Detail Files

Sections for every module above, in `~/workspace/custom-skills/fine-tuning-axolotl/references/`. Open with `muse.read` only the file covering the module you need:

- `api-cli.md` — 27 modules: all `cli.*`, `train`, `evaluate`, `convert`, `logging_config`, API Reference index.
- `api-core.md` — 20 `core.*` modules: trainers, builders, mixins, training args, chat messages/formats/datasets.
- `api-prompt-sft.md` — 15 modules: SFT/chat `prompt_strategies.*` and `prompt_tokenizers`.
- `api-prompt-preference.md` — 11 modules: DPO/KTO/ORPO/Bradley-Terry prompt strategies.
- `api-loaders-integrations.md` — 14 modules: `loaders.*`, `integrations.*`, `models.mamba.modeling_mamba`.
- `api-utils-schemas.md` — 10 `utils.schemas.*` Pydantic config subsets.
- `api-utils.md` — 15 modules: general `utils.*`/`common.*` (freeze, schedulers, quantization, distributed, trainer helpers).
- `api-utils-data.md` — 15 modules: dataset loading/preparation, collators, multipack sampler, callbacks.
- `api-monkeypatch-kernels.md` — 23 modules: `monkeypatch.*` and `kernels.*` internals.

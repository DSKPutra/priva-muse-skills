# DeepSpeed Configuration JSON — key inventory

Source: https://www.deepspeed.ai/docs/config-json/ — keys, types,
constraints, and optimizer examples. Verify defaults against the live page
before relying on them.

## Batch size

`train_batch_size` [int], `train_micro_batch_size_per_gpu` [int],
`gradient_accumulation_steps` [int]. Identity:
`train_batch_size = train_micro_batch_size_per_gpu × gradient_accumulation_steps × number of GPUs`.
Specify only two of the three; DeepSpeed infers the third.

## Optimizer and scheduler

`optimizer` [dict], `scheduler` [dict]. DeepSpeed calls the scheduler's
`step()` at every training step when `model_engine.step()` executes.

Adam supports two extra params beyond `torch.optim.Adam`; 1-bit Adam adds
three, and 0/1 Adam and 1-bit LAMB add their own — see examples below.

```json
"optimizer": {"type": "Adam", "params": {"lr": 0.001, "betas": [0.8, 0.999], "eps": 1e-8, "weight_decay": 3e-7}}
```

```json
"optimizer": {"type": "OneBitAdam", "params": {"lr": 0.001, "betas": [0.8, 0.999], "eps": 1e-8, "weight_decay": 3e-7, "freeze_step": 400, "cuda_aware": false, "comm_backend_name": "nccl"}}
```

```json
"optimizer": {"type": "ZeroOneAdam", "params": {"lr": 1e-3, "weight_decay": 0.01, "bias_correction": false, "var_freeze_step": 1000, "var_update_scaler": 16, "local_step_scaler": 1000, "local_step_clipper": 16, "cuda_aware": false, "comm_backend_name": "nccl"}}
```

```json
"optimizer": {"type": "OneBitLamb", "params": {"lr": 11e-3, "weight_decay": 0.01, "bias_correction": false, "max_coeff": 0.3, "min_coeff": 0.01, "freeze_step": 1000, "cuda_aware": false, "comm_backend_name": "nccl", "coeff_beta": 0.9, "factor_max": 4.0, "factor_min": 0.5, "factor_threshold": 0.1}}
```

## Communication

`communication_data_type` [string], `prescale_gradients` [bool],
`gradient_predivide_factor` [float], `sparse_gradients` [bool].

## Mixed precision and clipping

- `fp16`: `enabled`, `auto_cast` [bool]; `loss_scale` [float],
  `initial_scale_power`, `loss_scale_window`, `hysteresis`,
  `min_loss_scale` [int]; `consecutive_hysteresis` [bool]. Cannot combine
  with `amp`.
- `bf16`: `enabled` [bool]. Cannot combine with `fp16` or `amp`; the page
  states it is not compatible with ZeRO (verify — this may have changed).
- `amp`: `enabled` [bool], plus various params. Cannot combine with `fp16`.
- `gradient_clipping` [float], e.g. `{"gradient_clipping": 1.0}`.

Typical FP16 block:

```json
"fp16": {"enabled": true, "loss_scale": 0, "loss_scale_window": 1000, "hysteresis": 2, "consecutive_hysteresis": false, "min_loss_scale": 1}
```

## ZeRO (`zero_optimization` [dict])

Booleans: `allgather_partitions`, `overlap_comm`, `reduce_scatter`,
`contiguous_gradients`, `load_from_fp32_weights`, `grad_hooks`,
`round_robin_gradients`, `stage3_gather_16bit_weights_on_model_save`,
`zero_quantized_weights`, `zero_quantized_gradients`,
`log_trace_cache_warnings`.
Integers: `allgather_bucket_size`, `reduce_bucket_size`,
`stage3_max_live_parameters`, `stage3_max_reuse_distance`,
`stage3_prefetch_bucket_size`, `stage3_param_persistence_threshold`,
`stage3_module_granularity_threshold` (default 0; module granularity =
parameter_count / (1 + descendant_count); below threshold a module is
fine-grained and treated as an integral unit during parameter fetching,
reducing hook overhead), `zero_hpz_partition_size`.
Deprecated: `cpu_offload` [bool] — use `offload_optimizer` instead.

- `offload_param` [dict]: parameter offloading to CPU/NVMe, ZeRO stage 3
  only. Keys include `device` (assertion if unspecified/unsupported),
  `pin_memory` [bool], `buffer_count`, `buffer_size`, `max_in_cpu` [int].
- `offload_optimizer` [dict]: optimizer computation/state offloading; CPU
  with stages 1/2/3, NVMe stage 3 only. Keys include `device`,
  `pin_memory`, `buffer_count`.
- Async I/O (NVMe, Linux libaio): `block_size`, `queue_depth`,
  `thread_count` [int]; `single_submit`, `overlap_events` [bool].

## Profiling, autotuning, flops profiler

`ignore_unused_parameters` [bool], `steps_per_print` [int],
`wall_clock_breakdown` [bool], `dump_state` [bool], `results_dir` [string],
`start_profile_step`, `end_profile_step` [int].
Autotuner: `max_train_batch_size`, `num_tuning_micro_batch_sizes`,
`tuner_early_stopping`, `tuner_num_trials` [int].
Flops profiler: `profile_step`, `module_depth`, `top_modules` [int],
`output_file` [string].

## Activation checkpointing

`partition_activations`, `cpu_checkpointing`,
`contiguous_memory_optimization`, `synchronize_checkpoint_boundary` [bool];
`number_checkpoints` [int].

## Sparse attention and data efficiency

`sparse_attention` [dict]. `data_efficiency` [dict] with `data_routing`,
`data_sampling`, `random_ltd`, `curriculum_learning` [dicts].
Legacy curriculum learning (superseded 12 Dec 2022 by the Data Efficiency
Library, still supported): `curriculum_type`, `schedule_type` [string];
`min_difficulty`, `max_difficulty`, `total_curriculum_step`,
`difficulty_step`, `root_degree` [int]; `difficulty`, `max_step`
[list of int].

## Monitoring and communication logging

`tensorboard`, `wandb`, `comet`, `csv_monitor` [dicts]. TensorBoard logging
goes through PyTorch and needs the `tensorboard` package; WandB needs
`wandb`; Comet needs `comet_ml`.
`comms_logger` [dict]: records `deepspeed.comm` operations; summarize with
`deepspeed.comm.log_summary()`. All logging calls are synchronized for
accurate timing and may hamper performance with heavy asynchronous
communication.

## Compression

Seven components: layer reduction (works much better with knowledge
distillation), weight quantization, activation quantization, sparse pruning,
row pruning, head pruning, channel pruning. `layer_reduction` is a dict; the other components take `shared_parameters`
+ `different_groups` [dicts]; `different_groups` holds
per-group parameter sets (number of sets is user-chosen). For `snip_momentum`
sparse pruning, shared parameters may be empty.
Row pruning targets two back-to-back linear layers (e.g. BERT
`intermediate.dense`, shrinking the follow-up column). Head pruning targets
two attention layers (e.g. BERT `attention.output.dense`, pruning Q/K/V too).
Channel pruning targets two back-to-back Conv2d layers (e.g. ResNet).

## Checkpointing

`load_universal`, `use_node_local_storage`, `pipeline_stage` [bool].

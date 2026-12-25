# FSDP API detail

Expanded API surface behind `references/other.md`. Source: PyTorch stable docs snapshot, `fully_shard` page updated 2025-06-16, FSDP1 page updated 2025-06-11. Verify signatures against the installed torch version before coding against rarely used options.

## FSDP2 `fully_shard` and `FSDPModule`

`fully_shard(module, mesh=None, reshard_after_forward=None, shard_placement_fn=None, mp_policy=..., offload_policy=..., ignored_params=None)` also accepts a list of modules to group together for one all-gather / reduce-scatter. It applies in place and returns the module. Core contract, mesh and `reshard_after_forward` semantics are in the main reference.

`FSDPModule` methods (the module type is unioned with `FSDPModule` in place, so these sit alongside the original module's methods):

- `reshard()` — free unsharded parameters, register sharded ones. Not recursive. Needed before modifying parameters between forward and backward when `reshard_after_forward` is `False` or an int.
- `unshard(async_op=False)` — allocate and all-gather parameters, following `MixedPrecisionPolicy.param_dtype`. With `async_op=True` returns an `UnshardHandle` whose `wait()` ensures the current stream can use the unsharded parameters; if not waited on, pre-forward waits for it.
- `register_fsdp_forward_method(module, method_name)` — module-level function; patches a non-`forward` method to run pre/post-forward hooks. No-op if the module is not an `FSDPModule`.
- `set_requires_gradient_sync(requires_gradient_sync, recurse=True)` — gradient accumulation without communication; the FSDP1 `no_sync()` equivalent. For HSDP it controls reduce-scatter and all-reduce together.
- `set_requires_all_reduce(...)` — HSDP gradient accumulation with reduce-scatter but no all-reduce.
- `set_reshard_after_backward(bool, recurse=True)` — keep unsharded parameters across accumulation steps to trade memory for fewer all-gathers.
- `set_reshard_after_forward(bool, recurse=True)` — change the constructor choice at runtime, e.g. `False` for eval, back to `True` for training; also the way to force the root module to reshard.
- `set_unshard_in_backward(bool)` — expert case: parameters in this group are not needed for backward computation (e.g. an embedding).
- `set_is_last_backward()` — next backward is the last; FSDP waits on pending gradient reduction and clears backward-prefetch state. Useful for microbatching.
- `set_modules_to_forward_prefetch(modules)` / `set_modules_to_backward_prefetch(modules)` — explicit prefetch targets, overriding the default next/previous-module order. A singleton list reproduces default overlap (forward version issues earlier from CPU); two or more is more aggressive and reserves more memory.
- `set_post_optim_event(event)` — root module only: replace the default wait on the current stream after the optimizer step with a caller-recorded event, avoiding false dependencies from unrelated post-step compute. The event is discarded after use; pass a fresh one each iteration.
- `set_gradient_divide_factor(factor)` — custom gradient-reduction divide factor; may use NCCL `PreMulSum`. Replaces the deprecated divide-factor setter.
- `set_all_reduce_hook(hook, stream=None)` — `hook(reduce_output)` runs on the reduce-scatter output (FSDP) or all-reduce output (native HSDP). Only set `stream` when not using native HSDP.
- `set_custom_all_gather(comm)` / `set_custom_reduce_scatter(comm)` — override collective behaviour for control over communication and memory.
- `set_use_process_group_allocator(enable)` — allocate collective staging buffers with the ProcessGroup's optimized allocator if any; with NCCL this enables zero-copy over SHARP (NVLink/InfiniBand). Cannot combine with custom all-gather/reduce-scatter.
- `set_force_sum_reduction_for_comms(enable)` — force sum-type reductions (with extra pre/post scaling if needed), required for NCCL zero-copy; implicitly on for MTIA. If an all-reduce hook is set, the caller must honour the same strategy in it.

`MixedPrecisionPolicy(param_dtype=None, reduce_dtype=None, output_dtype=None, cast_forward_inputs=False)` and `CPUOffloadPolicy(pin_memory=True)` semantics are in the main reference. `OffloadPolicy` itself is the no-offloading default.

## FSDP1 `FullyShardedDataParallel` constructor

Legacy API; prefer FSDP2 for new work. Defaults and traps:

- `process_group=None` — default group; a tuple `(shard_group, replicate_group)` for hybrid strategies; if `None` with a hybrid strategy, FSDP constructs intra-node shard / inter-node replicate groups itself.
- `sharding_strategy=FULL_SHARD`, `cpu_offload=None`, `mixed_precision=None` — see main reference.
- `auto_wrap_policy=None` — `None` wraps only the given module; wrap submodules manually bottom-up. Accepts `ModuleWrapPolicy` (module classes, e.g. transformer block) or a callable `(module, recurse, nonwrapped_numel) -> bool`: with `recurse=True` it decides whether to descend, with `recurse=False` whether to wrap. `size_based_auto_wrap_policy` wraps above 100M numel by default. Print the wrapped model and adjust.
- `backward_prefetch=BACKWARD_PRE` — `BACKWARD_POST` for less memory, `None` for no overlap (not recommended).
- `ignored_modules=None` / `ignored_states=None` — parameters/modules not sharded and gradients not reduced; specify at most one of the two. Directly listed modules must not be FSDP instances; nested FSDP children under an ignored module are still managed.
- `param_init_fn=None` — materialize meta-device or deferred-init (`torchdistX`) modules; must initialize only the module's own parameters/buffers, not submodules', and runs before flattening/sharding. Without it, meta modules get `reset_parameters()`. Case on module type inside the function.
- `device_id=None` — CUDA device for initialization and sharding; specify it to speed initialization when the module starts on CPU.
- `sync_module_states=False` — broadcast parameters/buffers from rank 0 in the constructor (extra communication); helps memory-efficient `load_state_dict`. Requires GPU communication: module on GPU or `device_id` set.
- `forward_prefetch=False` — prefetch next forward all-gather early; only for CPU-bound, static-graph workloads, since it follows the first iteration's order.
- `limit_all_gathers=True` — rate limiter: CPU synchronizes so only the current and next FSDP instances' unsharded parameters occupy GPU memory. Set `False` only for CPU-bound workloads with low memory pressure.
- `use_orig_params=False` — `True` exposes original parameters (per-parameter optimizer hyperparameters, required for `torch.compile`); sharded form is 1D views into the flat parameter and a rank may hold all, some, or none (size-0) of a parameter — do not rely on local contents. With `SHARD_GRAD_OP`, unsharded parameters remain exposed after forward; inspect gradients via `summon_full_params(with_grads=True)`.
- `device_mesh=None` — alternative to `process_group` (mutually exclusive); 2D mesh for hybrid sharding; required for 2D FSDP + tensor parallelism.

## FSDP1 methods

- `apply(fn)` — like `nn.Module.apply` but gathers full parameters first; not callable inside `summon_full_params`.
- `clip_grad_norm_(max_norm, norm_type=2)` — use instead of `torch.nn.utils.clip_grad_norm_` whenever any instance uses a sharded strategy; callable on all ranks (collectives); returned norm dtype follows type promotion across parameters/gradients. Plain `clip_grad_norm_` is fine only if every instance is `NO_SHARD`.
- `no_sync()` — root instance only, recurses to children. Gradients accumulate unsharded (higher memory) and sync on the first forward-backward after exit. With CPU offloading, gradients offload only after that sync.
- `summon_full_params(recurse=True, writeback=True, rank0_only=False, offload_to_cpu=False, with_grads=False)` — expose full parameters outside forward/backward; cannot start forward/backward inside it. Only the local shard's portion of modifications persists unless `writeback=False` discards all. `rank0_only=True` with `writeback=True` raises. Pair `offload_to_cpu=True` with `rank0_only=True` to avoid redundant CPU copies and CPU OOM. `with_grads=True` needs `use_orig_params=True` and `offload_to_cpu=False`.
- `register_comm_hook(state, hook)` — once, before the first forward. One-argument `hook(tensor) -> None` for `NO_SHARD`; two-argument `hook(full_grad, sharded_chunk) -> None` for sharded strategies.
- `fsdp_modules(module, root_only=False)`, `state_dict_type(...)` / `set_state_dict_type(...)` context and setter (call on the root; returns previous settings), `get_state_dict_type`.
- Optimizer state dicts: `optim_state_dict(model, optim, ...)` transforms to full/sharded/local per current `state_dict_type`; `full_optim_state_dict(..., rank0_only=True)` consolidates on rank 0 with FQN keys (tensors not cloned — save immediately); `sharded_optim_state_dict` holds `ShardedTensor`s and is not directly loadable by `optim.load_state_dict`; `flatten_sharded_optim_state_dict`; `shard_full_optim_state_dict` (every rank holds the full dict on CPU, no communication) vs `scatter_full_optim_state_dict` (only rank 0 holds it, shards communicated via GPU) — CPU-memory vs communication tradeoff; `optim_state_dict_to_load(..., load_directly=False)`; `rekey_optim_state_dict` to convert between parameter-ID and FQN keys for wrapped/unwrapped compatibility. `optim_input` arguments are deprecated; pass `optim`.
- State-dict configs: `FullStateDictConfig(offload_to_cpu=False, rank0_only=False)` — enable both when saving full state dicts. `ShardedStateDictConfig` and `ShardedOptimStateDictConfig` carry a private `_use_dtensor` flag (DTensor vs ShardedTensor values) that users must not set. `FullOptimStateDictConfig(offload_to_cpu=True, rank0_only=False)`.

## FSDP1 mixed precision and offload detail

`MixedPrecision(param_dtype, reduce_dtype, buffer_dtype, keep_low_precision_grads=False, cast_forward_inputs=False, cast_root_forward_inputs=True)`: sharded parameters stay full precision outside forward/backward and in checkpoints; buffers are not sharded, are cast to `buffer_dtype` on first forward and saved full precision except `LOCAL_STATE_DICT`; `keep_low_precision_grads=True` skips the upcast before the optimizer step for low-precision-capable custom optimizers. Only floating-point tensors are cast. In `summon_full_params`, parameters are forced full precision, buffers are not. `_module_classes_to_ignore` defaults to `(_BatchNorm,)` (experimental): with an auto-wrap policy those modules get FSDP with mixed precision disabled. Layer/batch norm accumulate in FP32 regardless; disabling mixed precision for them only keeps affine parameters FP32 and adds separate collectives, so prefer mixed precision on if the workload allows. With nested instances of differing policies, run non-FSDP submodules before FSDP submodules in forward so activation dtype is not changed under them.

# torch.distributed API detail

Expanded catalogue behind `references/other.md`. Source: PyTorch stable docs snapshot (`torch.distributed` page updated 2025-09-04; join and DDP comm hooks 2025-06-06; experimental `_dist2` 2025-07-30). Verify against the installed torch version.

## Process groups, backends, stores

Availability and identity: `is_available()`, `is_initialized()`, `is_mpi_available()`, `is_nccl_available()`, `is_gloo_available()`, `is_xccl_available()`, `is_torchelastic_launched()` (proxied by `TORCHELASTIC_RUN_ID`), `get_default_backend_for_device(device)`, `get_backend(group=None)`, `get_rank(group=None)` and `get_world_size(group=None)` (both `-1` if the process is not in the group). `Backend` is an enum-like class of lowercase strings (`Backend.NCCL == "nccl"`, `Backend("GLOO")` parses); `Backend.UNDEFINED` is internal. `Backend.register_backend(name, func, extended_api=False, device=None)` registers a third-party ProcessGroup extension (experimental); `func` takes store, rank, world_size, timeout.

Group rank translation: `get_group_rank(group, global_rank)`, `get_global_rank(group, group_rank)` (raise if the rank is not in the group; identity on the default group), `get_process_group_ranks(group=None)`.

`DeviceMesh` can also be built from existing process groups (`from_process_group`): one group gives a 1D mesh, a list gives an ND mesh whose dimension order follows the list; with more than one group, `mesh` and `mesh_dim_names` are required and must match that order. Accessors: `get_all_groups()`, `get_group(mesh_dim=None)`, `get_local_rank(mesh_dim=None)`, `get_coordinate()`, `get_global_rank()`. A mesh is usable as a context manager for DTensor APIs.

Key-value stores (`TCPStore`, `FileStore`, `HashStore`, `PrefixStore`) share the `Store` interface: `set`, `get` (waits up to the store timeout, then throws), `multi_set`, `multi_get`, `add` (counter; error if the key was `set`), `append`, `check` (immediate, with edge-case deadlock risk after TCPStore destruction), `compare_set`, `delete_key` (TCP/Hash only; FileStore raises), `num_keys` (typically one more than user keys, for worker coordination), `queue_push`/`queue_pop`/`queue_len` (do not mix queue and set/get on one key; `wait` wakes one worker), `wait(keys, timeout=None)`, `set_timeout`/`get_timeout`, `clone` (one clone per thread), `has_extended_api`. `TCPStore(host, port, world_size=None, is_master=False, timeout=300s, wait_for_workers=True, multi_tenant=False, master_listen_fd=None, use_libuv=True)`: exactly one server store; clients wait for it. `HashStore` works only within one process. `FileStore(file_name, world_size=-1)`. `PrefixStore(prefix, store)` namespaces keys.

## Point-to-point and collectives

Point-to-point: `send`/`recv` (blocking; peer must differ from self; `tag` unsupported on NCCL), `isend`/`irecv` (return a request with `is_completed()`/`wait()`; self-send allowed; modifying the tensor before completion is undefined behaviour). Object variants `send_object_list`/`recv_object_list` require picklable objects and equal list sizes, and use pickle — trusted data only. `batch_isend_irecv(p2p_op_list)` with `P2POp(op, tensor, peer, group, tag)` (NCCL/Gloo/UCC): operation order must match the peer's; set the CUDA device first on NCCL; if it is the group's first collective, all ranks must call it.

Collectives (all take `group=None`, `async_op=False` unless noted; global-rank and group-rank arguments such as `src`/`group_src` are mutually exclusive):

- `broadcast(tensor, src)` — same element count on all ranks. `broadcast_object_list` is blocking with no async handle.
- `all_reduce(tensor, op=SUM)` — in place, bitwise identical result everywhere; complex tensors supported.
- `reduce(tensor, dst, op=SUM)` — only `dst` receives the result.
- `all_gather(tensor_list, tensor)` — uneven and complex tensors supported; `all_gather_into_tensor(output, input)` requires equal sizes, output as concatenation or stack along dim 0; `all_gather_object` blocking.
- `gather(tensor, gather_list=None, dst=0)` — equal sizes; `gather_object` blocking, list only on dst.
- `scatter(tensor, scatter_list=None, src=0)` — equal sizes, complex supported; `scatter_object_list` blocking.
- `reduce_scatter(output, input_list, op=SUM)` and `reduce_scatter_tensor(output, input, op=SUM)` — input is output-size × world-size, as concatenation or stack.
- `all_to_all(output_list, input_list)` and `all_to_all_single(output, input, output_split_sizes, input_split_sizes)` — experimental; split sizes default to equal dim-0 division.
- `barrier(device_ids=None)` — NCCL implements it as a 1-element all-reduce and blocks the CPU thread; device chosen from `device_ids`, then the `init_process_group` device, then first-used device, then `global_rank % device_count`.
- `monitored_barrier(timeout=None, wait_all_ranks=False)` — Gloo only; host-side send/recv barrier for debugging desynchronization; rank 0 reports ranks that did not arrive; performance cost, debug use only.

Async semantics: with `async_op=True` the call returns a `Work` handle (`is_completed()`, `wait()`, `get_future()`, `get_future_result()`). For CUDA, completion is stream-ordered: `wait()` blocks the current stream, not the CPU (unless a timeout is set, which blocks the CPU and throws on expiry); `is_completed()`/`Future.done()` mean enqueued, not finished. `get_future` supports NCCL and most Gloo/MPI operations, not point-to-point. `TORCH_NCCL_BLOCKING_WAIT` is not honoured by CUDA futures or NCCL barrier.

Object collectives pickle to a byte tensor, run a size collective, then a data collective. Costs: asymmetric pickle/unpickle time at fan-in, CPU sync and device-to-host copies for tensors, unpickled CUDA tensors landing on their original device and activating a CUDA context. Move tensors to CPU first; prefer tensor collectives outside debugging. On NCCL groups, object-collective internals need `torch.cuda.set_device()` per rank.

## DDP communication hooks

Register once with `model.register_comm_hook(state, hook)` before the training loop / first backward. The hook receives a `GradBucket`: `buffer()` flat 1D tensor, `get_per_parameter_tensors()`, `index()` (buckets are rebuilt after iteration 1 — do not rely on indices early), `is_last()`, `set_buffer(tensor)`. It returns a `Future[Tensor]` of the same shape.

Built-ins (`torch.distributed.algorithms.ddp_comm_hooks`): `allreduce_hook` (reference implementation, no behaviour change; use as a template or for logging), `fp16_compress_hook` / `bf16_compress_hook` (cast bucket, divide by process-group size, all-reduce, cast back; the fp16 variants are experimental and need NCCL > 2.9.6), `fp16_compress_wrapper` / `bf16_compress_wrapper` to compose compression around another hook, and a no-op debug hook that skips communication entirely for headroom analysis (results are wrong; if removing all-reduce speeds training by under ~10%, communication is not the bottleneck).

PowerSGD (gradient compression, stateful): `PowerSGDState` holds hyperparameters and error-feedback state; `powerSGD_hook` compresses per-parameter tensors (vectors such as biases are all-reduced uncompressed), `batched_powerSGD_hook` compresses the flattened bucket (faster, usually much worse accuracy unless rank is 1 — try per-parameter first). Tuning: `matrix_approximation_rank` start at 1 and double (typically 1–4, up to 32 in some NLP work); `start_powerSGD_iter` at least 10% of steps and at least the warmup length, minimum 2 when error feedback or warm start is on (bucket rebuild at iteration 1); keep `use_error_feedback` and `warm_start` on; `compression_stats_logging_frequency` controls stats logging once compression starts; `min_compression_rate` gates tensors where `(rows+cols) * rank * min_compression_rate < rows*cols` fails; `orthogonalization_epsilon` 1e-8, or 0 if division by zero is otherwise impossible; `batch_tensors_with_same_shape` pairs with a larger `bucket_cap_mb` at some overlap/memory cost. Expect extra memory about the size of the gradients. Conflicts with Apex AMP — use native AMP. Stateful hooks checkpoint via `__getstate__`/`__setstate__` excluding the process group; `PowerSGDState` is the reference.

## DDP constructor arguments not in the main reference

`device_ids`: one CUDA device for single-device modules, `None` for multi-device/CPU modules (then input and module must already be on the right device). `output_device` defaults to `device_ids[0]`, `None` for multi-device/CPU. `process_group=None` uses the default group. `check_reduction` is deprecated. `delay_all_reduce_named_params` plus `param_to_hook_all_reduce` delay named parameters' all-reduce until the hooked parameter's gradient is ready; other DDP arguments do not apply to those parameters. With the Distributed RPC Framework (experimental), use `torch.distributed.autograd.backward()` and `DistributedOptimizer`.

## Join context manager (uneven inputs)

`Join(joinables, enable=True, throw_on_early_termination=False, **kwargs)` from `torch.distributed.algorithms.join`: hooks shadow the collectives of ranks still training so joined ranks do not hang, and correctness is preserved. Every `Joinable` must call `Join.notify_join_context(joinable)` before its per-iteration collectives (DDP does this in forward); only the first joinable actually communicates, returning an async handle, others return `None`. All hooks' process groups must be identical; the device comes from the first. With `throw_on_early_termination=True`, detection of uneven inputs throws instead.

To make a class joinable, subclass `Joinable` and implement `join_hook(**kwargs) -> JoinHook`, `join_device`, and `join_process_group`. Subclass `JoinHook` with `main_hook()` (called repeatedly while any rank is unjoined; shadow one training iteration's collectives) and `post_hook(is_last_joiner)` (called once all ranks joined). DDP's own `model.join(...)` and `ZeroRedundancyOptimizer`'s join hook are the built-in examples; DDP join semantics (gradient division, extra collectives) are in the main reference.

## Distributed optimizers

`DistributedOptimizer(optimizer_class, params_rref, *args, **kwargs)` (RPC-based): runs the local optimizer on the workers owning the parameters, TorchScript-enabled by default to avoid GIL blocking. Not supported with CUDA tensors. `step(context_id)` blocks until all workers return; concurrent steps serialize per worker but there is no cross-worker ordering or guarantee that gradients match the latest forward.

Post-local-SGD wrapper: wraps a local optimizer with a `ModelAverager`, averaging parameters periodically after warmup; its `state_dict` adds the averager `step`, and `load_state_dict` warns and resets step to 0 if absent.

`ZeroRedundancyOptimizer(params, optimizer_class, process_group=None, parameters_as_bucket_view=False, overlap_with_ddp=False, **defaults)` (experimental): ZeRO-style sharding of optimizer state, about `1/world_size` per rank; whole parameters are assigned to single ranks by a sorted-greedy packing (arbitrary partition, may not match registration order), updated locally, then broadcast. Pairs with DDP. All parameters must be the same dense type. `overlap_with_ddp=True` needs a functional optimizer (or functional equivalent) plus a `ddp_zero_hook` communication hook, ignores `parameters_as_bucket_view`, and performs no parameter updates for the first two iterations (three with `static_graph=True`) while bucketing finalizes — prepend dummy inputs if that matters. `add_param_group`, `state_dict`, `consolidate_state_dict(to=0)`, and `load_state_dict` involve communication and must be called on all ranks; several raise if called before bucket-rebuild initialization completes under `overlap_with_ddp`. It is a `Joinable` for uneven inputs.

## Experimental object-oriented API (`torch.distributed._dist2`)

Actively developed; may change or be deleted. Do not build on it without checking current upstream docs. It exposes a `ProcessGroup` base class (subclass, do not instantiate directly) with methods mirroring `torch.distributed.*`: `allgather`, `allreduce`, `alltoall`/`alltoall_base`, `barrier`, `broadcast`, `gather`, `reduce`, `reduce_scatter`, `scatter`, `send`, `recv`, plus `abort`, `shutdown`, `set_timeout`, `get_store`, `name`, `description`, `rank`, `size`, `backend`, and monitored barrier. Groups can be created independently of the global registry (then unusable via `torch.distributed.*`), made current thread-locally or via a context manager, and new backends registered through a factory protocol (`register_backend(name, func)`).

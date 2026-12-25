# PyTorch FSDP and distributed training — reference

Curated from 15 PyTorch stable-docs pages (snapshot; latest updates Sep 2025). Not live documentation: verify signatures/defaults against the installed torch version, especially alpha, experimental, or deprecated APIs.

Default for new sharded training: FSDP2 (`fully_shard`). FSDP1 (`FullyShardedDataParallel`) is legacy; upstream points its users to the FSDP2 migration guide. DDP replicates the model and shards nothing; use it when model and optimizer fit per device.

## FSDP2: `fully_shard`

Source: https://pytorch.org/docs/stable/distributed.fsdp.fully_shard.html (updated 2025-06-16).

FSDP2 shards parameters, gradients, and optimizer states across data-parallel workers, trading communication for memory. Per-parameter DTensor dim-0 sharding (`torch.chunk(dim=0)`) replaces FSDP1's flattened-parameter sharding: resharding and communication-free sharded state dicts are straightforward, frozen-parameter constraints are relaxed, and there is no `record_stream` memory management or CPU-blocking `limit_all_gathers`. No direct full-state-dict API: use `DTensor.full_tensor()` or Distributed Checkpoint.

Contract:

- `fully_shard` converts `model.parameters()` from plain tensors to DTensors in place and moves them per the device mesh. Pre-forward/backward hooks all-gather parameters back to plain tensors; post hooks free the unsharded copies and restore DTensors.
- Build the optimizer after sharding, on the DTensor parameters, and step on DTensors.
- Call `model(x)`, not `model.forward(x)`, so hooks fire. For a direct method call, use `model.unshard()` first or `register_fsdp_forward_method(model, "forward")`.
- Apply bottom-up: each layer/block first, then the root. Each call forms one communication group (one all-gather, one reduce-scatter) from ungrouped parameters; the root groups leftovers (embeddings, head). Layer-wise grouping enables peak-memory savings and overlap. Do not shard only the root.
- The module is not wrapped: `type(model)` is unioned with `FSDPModule` in place (`nn.Linear` becomes `FSDPLinear`), parameter FQNs and `state_dict()` keys are unchanged.

Key arguments:

- `mesh`: 1D mesh is plain FSDP with `Shard(0)` placement; 2D mesh is HSDP — replicate across mesh dim 0, shard across dim 1. The mesh device type sets the communication device; CUDA-like types use the current device.
- `reshard_after_forward`: `True` frees unsharded parameters after forward, re-all-gathers in backward (least memory); `False` keeps them (least communication, usually right for the root); `None` = `True` non-root, `False` root. An int reshards to that world size (a nontrivial divisor of the shard dimension, e.g. intra-node GPU count) so the backward all-gather is smaller, at memory cost. Call `reshard()` before modifying parameters between forward and backward when unsharded.
- `shard_placement_fn`: override placement per parameter, e.g. `Shard(1)`. Sharding a nonzero dimension requires that dimension to divide evenly by the shard mesh size.
- `ignored_params`: not sharded, not moved to device, gradients not reduced.
- `mp_policy=MixedPrecisionPolicy(param_dtype, reduce_dtype, output_dtype, cast_forward_inputs)`: module-level mixed precision, unlike op-level autocast — low-precision activations are saved for backward, casts happen at module boundaries, and no extra high-precision copy is needed (the sharded parameter stays in the original dtype for the optimizer). `param_dtype` is the unsharded/compute/all-gather dtype; `reduce_dtype` defaults to compute dtype, can be forced to FP32, and sets accumulation dtype when gradient sync is off; `output_dtype` casts floating-point outputs.
- `offload_policy`: default is no offloading. `CPUOffloadPolicy(pin_memory=True)` keeps sharded parameters, gradients, and optimizer states on CPU: parameters copy host-to-device before all-gather, gradients copy back in backward, the optimizer steps on CPU. Pinning speeds and overlaps copies but consumes pinned RAM; set `pin_memory=False` when CPU memory is short.

Gradient accumulation: `set_requires_gradient_sync(False)` (the `no_sync` equivalent), optionally `set_reshard_after_backward(False)`. Prefetch, custom collectives, and the rest of `FSDPModule` are in the FSDP detail file.

## FSDP1: `FullyShardedDataParallel` (legacy)

Source: https://pytorch.org/docs/stable/fsdp.html (updated 2025-06-11). ZeRO Stage 3 inspired. Wrap first, then build the optimizer (FSDP replaces parameter variables). Set the compute device via module placement, `torch.cuda.set_device(dev_id)`, or `device_id`; `sync_module_states=True` needs GPU communication (module on GPU or `device_id`). Forward inputs move to the compute GPU automatically. Reacquire parameter references every iteration — FSDP swaps in tensor views, saved references break autograd.

Sharding strategies: `FULL_SHARD` (parameters, gradients, optimizer states sharded; reshard after forward), `SHARD_GRAD_OP` (gradients/optimizer sharded, parameters stay unsharded from forward through backward), `NO_SHARD` (DDP-like replication with all-reduce), `HYBRID_SHARD` (full shard within a node, replicate across nodes — cheaper when inter-node bandwidth is the limit; `NCCL_CROSS_NIC=1` can help replication all-reduce on some clusters), `_HYBRID_SHARD_ZERO2` (hybrid with `SHARD_GRAD_OP` inside the node).

Limitations: no gradient accumulation outside `no_sync()` with CPU offloading (silently wrong results); cannot run forward on a submodule inside an FSDP instance; no double backward; with `use_orig_params=False` each instance's parameters must be all frozen or all trainable (mixing is allowed with `True` but costs gradient memory); shared-parameter support is limited; do not modify parameters between forward and backward outside `summon_full_params`.

Constructor/method detail is in the FSDP detail file. Know cold: `backward_prefetch=BACKWARD_PRE` most overlap and memory, `BACKWARD_POST` less of both, `None` no overlap (not recommended); `limit_all_gathers=True` intentionally stalls the CPU in pre-forward to bound GPU memory without delaying GPU work. FSDP1 `MixedPrecision` mirrors the FSDP2 policy plus `buffer_dtype`/`keep_low_precision_grads`; `CPUOffload(offload_params=True)` offloads parameters and gradients and steps the optimizer on CPU.

## DDP: `DistributedDataParallel`

Sources: https://pytorch.org/docs/stable/notes/ddp.html (updated 2024-01-25, based on v1.4) and the `DistributedDataParallel` class page.

DDP replicates the model, averages gradients, shards nothing. The constructor broadcasts `state_dict()` from rank 0 so replicas start identical (`init_sync=False` only if you guarantee identical weights). A Reducer buckets gradients (`bucket_cap_mb`, default 25 MiB) in roughly reverse parameter order; autograd hooks launch an async all-reduce per bucket as its gradients become ready, overlapping backward. All-reduces run in bucket-index order on every rank; mismatched order gives wrong results or hangs. Parameters are never broadcast after construction; buffers (e.g. BatchNorm stats) broadcast from rank 0 each forward unless `broadcast_buffers=False`. Each rank steps its own optimizer on identical averaged gradients. DDP does not shard input data — use `DistributedSampler`.

Rules that bite:

- Initialize `torch.distributed` first; spawn one process per GPU, each exclusively on its GPU. NCCL is the recommended backend.
- Register all parameters and buffers before wrapping, in the same order and with the same strides on every rank; do not add, remove, or replace parameters after wrapping.
- Constructor, forward, and backward are synchronization points — ranks must not diverge in control flow.
- DDP needs gradients in `.grad`; it does not work with `torch.autograd.grad()`.
- `find_unused_parameters=True` traverses the autograd graph each forward to mark unused parameters ready (all buckets still reduce); enable only when some parameters genuinely get no gradient. Gradient checkpointing: prefer `use_reentrant=False`; reentrant works only with no unused parameters, each layer checkpointed once, `find_unused_parameters=False`.
- `static_graph=True` (fixed used/unused parameter set and control flow) enables reentrant backward, repeated checkpointing, checkpointing with unused parameters, and parameters outside forward; check `_get_ddp_logging_data()["can_set_static_graph"]` from a prior run. `skip_all_reduce_unused_params=True` hangs if the unused set ever differs across ranks. `gradient_as_bucket_view=True` saves roughly the gradient size in memory; gradients become bucket views after iteration 1 and cannot be `detach_()`ed.
- Summed (not averaged) loss makes gradients `1/world_size` of the single-node equivalent; averaged loss with equal per-rank batch behaves like single-node training at the global batch size.
- With NCCL or InfiniBand Gloo plus multi-worker DataLoader, use `forkserver` or `spawn`; neither backend is fork-safe.
- Loading a DDP checkpoint into a plain model: strip the `module.` prefix with `consume_prefix_in_state_dict_if_present`. Set `map_location` deliberately when loading across devices.
- `no_sync()` accumulates gradients without communication; the forward pass must be inside the context, and synchronization happens on the first forward-backward after exit.
- Communication hooks (`register_comm_hook`, once, before backward) replace bucket all-reduce; hook gradients are not pre-divided by world size. Built-in compression hooks and PowerSGD are in the torch.distributed detail file.
- With TorchDynamo, wrap with DDP before compiling so `DDPOptimizer` can break the graph at bucket boundaries and preserve communication/compute overlap. Debug with `TORCH_LOGS='ddp_graphs'`; disable via `torch._dynamo.config.optimize_ddp=False` (correct but slower).

Uneven inputs: `model.join()` shadows collectives on ranks that run out of data and broadcasts the last joiner's model at the end. `divide_by_initial_world_size=True` (default) weights every sample equally; `False` divides by the remaining ranks. If the model or loop has other collectives (e.g. SyncBatchNorm), set `throw_on_early_termination=True` and handle the error. The generic `Join` context manager generalizes this to any `Joinable` (DDP, `ZeroRedundancyOptimizer`, custom classes).

## `torch.distributed` core

Source: https://pytorch.org/docs/stable/distributed.html (updated 2025-09-04).

Backends: NCCL for CUDA GPUs (only backend with InfiniBand/GPUDirect support, best GPU performance on Ethernet too; Gloo is a slower fallback), XCCL for XPU, Gloo for CPU (IP-over-InfiniBand acceptable, otherwise MPI), MPI only from a source build. Linux and macOS are stable, Windows prototype (no NCCL). One process per device, launched explicitly per rank; independent interpreters avoid GIL thrashing. Multi-GPU-per-thread APIs are deprecated.

Initialization: `init_process_group()` or `init_device_mesh()` before any other distributed call; both block until all processes join and are not thread-safe — call from one thread. Since PyTorch 2.6 the backend defaults from `device_id` (cuda→nccl, cpu→gloo, xpu→xccl) or detected accelerator; `ucc` and multi-backend strings (`"cpu:gloo,cuda:nccl"`) are experimental, and omitting the backend creates both Gloo (CPU tensors) and NCCL (CUDA tensors). With NCCL, each process must exclusively own its GPU. Timeout defaults to 10 minutes (NCCL) or 30 minutes (others), then collectives abort and the process crashes. `device_id` forces immediate NCCL communicator creation (early errors, `ncclCommSplit` subgroups). `init_method` and `store` are mutually exclusive. Rendezvous: `env://` (`MASTER_ADDR`, `MASTER_PORT`, `WORLD_SIZE`, `RANK`; default), `tcp://` rank-0 address with manual ranks, `file://` shared filesystem — file must be non-existent or empty before every init, cleanup is the caller's job, stale reuse deadlocks. No multicast or automatic rank assignment.

`init_device_mesh(device_type, mesh_shape, mesh_dim_names, backend_override)` builds a `DeviceMesh`: an ND array of global ranks managing one process group per dimension, the substrate for FSDP2, DTensor, and ND parallelism. SPMD — identical mesh on every rank or silent hang. Set the CUDA device before creating the mesh or it selects one. `device_type` takes no index (`"cuda"`, not `"cuda:0"`).

Groups and teardown: `new_group(ranks, ...)` must be entered by all ranks in the same order everywhere, even non-members. Keep collective order globally consistent across ranks, groups, and threads; `wait()` async work on one group before using another. `destroy_process_group()` once per trainer process near the end of `main`, on all ranks, so NCCL communicators abort in a consistent order; destroy-and-reinitialize for fault tolerance is unsupported.

Environment: `NCCL_SOCKET_IFNAME` / `GLOO_SOCKET_IFNAME` pin interfaces (Gloo: comma list, same count all ranks); `NCCL_DEBUG=INFO`, `NCCL_DEBUG_SUBSYS=COLL|GRAPH` for hangs/topology; `TORCH_GLOO_LAZY_INIT` for on-demand Gloo connections.

Collectives are stream-ordered on CUDA: synchronous calls guarantee enqueue order, not CPU-visible completion; `async_op=True` returns a `Work` handle (`wait()` blocks the current stream). `ReduceOp`: `SUM`, `PRODUCT`, `MIN`, `MAX`, `BAND`, `BOR`, `BXOR`, `AVG` (NCCL ≥ 2.10), `PREMUL_SUM` (NCCL ≥ 2.11); bitwise ops unavailable on NCCL, `MAX`/`MIN`/`PRODUCT` unsupported for complex tensors. Object collectives (`*_object*`) pickle through two collectives: slow, blocking, unsafe with untrusted data — small metadata/debugging only, never tensors. Full catalogue in the torch.distributed detail file.

Launching: use `torchrun`; `torch.distributed.launch` is deprecated (legacy scripts may need both `--local-rank` and `--local_rank` arguments; `LOCAL_RANK` is per-machine, never use it for global decisions). `torch.multiprocessing.spawn` is the in-process alternative.

Debugging hangs: `torch.distributed.breakpoint(rank)` debugs one rank while others wait at a barrier. `TORCH_CPP_LOG_LEVEL=INFO` with `TORCH_DISTRIBUTED_DEBUG=INFO|DETAIL` adds logging; `DETAIL` wraps process groups with per-collective consistency checks (op and shape mismatches reported instead of hanging) at real performance cost — debug only. `monitored_barrier` (Gloo only) names ranks that fail to arrive. `torch.profiler` profiles collectives and point-to-point ops. Distributed exceptions derive from `RuntimeError`: `DistError`, `DistBackendError`, `DistNetworkError`, `DistStoreError`.

## Checkpointing: Distributed Checkpoint (DCP)

Source: https://pytorch.org/docs/stable/distributed.checkpoint.html (updated 2025-09-04).

DCP saves/loads in parallel from all ranks, each handling only its local shards, with load-time resharding across cluster topologies. Multiple files (at least one per rank), in place: allocate the model first, DCP fills its storage. No backwards-compatibility guarantee across PyTorch versions. Prefer `torch.distributed.checkpoint.save` / `.load`; `save_state_dict` / `load_state_dict` are deprecated names in the snapshot.

Rules: every rank passes the same state-dict keys or loading hangs/errors; tensors must be pre-allocated on their destination device; non-tensor data loads via `torch.load` in place; call the model's `load_state_dict` on the root module so post-processing propagates. Objects implementing the `Stateful` protocol (`state_dict`/`load_state_dict`) are handled through those methods. With FSDP1 `HYBRID_SHARD`, only one shard group calls save and passes its process group. `no_dist=True` is for single-rank use; `use_collectives=False` is experimental and changes the checkpoint format. On NCCL groups, set each rank's CUDA device before save/load. `async_save` stages to CPU and writes in a thread/process (experimental); close the checkpointer after the last checkpoint.

The experimental state-dict APIs — `get_state_dict`, `get_model_state_dict`, `get_optimizer_state_dict`, `set_state_dict` and friends — return canonical FQNs (as in the unparallelized model) across FSDP, DDP, and tensor parallelism, convert optimizer parameter IDs to FQNs, and feed directly into DCP save/load. `StateDictOptions(full_state_dict, cpu_offload, ignore_frozen_params, strict)`: full plus CPU offload leaves the dict only on rank 0. Call `set_optimizer_state_dict` only before `backward()` or after `step()`. Storage/planner extension points, staging, and torch.save conversion utilities are in the checkpoint detail file.

## DTensor, pipeline/tensor parallelism, optimizers

DTensor (`torch.distributed.tensor`, alpha; updated 2025-08-23) underlies FSDP2 and tensor parallelism: SPMD single-device semantics, layout = `DeviceMesh` + placements (`Shard(dim)`, `Replicate()`, `Partial(reduce_op)`), operators propagate placements and issue collectives. Create via `distribute_tensor` (leaf/global), `DTensor.from_local` (local/intermediate), or factory functions — not the raw constructor. `redistribute` converts placements (Shard→Replicate all-gather, Shard→Shard all-to-all, Replicate→Shard local chunk, Partial→Replicate all-reduce, Partial→Shard reduce-scatter), same mesh only. Uneven sharding follows `torch.chunk`, experimental. RNG: unique on shards, identical on replicas, no communication, Philox only, not CPU. Debug via `TORCH_LOGS` `dtensor` and `CommDebugMode`.

Pipeline parallelism (`torch.distributed.pipelining`, alpha, ex-PiPPy) partitions execution across stages for bandwidth-limited clusters and large-model inference where FSDP all-gathers cannot hide. Split manually into stage modules or automatically via `torch.export` tracing with split points (FQNs preserved); shapes must be static. Schedules: GPipe, 1F1B, Interleaved 1F1B, Looped BFS, Zero Bubble variants, DualPipeV. Composes with DDP/FSDP/TP.

Tensor parallelism (`torch.distributed.tensor.parallel`, experimental) via `parallelize_module` on a 1D mesh (slice ND meshes first): `ColwiseParallel` and `RowwiseParallel` for `nn.Linear`/`nn.Embedding`, composed for MLP/attention; `SequenceParallel` for norm/dropout; layout-preparation styles; `loss_parallel()` for cross-entropy with class-sharded logits.

Optimizers: `ZeroRedundancyOptimizer` (experimental) shards optimizer state across ranks ZeRO-style and pairs with DDP; whole parameters are assigned per rank, all parameters must share one dense type, and its state-dict methods must be called on all ranks. `DistributedOptimizer` is RPC-based, does not support CUDA tensors, and gives no cross-worker ordering guarantees. Torch Distributed Elastic (`torchelastic`) provides fault-tolerant, elastic launching; the snapshot holds only that summary, so consult upstream docs before use. The experimental object-oriented API in `torch.distributed._dist2` may change or be deleted — do not build on it.

## Detail Files

- `~/workspace/custom-skills/distributed-training-pytorch-fsdp/detail-fsdp2-and-fsdp1-api.md` — full `FSDPModule` method list, FSDP1 constructor arguments and defaults, FSDP1 methods, state-dict configs, mixed-precision and offload detail. Open when configuring FSDP beyond the basics above, tuning prefetch/offload, or working with FSDP1 checkpoints and optimizer state dicts.
- `~/workspace/custom-skills/distributed-training-pytorch-fsdp/detail-torch-distributed-api.md` — process-group/store catalogue, point-to-point and collective semantics, DDP communication hooks and PowerSGD tuning, the generic Join manager, distributed optimizers, and the experimental `_dist2` API. Open when writing custom collectives or hooks, handling uneven inputs, or debugging communication.
- `~/workspace/custom-skills/distributed-training-pytorch-fsdp/detail-checkpoint-dtensor-parallelism.md` — DCP storage/planner/staging extension points and format conversion, DTensor creation/RNG/debugging/experimental APIs, pipeline splitting and schedules, tensor-parallel styles. Open when extending checkpointing, sharding tensors directly, or composing pipeline/tensor parallelism with FSDP.


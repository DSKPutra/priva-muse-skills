# Axolotl API detail — CLI, training entry points, evaluation, conversion, logging

27 modules from the scraped Axolotl API snapshot. No version or scrape date was recorded in the source; check https://docs.axolotl.ai/docs/api/ against the installed Axolotl version before relying on internal signatures. Code signatures omit the `axolotl.` package prefix, as in the source.

---

## API Reference

**URL:** https://docs.axolotl.ai/docs/api/

- Core
- CLI
- Trainers
- Model Loading
- Mixins
- Context Managers
- Prompt Strategies
- Kernels
- Monkey Patches
- Pydantic data models
- Third-party integrations and extensions
- Common utilities
- Custom model implementations
- Data processing utilities

Core functionality for training

Command-line interface

Training implementations

Functionality for loading and patching models, tokenizers, etc.

Mixin classes for augmenting trainers

Context managers for altering trainer behaviors

Prompt formatting strategies

Low-level performance optimizations

Runtime patches for model optimizations

Pydantic data models for Axolotl config

Third-party integrations and extensions

Common utilities and shared functionality

Custom model implementations

Data processing utilities

---

## cli.args

**URL:** https://docs.axolotl.ai/docs/api/cli.args.html

- Classes
  - EvaluateCliArgs
  - InferenceCliArgs
  - PreprocessCliArgs
  - QuantizeCliArgs
  - TrainerCliArgs
  - VllmServeCliArgs

Module for axolotl CLI command arguments.

Dataclass with CLI arguments for axolotl evaluate command.

Dataclass with CLI arguments for axolotl inference command.

Dataclass with CLI arguments for axolotl preprocess command.

Dataclass with CLI arguments for axolotl quantize command.

Dataclass with CLI arguments for axolotl train command.

Dataclass with CLI arguments for axolotl vllm-serve command.

```python
cli.args.EvaluateCliArgs(
    debug=False,
    debug_text_only=False,
    debug_num_examples=0,
)
```

```python
cli.args.InferenceCliArgs(prompter=None)
```

```python
cli.args.PreprocessCliArgs(
    debug=False,
    debug_text_only=False,
    debug_num_examples=1,
    prompter=None,
    download=True,
    iterable=False,
)
```

```python
cli.args.QuantizeCliArgs(
    base_model=None,
    weight_dtype=None,
    activation_dtype=None,
    quantize_embedding=None,
    group_size=None,
    output_dir=None,
    hub_model_id=None,
)
```

---

## cli.art

**URL:** https://docs.axolotl.ai/docs/api/cli.art.html

- Functions
  - print_axolotl_text_art

Axolotl ASCII logo utils.

Prints axolotl ASCII art.

```python
cli.art.print_axolotl_text_art()
```

---

## cli.checks

**URL:** https://docs.axolotl.ai/docs/api/cli.checks.html

- Functions
  - check_accelerate_default_config
  - check_user_token

Various checks for Axolotl CLI.

Logs at warning level if no accelerate config file is found.

Checks for HF user info. Check is skipped if HF_HUB_OFFLINE=1.

```python
cli.checks.check_accelerate_default_config()
```

```python
cli.checks.check_user_token()
```

---

## cli.cloud.base

**URL:** https://docs.axolotl.ai/docs/api/cli.cloud.base.html

- Classes
  - Cloud

base class for cloud platforms from cli

Abstract base class for cloud platforms.

```python
cli.cloud.base.Cloud()
```

---

## cli.cloud.modal_

**URL:** https://docs.axolotl.ai/docs/api/cli.cloud.modal_.html

- Classes
  - ModalCloud
- Functions
  - run_cmd

Modal Cloud support from CLI

Modal Cloud implementation.

Run a command inside a folder, with Modal Volume reloading before and commit on success.

```python
cli.cloud.modal_.ModalCloud(config, app=None)
```

```python
cli.cloud.modal_.run_cmd(cmd, run_folder, volumes=None)
```

---

## cli.config

**URL:** https://docs.axolotl.ai/docs/api/cli.config.html

- Functions
  - check_remote_config
  - choose_config

Configuration loading and processing.

First, determines if the passed config is a valid HTTPS URL. Then, attempts to query for it and parse its content, first as JSON, then as YAML (YAML is preferred). Finally, the parsed content is written to a local file and its path is returned.

Helper method for choosing a axolotl config YAML file (considering only files ending with .yml or .yaml). If more than one config file exists in the passed path, the user is prompted to choose one.

Loads the axolotl configuration stored at config, validates it, and performs various setup.

Registers the plugins for the given configuration.

```python
cli.config.check_remote_config(config)
```

```python
cli.config.choose_config(path)
```

```python
cli.config.load_cfg(config=Path('examples/'), **kwargs)
```

```python
cli.config.prepare_plugins(cfg)
```

---

## cli.delinearize_llama4

**URL:** https://docs.axolotl.ai/docs/api/cli.delinearize_llama4.html

- Functions
  - do_cli

CLI tool to delinearize quantized/Linearized Llama-4 models.

Convert a patched HF format Llama4 model (with separated projections) back to the original HF format (with fused projections).

```python
cli.delinearize_llama4.do_cli(model, output)
```

---

## cli.evaluate

**URL:** https://docs.axolotl.ai/docs/api/cli.evaluate.html

- Functions
  - do_cli
  - do_evaluate

CLI to run evaluation on a model.

Parses axolotl config, CLI args, and calls do_evaluate.

Evaluates a transformers model by first loading the dataset(s) specified in the axolotl config, and then calling axolotl.evaluate.evaluate, which computes evaluation metrics on the given dataset(s) and writes them to disk.

```python
cli.evaluate.do_cli(config=Path('examples/'), **kwargs)
```

```python
cli.evaluate.do_evaluate(cfg, cli_args)
```

---

## cli.inference

**URL:** https://docs.axolotl.ai/docs/api/cli.inference.html

- Functions
  - do_cli
  - do_inference
  - do_inference_gradio
  - get_multi_line_input

CLI to run inference on a trained model.

Parses axolotl config, CLI args, and calls do_inference or do_inference_gradio.

Runs inference on the command line in a loop. User input is accepted, a chat template is (optionally) applied, and the model specified in the axolotl config is used to generate completions according to a default generation config.

Runs inference in a Gradio interface. User input is accepted, a chat template is (optionally) applied, and the model specified in the axolotl config is used to generate completions according to a default generation config.

Gets multi-line input from terminal.

```python
cli.inference.do_cli(config=Path('examples/'), gradio=False, **kwargs)
```

```python
cli.inference.do_inference(cfg, cli_args)
```

```python
cli.inference.do_inference_gradio(cfg, cli_args)
```

```python
cli.inference.get_multi_line_input()
```

---

## cli.main

**URL:** https://docs.axolotl.ai/docs/api/cli.main.html

- Functions
  - cli
  - evaluate
  - fetch
  - inference
  - merge_lora

Click CLI definitions for various axolotl commands.

Axolotl CLI - Train and fine-tune large language models

Fetch example configs or other resources.

Available directories: - examples: Example configuration files - deepspeed_configs: DeepSpeed configuration files

Run inference with a trained model.

Merge trained LoRA adapters into a base model.

Merge sharded FSDP model weights.

Preprocess datasets before training.

Train or fine-tune a model.

```python
cli.main.cli()
```

```python
cli.main.evaluate(ctx, config, launcher, **kwargs)
```

```python
cli.main.fetch(directory, dest)
```

```python
cli.main.inference(ctx, config, launcher, gradio, **kwargs)
```

---

## cli.merge_lora

**URL:** https://docs.axolotl.ai/docs/api/cli.merge_lora.html

- Functions
  - do_cli
  - do_merge_lora

CLI to merge a trained LoRA into a base model.

Parses axolotl config, CLI args, and calls do_merge_lora. Note that various config values will be overwritten to allow the LoRA merge logic to work as expected (load_in_8bit=False, load_in4bit=False, flash_attention=False, etc.).

Calls transformers’ merge_and_unload on the model given in the axolotl config along with the LoRA adapters to combine them into a single base model.

```python
cli.merge_lora.do_cli(config=Path('examples/'), **kwargs)
```

```python
cli.merge_lora.do_merge_lora(cfg)
```

---

## cli.merge_sharded_fsdp_weights

**URL:** https://docs.axolotl.ai/docs/api/cli.merge_sharded_fsdp_weights.html

- Classes
  - BFloat16CastPlanner
- Functions
  - do_cli
  - merge_fsdp_weights

CLI to merge sharded FSDP model checkpoints into a single combined checkpoint.

A custom planner to cast tensors to bfloat16 on the fly during loading.

Parses axolotl config, CLI args, and calls merge_fsdp_weights.

Merge the weights from sharded FSDP model checkpoints into a single combined checkpoint. Should be used if SHARDED_STATE_DICT was used for the model. Weights will be saved to {output_path}/model.safetensors if safe_serialization else pytorch_model.bin.

Note: this is a CPU-bound process.

```python
cli.merge_sharded_fsdp_weights.BFloat16CastPlanner()
```

```python
cli.merge_sharded_fsdp_weights.do_cli(config=Path('examples/'), **kwargs)
```

```python
cli.merge_sharded_fsdp_weights.merge_fsdp_weights(
    checkpoint_dir,
    output_path,
    safe_serialization=False,
    remove_checkpoint_dir=False,
)
```

---

## cli.preprocess

**URL:** https://docs.axolotl.ai/docs/api/cli.preprocess.html

- Functions
  - do_cli
  - do_preprocess

CLI to run preprocessing of a dataset.

Parses axolotl config, CLI args, and calls do_preprocess.

Preprocesses dataset specified in axolotl config.

```python
cli.preprocess.do_cli(config=Path('examples/'), **kwargs)
```

```python
cli.preprocess.do_preprocess(cfg, cli_args)
```

---

## cli.quantize

**URL:** https://docs.axolotl.ai/docs/api/cli.quantize.html

- Functions
  - do_quantize

CLI to post-training quantize a model using torchao

Quantizes a model’s model’s weights

```python
cli.quantize.do_quantize(config, cli_args)
```

---

## cli.train

**URL:** https://docs.axolotl.ai/docs/api/cli.train.html

- Functions
  - do_cli
  - do_train

CLI to run training on a model.

Parses axolotl config, CLI args, and calls do_train.

Trains a transformers model by first loading the dataset(s) specified in the axolotl config, and then calling axolotl.train.train. Also runs the plugin manager’s post_train_unload once training completes.

```python
cli.train.do_cli(config=Path('examples/'), **kwargs)
```

```python
cli.train.do_train(cfg, cli_args)
```

---

## cli.utils

**URL:** https://docs.axolotl.ai/docs/api/cli.utils.html

Init for axolotl.cli.utils module.

---

## cli.utils.args

**URL:** https://docs.axolotl.ai/docs/api/cli.utils.args.html

- Functions
  - add_options_from_config
  - add_options_from_dataclass
  - filter_none_kwargs

Utilities for axolotl CLI args.

Create Click options from the fields of a Pydantic model.

Create Click options from the fields of a dataclass.

Wraps function to remove None-valued kwargs.

```python
cli.utils.args.add_options_from_config(config_class)
```

```python
cli.utils.args.add_options_from_dataclass(config_class)
```

```python
cli.utils.args.filter_none_kwargs(func)
```

---

## cli.utils.fetch

**URL:** https://docs.axolotl.ai/docs/api/cli.utils.fetch.html

- Functions
  - fetch_from_github

Utilities for axolotl fetch CLI command.

Sync files from a specific directory in the GitHub repository. Only downloads files that don’t exist locally or have changed.

```python
cli.utils.fetch.fetch_from_github(dir_prefix, dest_dir=None, max_workers=5)
```

---

## cli.utils.load

**URL:** https://docs.axolotl.ai/docs/api/cli.utils.load.html

- Functions
  - load_model_and_tokenizer

Utilities for model, tokenizer, etc. loading.

Helper function for loading a model, tokenizer, and processor specified in the given axolotl config.

```python
cli.utils.load.load_model_and_tokenizer(cfg, inference=False)
```

---

## cli.utils.sweeps

**URL:** https://docs.axolotl.ai/docs/api/cli.utils.sweeps.html

- Functions
  - generate_sweep_configs

Utilities for handling sweeps over configs for axolotl train CLI command

Recursively generates all possible configurations by applying sweeps to the base config.

sweeps_config = { ‘learning_rate’: [0.1, 0.01], ’_’: [ {‘load_in_8bit’: True, ‘adapter’: ‘lora’}, {‘load_in_4bit’: True, ‘adapter’: ‘qlora’} ] }

```python
cli.utils.sweeps.generate_sweep_configs(base_config, sweeps_config)
```

---

## cli.utils.train

**URL:** https://docs.axolotl.ai/docs/api/cli.utils.train.html

- Functions
  - build_command
  - generate_config_files
  - launch_training

Utilities for axolotl train CLI command.

Build command list from base command and options.

Generate list of configuration files to process. Yields a tuple of the configuration file name and a boolean indicating whether this is a group of configurations (i.e., a sweep).

Execute training with the given configuration.

```python
cli.utils.train.build_command(base_cmd, options)
```

```python
cli.utils.train.generate_config_files(config, sweep)
```

```python
cli.utils.train.launch_training(
    cfg_file,
    launcher,
    cloud,
    kwargs,
    launcher_args=None,
    use_exec=False,
)
```

---

## cli.vllm_serve

**URL:** https://docs.axolotl.ai/docs/api/cli.vllm_serve.html

- Classes
  - AxolotlScriptArguments
- Functions
  - do_vllm_serve

CLI to start the vllm server for online RL

Additional arguments for the VLLM server

Starts the VLLM server for serving LLM models used for online RL

Args :param cfg: Parsed doct of the YAML config :param cli_args: dict of additional command-line arguments of type VllmServeCliArgs

```python
cli.vllm_serve.AxolotlScriptArguments(
    reasoning_parser='',
    enable_reasoning=None,
)
```

```python
cli.vllm_serve.do_vllm_serve(config, cli_args)
```

---

## convert

**URL:** https://docs.axolotl.ai/docs/api/convert.html

- Classes
  - FileReader
  - FileWriter
  - JsonParser
  - JsonToJsonlConverter
  - JsonlSerializer
  - StdoutWriter

Module containing File Reader, File Writer, Json Parser, and Jsonl Serializer classes

Reads a file and returns its contents as a string

Writes a string to a file

Parses a string as JSON and returns the result

Converts a JSON file to JSONL

Serializes a list of JSON objects into a JSONL string

Writes a string to stdout

```python
convert.FileReader()
```

```python
convert.FileWriter(file_path)
```

```python
convert.JsonParser()
```

```python
convert.JsonToJsonlConverter(
    file_reader,
    file_writer,
    json_parser,
    jsonl_serializer,
)
```

---

## evaluate

**URL:** https://docs.axolotl.ai/docs/api/evaluate.html

- Functions
  - evaluate
  - evaluate_dataset

Module for evaluating models.

Evaluate a model on training and validation datasets.

Helper function to evaluate a single dataset.

```python
evaluate.evaluate(cfg, dataset_meta)
```

```python
evaluate.evaluate_dataset(trainer, dataset, dataset_type, flash_optimum=False)
```

---

## logging_config

**URL:** https://docs.axolotl.ai/docs/api/logging_config.html

- Classes
  - AxolotlLogger
  - AxolotlOrWarnErrorFilter
  - ColorfulFormatter
- Functions
  - configure_logging

Common logging module for axolotl.

Logger that applies filtering to non-axolotl loggers.

Allows ANY WARNING or higher (unless overridden by LOG_LEVEL). Allows axolotl.* at INFO or higher (unless overridden by AXOLOTL_LOG_LEVEL). Drops all other records (i.e. non-axolotl.INFO, DEBUG, etc. by default).

Formatter to add coloring to log messages by log type

Configure with default logging

```python
logging_config.AxolotlLogger(name, level=logging.NOTSET)
```

```python
logging_config.AxolotlOrWarnErrorFilter(**kwargs)
```

```python
logging_config.ColorfulFormatter()
```

```python
logging_config.configure_logging()
```

---

## train

**URL:** https://docs.axolotl.ai/docs/api/train.html

- Functions
  - create_model_card
  - execute_training
  - handle_untrained_tokens_fix
  - save_initial_configs

Prepare and train a model on a dataset. Can also infer from a model or merge lora

Create a model card for the trained model if needed.

Execute the training process with appropriate SDP kernel configurations.

Apply fixes for untrained tokens if configured.

Save initial configurations before training.

Save the trained model according to configuration and training setup.

Load the tokenizer, processor (for multimodal models), and model based on configuration.

Load model, tokenizer, trainer, etc. Helper function to encapsulate the full trainer setup.

Set up the Axolotl badge and add the Axolotl config to the model card if available.

Set up the reference model for RL training if needed.

Set up signal handler for graceful termination.

Train a model on the given dataset.

```python
train.create_model_card(cfg, trainer)
```

```python
train.execute_training(cfg, trainer, resume_from_checkpoint)
```

```python
train.handle_untrained_tokens_fix(
    cfg,
    model,
    tokenizer,
    train_dataset,
    safe_serialization,
)
```

```python
train.save_initial_configs(cfg, tokenizer, model, peft_config, processor)
```

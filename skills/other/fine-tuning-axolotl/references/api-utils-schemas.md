# Axolotl API detail — Pydantic config schemas (utils.schemas.*)

10 modules from the scraped Axolotl API snapshot. No version or scrape date was recorded in the source; check https://docs.axolotl.ai/docs/api/ against the installed Axolotl version before relying on internal signatures. Code signatures omit the `axolotl.` package prefix, as in the source.

---

## utils.schemas.config

**URL:** https://docs.axolotl.ai/docs/api/utils.schemas.config.html

- Classes
  - AxolotlConfigWCapabilities
  - AxolotlInputConfig

Module with Pydantic models for configuration.

wrapper to valdiate GPU capabilities with the configured options

Wrapper of all config options.

```python
utils.schemas.config.AxolotlConfigWCapabilities()
```

```python
utils.schemas.config.AxolotlInputConfig()
```

---

## utils.schemas.datasets

**URL:** https://docs.axolotl.ai/docs/api/utils.schemas.datasets.html

- Classes
  - DPODataset
  - KTODataset
  - PretrainingDataset
  - SFTDataset
    - Methods
      - handle_legacy_message_fields
  - StepwiseSupervisedDataset
  - UserDefinedDPOType

Pydantic models for datasets-related configuration

DPO configuration subset

KTO configuration subset

Pretraining dataset configuration subset

SFT configuration subset

Handle backwards compatibility between legacy message field mapping and new property mapping system.

Stepwise supervised dataset configuration subset

User defined typing for DPO

User defined typing for KTO

Structure for user defined prompt types

```python
utils.schemas.datasets.DPODataset()
```

```python
utils.schemas.datasets.KTODataset()
```

```python
utils.schemas.datasets.PretrainingDataset()
```

```python
utils.schemas.datasets.SFTDataset()
```

---

## utils.schemas.enums

**URL:** https://docs.axolotl.ai/docs/api/utils.schemas.enums.html

- Classes
  - ChatTemplate
  - CustomSupportedOptimizers
  - RLType
  - RingAttnFunc

Enums for Axolotl input config

Chat templates configuration subset

Custom supported optimizers

RL trainer type configuration subset

Enum class for supported ring-flash-attn implementations

```python
utils.schemas.enums.ChatTemplate()
```

```python
utils.schemas.enums.CustomSupportedOptimizers()
```

```python
utils.schemas.enums.RLType()
```

```python
utils.schemas.enums.RingAttnFunc()
```

---

## utils.schemas.integrations

**URL:** https://docs.axolotl.ai/docs/api/utils.schemas.integrations.html

- Classes
  - CometConfig
  - GradioConfig
  - LISAConfig
  - MLFlowConfig
  - OpenTelemetryConfig
  - RayConfig
  - WandbConfig

Pydantic models for Axolotl integrations

Comet configuration subset

Gradio configuration subset

LISA configuration subset

MLFlow configuration subset

OpenTelemetry configuration subset

Ray launcher configuration subset

Wandb configuration subset

```python
utils.schemas.integrations.CometConfig()
```

```python
utils.schemas.integrations.GradioConfig()
```

```python
utils.schemas.integrations.LISAConfig()
```

```python
utils.schemas.integrations.MLFlowConfig()
```

---

## utils.schemas.model

**URL:** https://docs.axolotl.ai/docs/api/utils.schemas.model.html

- Classes
  - ModelInputConfig
  - ModelOutputConfig
  - SpecialTokensConfig

Pydantic models for model input / output, etc. configuration

Model configuration subset

model save configuration subset

Special tokens configuration subset

```python
utils.schemas.model.ModelInputConfig()
```

```python
utils.schemas.model.ModelOutputConfig()
```

```python
utils.schemas.model.SpecialTokensConfig()
```

---

## utils.schemas.multimodal

**URL:** https://docs.axolotl.ai/docs/api/utils.schemas.multimodal.html

- Classes
  - MultiModalConfig
    - Methods
      - convert_image_resize_algorithm

Pydantic models for multimodal-related configuration

Multi-modal configuration subset

Convert the image resize algorithm to a PIL.Image.Resampling enum.

```python
utils.schemas.multimodal.MultiModalConfig()
```

```python
utils.schemas.multimodal.MultiModalConfig.convert_image_resize_algorithm(
    image_resize_algorithm,
)
```

---

## utils.schemas.peft

**URL:** https://docs.axolotl.ai/docs/api/utils.schemas.peft.html

- Classes
  - LoftQConfig
  - LoraConfig
  - PeftConfig
  - ReLoRAConfig

Pydantic models for PEFT-related configuration

LoftQ configuration subset

Peft / LoRA configuration subset

peftq configuration subset

ReLoRA configuration subset

```python
utils.schemas.peft.LoftQConfig()
```

```python
utils.schemas.peft.LoraConfig()
```

```python
utils.schemas.peft.PeftConfig()
```

```python
utils.schemas.peft.ReLoRAConfig()
```

---

## utils.schemas.training

**URL:** https://docs.axolotl.ai/docs/api/utils.schemas.training.html

- Classes
  - HyperparametersConfig
  - JaggedLRConfig
  - LrGroup

Pydantic models for training hyperparameters

Training hyperparams configuration subset

JaggedLR configuration subset, can be used w/ ReLoRA training

Custom learning rate group configuration

```python
utils.schemas.training.HyperparametersConfig()
```

```python
utils.schemas.training.JaggedLRConfig()
```

```python
utils.schemas.training.LrGroup()
```

---

## utils.schemas.trl

**URL:** https://docs.axolotl.ai/docs/api/utils.schemas.trl.html

- Classes
  - TRLConfig

Pydantic models for TRL trainer configuration

```python
utils.schemas.trl.TRLConfig()
```

---

## utils.schemas.utils

**URL:** https://docs.axolotl.ai/docs/api/utils.schemas.utils.html

- Functions
  - handle_legacy_message_fields_logic

Utilities for Axolotl Pydantic models

Handle backwards compatibility between legacy message field mapping and new property mapping system.

Previously, the config only supported mapping ‘role’ and ‘content’ fields via dedicated config options: - message_field_role: Mapped to the role field - message_field_content: Mapped to the content field

The new system uses message_property_mappings to support arbitrary field mappings: message_property_mappings: role: source_role_field content: source_content_field additional_field: source_field

```python
utils.schemas.utils.handle_legacy_message_fields_logic(data)
```

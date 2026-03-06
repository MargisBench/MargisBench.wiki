**Directory:** [`ConfigurationModule/`](../tree/main/ConfigurationModule)

This directory acts as the "DNA" of the framework. It contains the active configuration for the current experiment, the history of past runs, and the static libraries that define supported models and hardware.

The [[Configuration Manager]] reads these files to validate and execute experiments.

### Directory Structure
```text
ConfigurationModule/
└── ConfigFiles/
    ├── config.json                     # The active configuration
    ├── configHistory.json              # Database of past experiments (hashed)
    ├── models_library.json             # Registry of "Native" supported models
    ├── optimizations_library.json      # Valid values for optimization methods
    ├── supported_devices_library.json  # List of valid platforms
    └── Schemas/
        ├── configSchemeGeneric.json    # Validation rules for x86/Generic
        ├── configSchemeCoral.json      # Validation rules for Google Coral
        └── configSchemeFusion.json     # Validation rules for Fusion AI
```

### 1. Active Configuration (`config.json`)

This file defines the Design of Experiments (DoE). It tells the framework which models to load, how to optimize them, and which dataset to use.
#### Key Sections

  * `models`: A list of model objects.
    * If `"native": true`: The framework looks up details in `models_library.json`. You only need to provide the `model_name`.
    * If `"native": false`: You must provide all details (module, class, weights path, image size, etc.) manually.

  * `optimizations`: The specific strategy to apply.

    * Note: The JSON schema enforces `maxItems: 1` for this section, meaning you typically isolate one optimization strategy per experiment run.
  * `dataset`: Points to the root folder (must contain train/ and test/ subfolders).
  * `repetitions`: How many times to repeat the inference for statistical significance.

### 2. The Libraries (Registries)

These static JSON files serve as the "Menu" of available options.

`models_library.json`
Contains the default metadata for models supported out-of-the-box. This allows users to write compact configs (just `model_name`) while the framework loads the heavy metadata from here.

Key | Example | Description
-- | -- | --
module | torchvision.models | The python import path.
class_name | mobilenet_v2 | The class to instantiate.
weights_class | MobileNet_V2_Weights | The torchvision weights enum.
image_size | 224 | Required input resolution.

`optimizations_library.json`
Defines the valid enum values for different optimization strategies.
```json
{
    "Quantization": ["QInt8", "QUInt8"],
    "Pruning": ["Random", "LnStructured"],
    "Distillation": [true, false]
}
```

### 3. Validation Schemas
The framework uses strict **JSON Schemas** to validate `config.json` before running. The schema used depends on the `platform` selected.

#### Platform Constraints

The schema enforces hardware limitations directly in the configuration phase:

  1. Generic (configSchemeGeneric.json):
    * Supports All optimizations: Quantization, Pruning, and Distillation.
    * Used for standard CPU benchmarks.

  2. Coral & Fusion (configSchemeCoral.json, configSchemeFusion.json):
    * Quantization Restricted: The schema removes Quantization from the allowed properties in the optimizations object.
    * Reasoning: These platforms typically handle quantization via their own compilers (e.g., edgetpu_compiler) or require specific integer-only formats that are handled outside the standard PyTorch-to-ONNX flow defined in this config.




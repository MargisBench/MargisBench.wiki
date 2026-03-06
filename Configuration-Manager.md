**File:** [`ConfigurationModule/configurationManager.py`](../blob/main/ConfigurationModule/configurationManager.py)

The `ConfigurationManager` is the "Gatekeeper" of the framework. It is responsible for creating, loading, validating, and persisting the experimental configurations.

It ensures that the configuration dictionary passed to the [[Design of Experiments (DoE)]] is syntactically correct (via JSON Schemas) and semantically valid (checking file existence, library compatibility, and hardware constraints).



### Architecture: Platform Polymorphism
The class is designed as an **Abstract Base Class (ABC)**. The specific validation logic for optimization strategies depends on the underlying hardware platform.

| Class | Target Platform | Key Behavior |
| :--- | :--- | :--- |
| **`ConfigManagerGeneric`** | x86_64/ARM64 (CPU) | Allows all standard optimizations (Pruning, Quantization, Distillation) defined in the generic schema. |
| **`ConfigManagerCoral`** | Google Coral Dev Board | Uses `configSchemeCoral.json`. Restricts specific optimizations that are incompatible with the Edge TPU context. |
| **`ConfigManagerFusion`** | Fusion (Hybrid) | Uses `configSchemeFusion.json`. Inherits validation logic from Coral. |

### Key Features

#### 1. JSON Schema Validation
Every configuration is validated against a strict JSON Schema located in `ConfigurationModule/ConfigFiles/Schemas/`. This ensures required fields (like `batch_size`, `model_name`) exist and are of the correct type before the experiment starts.

#### 2. Model Verification (`_checkModels`)
The manager distinguishes between **Native** and **Custom** models:
* **Native (`native: True`):** Checks if the model exists in `models_library.json`. If found, it automatically injects the default metadata (e.g., standard image size, class names) into the config.
* **Custom (`native: False`):** Verifies that the provided `weights_path` actually exists on the filesystem.

#### 3. Automatic Distillation Pathing (`_createDistilledPaths`)
If **Distillation** is selected, the manager uses a heuristic string-matching algorithm to automatically find the correct "Teacher" weights. It scans the `ModelData/Weights/` directory for files containing `_distilled` and matches them to the model name using the **Longest Common Substring** method.

#### 4. Configuration History
To ensure reproducibility, every validated configuration is hashed (SHA-512). The manager offers to save the configuration to `configHistory.json` using the hash as the key. This allows you to reload exact experimental setups later.


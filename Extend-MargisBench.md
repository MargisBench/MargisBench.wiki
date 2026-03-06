# Adding Custom Models and New Datasets

This section outlines how users can integrate custom models and datasets into the framework.

> ⚠️ **Important Warning:** *While this extensibility is fully supported, MargisBench cannot guarantee the complete compatibility of novel architectures with the existing optimization pipeline, nor can it ensure their successful conversion into hardware-specific formats for diverse edge devices.*

---

## Custom Models

To add a custom model, follow these steps:

### Pre-training
First, pre-train a `torchvision` model on the Casting Products Dataset, or on another compatible classification dataset. 
* **Recommendation:** Replace only the final classification layer before training. The framework automatically performs this same replacement at load time via the `_replaceModelClassifier` method, which detects and substitutes the last `nn.Linear` layer to match the target number of classes.

### Weight Placement
Once training is complete, place the weights file (`.pth` format) inside the directory `MargisBench/ModelData/Weights/`. 
* The framework supports both raw `state_dict` checkpoints and checkpoint dictionaries containing a `model_state_dict` key. 
* **Distillation:** If the Distillation optimization is intended to be used with this model, a distilled version of the weights must also be provided in the same directory. Follow the naming convention `<model_name>_distilled.pth`, as the framework performs an automatic best-match scan of that folder.

### Configuration
Define the model entry in the configuration file (`ConfigurationModule/ConfigFiles/config.json`), or provide it via an external config file path. 

Unlike native models, custom models do **not** need to be registered in `models_library.json`; the configuration manager validates them solely by checking that the specified `weights_path` exists on disk.

**Required settings:**
* `"native": false` must be set.
* The `module` and `class_name` fields are used to dynamically import and instantiate the model architecture at runtime.
* The `weights_class` field is required to load the correct preprocessing transforms via `torchvision`.

**Example Configuration Entry:**
```json
{
    "module":       "torchvision.models",
    "model_name":   "your_model_name",
    "native":       false,
    "weights_path": "ModelData/Weights/your_model_name.pth",
    "device":       "cpu",
    "class_name":   "your_class_name",
    "weights_class":"YourWeights.DEFAULT",
    "image_size":   "your_image_size",
    "num_classes":  "number_of_classes",
    "task":         "classification",
    "description":  "Brief description of the model"
}
```

# Custom Dataset
Integrating a custom dataset into MargisBench is a streamlined process, provided a few structural and configuration requirements are met.

## Directory Structure
The dataset must adhere to the standard `torchvision` `ImageFolder` format. All images should be organized into distinct class subdirectories within `train/` and `test/` splits.

```text
dataset_root/
├── train/
│   ├── class_1/
│   ├── class_2/
│   └── ...
└── test/
    ├── class_1/
    ├── class_2/
    └── ...
```

- **Initialization Check**: The framework strictly enforces this structure during initialization. It verifies that the `test/` directory contains at least two valid classes, aborting execution if this condition is not satisfied.

- **Pruning Requirement**: The `test/` split is always required for baseline inference. However, the `train/` split becomes strictly mandatory if the Pruning optimization is enabled, as it is necessary for post-pruning fine-tuning.

## Integration & Validation

- **Update Configuration**: Update the `dataset` section of the configuration file with the relative `data_dir` path and the desired `batch_size`.

- **Verify Compatibility**: Ensure that the provided model weights (`weights_path`) are fully compatible with this custom dataset. The number of output classes must align perfectly with this custom datset. The number of output classes must align perfectly with the dataset's architecture, as defined in the `num_classes` field. 

As long as these elements are consistent, MargisBench handles the rest, automatically deriving and applying the correct preprocessing transforms across all execution pipelines based on the specified `weights_class`.

# Adding a New Hardware Platform Support

This guide walks you through every piece of the MargisBench framework that must be touched to add support for a new hardware platform. The framework uses the **Strategy Pattern** extensively: a central orchestrator ([`PlatformContext`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/PlatformContext/platform_context.py)) selects and composes a set of platform-specific strategy objects at runtime based on the user's hardware choice.

> **Existing platforms** (for reference): `generic`, `coral`, `fusion_844_ai`

---

## Architecture Overview

When the framework starts, `PlatformContext.__init__()` calls `pickAPlatform()`, reads the user's choice, and then instantiates **one concrete implementation per strategy interface** for that platform. Every public operation on `PlatformContext` simply delegates to the appropriate strategy object:

| Role | Abstract Base (Strategy Interface) | Concrete Implementations |
|---|---|---|
| Inference execution | `RunnerModule` | `RunnerModuleGeneric`, `RunnerModuleCoral`, `RunnerModuleFusion` |
| Platform init & model conversion | `Initializers` | `GenericInitializer`, `CoralInitializer`, `FusionInitializer` |
| Configuration management | `ConfigManager` | `ConfigManagerGeneric`, `ConfigManagerCoral`, `ConfigManagerFusion` |
| Dependency download | `PackageDownloadManager` | `PackageDownloadManagerGeneric`, `PackageDownloadManagerCoral`, `PackageDownloadManagerFusion` |
| Results plotting | `Plotter` | `PlotterGeneric`, `PlotterCoral`, `PlotterFusion` |
| Statistics calculation | `CalculateStats` | `CalculateStatsGeneric`, `CalculateStatsCoral`, `CalculateStatsFusion` |

---

## Step-by-Step Checklist

### 1. Register the Platform Name

**File:** [`ConfigurationModule/ConfigFiles/supported_devices_library.json`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/ConfigurationModule/ConfigFiles/supported_devices_library.json)

This is the **source of truth** for which platforms exist. The `pickAPlatform()` utility reads this file to populate the interactive selection prompt. Add your platform's identifier string to the `"devices"` array:

```json
{
    "devices": ["generic", "coral", "fusion_844_ai", "my_new_platform"]
}
```

> ⚠️ The string you add here is the **platform key** used everywhere else in the codebase (file names, directory names, JSON keys, `match` cases). Keep it lowercase and consistent.

---

### 2. Declare Supported Optimizations

**File:** [`ConfigurationModule/ConfigFiles/supported_optimizations.json`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/ConfigurationModule/ConfigFiles/supported_optimizations.json)

Add a key for your platform listing which optimizations it supports (`Quantization`, `Pruning`, `Distillation`):

```json
{
    "generic": ["Quantization", "Pruning", "Distillation"],
    "coral":   ["Pruning", "Distillation"],
    "fusion_844_ai": ["Pruning", "Distillation"],
    "my_new_platform": ["Pruning"]
}
```

This file is read by `ConfigManager._checkOptimizations()` to validate that the user's config file only requests optimizations that are compatible with the chosen platform.

---

### 3. Add a Configuration JSON Schema

**Directory:** `ConfigurationModule/ConfigFiles/`

Each `ConfigManager` subclass loads a platform-specific JSON schema to validate the user's configuration file. Create a new schema file:

```
ConfigurationModule/ConfigFiles/configSchemeMyNewPlatform.json
```

Model it after the existing schemas (e.g., `configSchemeGeneric.json` or `configSchemeCoral.json`). It should define the required fields and their types for a valid configuration targeting your platform.

---

### 4. Implement `ConfigManager` — Strategy: Configuration

**File:** [`ConfigurationModule/configurationManager.py`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/ConfigurationModule/configurationManager.py)

Create a new concrete subclass of `ConfigManager` (ABC). The only abstract method to implement is `_checkOptimizations()`, which validates the optimization block in the user's config file for your platform's constraints.

```python
class ConfigManagerMyNewPlatform(ConfigManager):

    def __init__(self, platform: str):
        super().__init__(platform)
        schema_path = Path(config_schemas_path) / "configSchemeMyNewPlatform.json"
        with open(schema_path, "r") as config_schema_file:
            self._schema = load(config_schema_file)

    def _checkOptimizations(
        self,
        optimizations: Dict[str, Union[str, int]],
        model_dicts: List[Dict[str, Union[str, int, bool]]]
    ) -> bool:
        # Implement your platform-specific optimization validation logic here.
        # You can reuse ConfigManagerCoral._checkOptimizations(self, ...) if the
        # rules are identical.
        ...
```

---

### 5. Implement `Initializers` — Strategy: Platform Setup & Model Conversion

**File:** [`PlatformInitializers/initializer.py`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/PlatformInitializers/initializer.py)

Create a concrete subclass of `Initializers` (ABC). You must implement all three abstract methods:

| Abstract Method | Responsibility |
|---|---|
| `setUpPlatform()` | Configure the physical hardware (SSH, drivers, permissions, performance modes, etc.) |
| `convertModels()` | Convert/compile ONNX models into the format required by your hardware, only if needed (e.g., `.tflite`, `.hef`, your custom format) |
| `initialize()` | Main entry point that calls `convertModels()` and `setUpPlatform()` in the correct order |

Additionally, implement the getters/setters `getConfig()`, `setConfig()`, `getConfigID()`, `setConfigID()` as done in `CoralInitializer` and `FusionInitializer`.

```python
class MyNewPlatformInitializer(Initializers):

    def __init__(self, config=None, config_id=None):
        self.__config = config
        self.__config_id = config_id

    def setUpPlatform(self) -> None:
        # SSH into the device, enable performance mode, load drivers, etc.
        ...

    def convertModels(self) -> None:
        # Convert ONNX models to your platform's native format
        ...

    def initialize(self) -> None:
        self.convertModels()
        self.setUpPlatform()

    def getConfig(self): return self.__config
    def setConfig(self, config): self.__config = config
    def getConfigID(self): return self.__config_id
    def setConfigID(self, config_id): self.__config_id = config_id
```

If your platform needs conversion scripts (like Coral's `CoralConverter` or Fusion's `FusionConverter`), add a dedicated subdirectory under `Converters/`.

---

### 6. Implement `RunnerModule` — Strategy: Inference Execution

**File:** [`Runner/runner.py`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/Runner/runner.py)

Create a concrete subclass of `RunnerModule` (ABC). The single abstract method `_runInference()` is where the actual inference loop runs.

For hardware accelerators (Coral, Fusion), inference does **not** run inside Python directly. Instead, `_runInference()` acts as a **remote execution orchestrator**: it triggers a shell script that runs natively on the target device, waits for it to complete, pulls back a CSV file of results, and then parses that CSV into a stats dictionary.

The chain is (Example with Coral):

```
PlatformContext.run()
    └─► RunnerModule._runInference()          [Python, on host machine]
            ├─► mdt exec / ssh  ──────────►  run_suite.sh   [Shell, on target device]
            │                                    └─► benchmark_model / inference binary
            │                                           └─► produces benchmark_results.csv
            └─► mdt pull / scp  ◄──────────  benchmark_results.csv
                    └─► CalculateStats.calculateStats(csv_path)
                            └─► returns stats dict
```
The scripts needed for the inference onto the edge device must be pushed on the device in the initialization phase, It is detailed in the 
section 5 (Implement `Initializers` — Strategy: Platform Setup & Model Conversion), specifically these should be pushed in `setUpPlatform()`.


```python
class RunnerModuleMyNewPlatform(RunnerModule):

    def __init__(self):
        pass

    def _runInference(
        self,
        aimodel: AIModel,
        input_data: DataLoader,
        config_id: str
    ) -> Dict[str, Any]:
        # Implement the inference loop using your platform's SDK/runtime.
        # Must return a stats dictionary (see CalculateStats below).
        ...
```

The returned dictionary is consumed by the DoE (Design of Experiment) engine and must match the keys expected by your `CalculateStats` and `Plotter` implementations.

---

### 7. Implement `PackageDownloadManager` — Strategy: Dependency Management

**File:** [`PackageDownloadModule/packageDownloadManager.py`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/PackageDownloadModule/packageDownloadManager.py)

Create a concrete subclass of `PackageDownloadManager` (ABC). You must implement:

| Abstract Method | Responsibility |
|---|---|
| `__init__()` | Set `self._platform`, `self._deps_dir`, and optionally `self._converter_dir`, `self._converter_venv_dir`, `self._builder` |
| `_checkAlreadyInstalled()` | Read `.installed.json` and return `(bool, bool)` indicating whether dependencies are already present |
| `_downloadDependencies(platform, installed_requirements_dict)` | Install the missing packages (pip install, venv creation, etc.) |

```python
class PackageDownloadManagerMyNewPlatform(PackageDownloadManager):

    def __init__(self):
        self._platform = "my_new_platform"
        self._deps_dir = Path(requirements_file_directory) / "MyNewPlatform"
        # If your platform needs a dedicated venv for conversion:
        # self._converter_dir = Path(converters_file_directory) / "MyNewPlatformConverter"
        # self._converter_venv_dir = Path(self._converter_dir) / "venv"
        # self._builder = venv.EnvBuilder(with_pip=True)

    def _checkAlreadyInstalled(self) -> (bool, bool):
        ...

    def _downloadDependencies(self, platform: str, installed_requirements_dict) -> None:
        ...
```

**Create the requirements directory and file:**

```
PackageDownloadModule/requirementsFileDirectory/MyNewPlatform/my_new_platform.txt
```

List in that file any Python packages that need to be pip-installed for your platform that are not already in the base `setup.py`/`requirements.txt`.

If other virtual environments are needed, the requirements should be listed in dedicated _requirements file_ in the dedicated target platform folder. 

Moreover, in order to keep track if the required packages are already installed for a new platform, `PackageDownloadModule/requirementsFileDirectory/.installed.json` should be updated in the following way:

```json
{
    "generic": false,
    "coral": false,
    "fusion_844_ai": false,
    "my_new_platform": false
}

```

As anticipated, this file aims to keep track of requirements installation's state for each platform.

---

### 8. Implement `CalculateStats` — Strategy: Statistics Calculation

**File:** [`Utils/calculateStats.py`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/Utils/calculateStats.py)

Create a concrete subclass of `CalculateStats` (ABC). Implement the single static/class method `calculateStats()` with the signature and return dictionary format appropriate for your platform's runtime output.

```python
class CalculateStatsMyNewPlatform(CalculateStats):

    def calculateStats(/* platform-specific parameters */) -> Dict[str, float]:
        # Parse your platform's profiling output (CSV, JSON, etc.)
        # and return a stats dictionary.
        stats = {
            "Total model run time": ...,
            "Avg. model run time per batch": ...,
            "FPS": ...,
            "Accuracy": ...,
            # Add any platform-specific keys here
        }
        return stats
```

> **Note:** The keys in the returned dict must match what your `Plotter` implementation expects.

---

### 9. Implement `Plotter` — Strategy: Results Visualization

**File:** [`Utils/plotter.py`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/Utils/plotter.py)

Create a concrete subclass of `Plotter` (ABC). The two abstract methods to implement are:

| Abstract Method | Responsibility |
|---|---|
| `profile_plot(df, save_path)` | Generate platform-specific profiling charts (e.g., kernel time breakdown) |
| `create_plots(df, save_path)` | Orchestrate all plots for your platform; call the shared base-class methods as needed |

```python
class PlotterMyNewPlatform(Plotter):

    def profile_plot(self, df: pd.DataFrame, save_path: str) -> None:
        # Generate platform-specific profiling charts
        ...

    def create_plots(self, df: pd.DataFrame, save_path: str) -> None:
        self.pareto_plot(df, save_path)
        self.time_interaction_plot(df, save_path)
        self.time_box_plot(df, save_path)
        self.profile_plot(df, save_path)
        self.accuracy_plot(df, save_path)
        self.heatmap_plot(df, save_path)
```

The base class `Plotter` already provides default implementations for `accuracy_plot`, `heatmap_plot`, `pareto_plot`, `time_interaction_plot`, and `time_box_plot` that can be reused directly.

---

### 10. Wire Everything in `PlatformContext`

**File:** [`PlatformContext/platform_context.py`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/PlatformContext/platform_context.py)

This is the **central wiring point**. Add a new `case` to the `match self.__platform:` block in `PlatformContext.__init__()`:

```python
case "my_new_platform":

    # --- MyNewPlatform Imports ---
    from PackageDownloadModule.packageDownloadManager import PackageDownloadManagerMyNewPlatform
    from ConfigurationModule.configurationManager import ConfigManagerMyNewPlatform
    from PlatformInitializers.initializer import MyNewPlatformInitializer
    from Runner.runner import RunnerModuleMyNewPlatform
    from Utils.plotter import PlotterMyNewPlatform

    acceleratorWarning()  # Remove if your platform is CPU-based (like generic)

    self.__configurationManager = ConfigManagerMyNewPlatform(self.__platform)
    self.__packageDownloadManager = PackageDownloadManagerMyNewPlatform()
    self.__initializer = MyNewPlatformInitializer()
    self.__runnerModule = RunnerModuleMyNewPlatform()
    self.__plotter = PlotterMyNewPlatform()
```

> **Important:** Imports are intentionally **lazy** (inside the `case` block) so that platform-specific SDKs (e.g., TensorFlow Lite, HailoRT) are not imported when running on a different platform. Follow this same pattern.

---

### 11. Update the `.installed.json` Initialization Script

**File:** [`initialize_project.sh`](https://github.com/Salvr28/MargisBench/blob/3e55026ef65b6f648df94a5581e0259eb2bd5375/initialize_project.sh)

The `initialize_project.sh` script auto-generates `PackageDownloadModule/requirementsFileDirectory/.installed.json` by reading the platform list from `supported_devices_library.json`. Since you already updated that file in **Step 1**, re-running `initialize_project.sh` will automatically add your new platform key (set to `false`) to `.installed.json`. No manual edits are needed — just re-run the script.

---

## Summary of Files to Create / Modify

| Action | File / Directory |
|---|---|
| ✏️ **Edit** | `ConfigurationModule/ConfigFiles/supported_devices_library.json` |
| ✏️ **Edit** | `ConfigurationModule/ConfigFiles/supported_optimizations.json` |
| ✏️ **Edit** | `PlatformContext/platform_context.py` |
| ✏️ **Edit** | `ConfigurationModule/configurationManager.py` |
| ✏️ **Edit** | `PlatformInitializers/initializer.py` |
| ✏️ **Edit** | `Runner/runner.py` |
| ✏️ **Edit** | `PackageDownloadModule/packageDownloadManager.py` |
| ✏️ **Edit** | `PackageDownloadModule/requirementsFileDirectory/.installed.json` |
| ✏️ **Edit** | `Utils/calculateStats.py` |
| ✏️ **Edit** | `Utils/plotter.py` |
| 🆕 **Create** | `ConfigurationModule/ConfigFiles/configSchemeMyNewPlatform.json` |
| 🆕 **Create** | `PackageDownloadModule/requirementsFileDirectory/MyNewPlatform/my_new_platform.txt` |
| 🆕 **Create** (optional) | `PlatformInitializers/MyNewPlatformScripts/` |

---

## Data Flow Diagram

```
User starts framework
        │
        ▼
pickAPlatform()  ──reads──▶  supported_devices_library.json
        │
        ▼
PlatformContext.__init__()
        │
        match platform
        │
        ├─ "generic"         ──▶ Generic* strategy objects
        ├─ "coral"           ──▶ Coral* strategy objects
        ├─ "fusion_844_ai"   ──▶ Fusion* strategy objects
        └─ "my_new_platform" ──▶ MyNewPlatform* strategy objects
                                       │
                    ┌──────────────────┼──────────────────────┐
                    │                  │                       │
           ConfigManager      PackageDownloadManager    Initializer
           (validates config,  (installs SDK deps)      (converts models,
            reads schema)                                 sets up device)
                    │
                    ▼
                  run()
                    │
                    ▼
              RunnerModule._runInference()
                    │
                    ▼
              CalculateStats.calculateStats()
                    │
                    ▼
              Plotter.create_plots()
```
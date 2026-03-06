**File:** [`PlatformContext/platform_context.py`](../blob/main/PlatformContext/platform_context.py)

The `PlatformContext` class is the architectural backbone of the framework. It implements a **Strategy/Abstract Factory Pattern** to abstract the underlying hardware details from the high-level benchmarking logic.

When the framework starts, a target platform will be chosen by the user and this class will create the adequate objects (specific for each platform) to perform the next steps correctly. This allows the [[Design of Experiments (DoE)]] to write code once (`context.run(...)`) that works across widely different architectures.



### Supported Platforms
The platform is detected via the helper `pickAPlatform()`.

| Platform ID | Description | Hardware |
| :--- | :--- | :--- |
| **`generic`** | Standard execution using ONNX Runtime. | CPU (x86_64/ARM64). |
| **`coral`** | Edge TPU acceleration. | Google Coral Dev Board. |
| **`fusion_844_ai`** | Hailo-8 AI Accelerator. | TTControl Fusion 844 AI Board. |

### Dynamic Module Loading
Based on the detected platform, the `__init__` method initializes a specific suite of helper objects. This ensures that incompatible libraries (like `pycoral`) are only imported when actually running on that hardware.

| Component | Generic Implementation | Coral Implementation | Fusion Implementation |
| :--- | :--- | :--- | :--- |
| **Config Manager** | `ConfigManagerGeneric` | `ConfigManagerCoral` | `ConfigManagerFusion` |
| **Runner** | `RunnerModuleGeneric` | `RunnerModuleCoral` | `RunnerModuleFusion` |
| **Initializer** | `GenericInitializer` | `CoralInitializer` | `FusionInitializer` |
| **Plotter** | `PlotterGeneric` | `PlotterCoral` | `PlotterFusion` |
| **Downloader** | `PackageDownloadManagerGeneric` | `PackageDownloadManagerCoral` | `PackageDownloadManagerFusion` |

### Class API

#### `__init__(self)`
Constructor.
1.  Calls `pickAPlatform()` to identify the hardware.
2.  Imports the platform-specific modules inside the `match/case` block (Lazy Importing).
3.  Instantiates the concrete managers for that platform.

#### `run(self, aimodel, input_data, config_id) -> dict`
Delegates the inference execution to the active **Runner**.
* **Generic:** Runs standard `ort.InferenceSession`.
* **Coral:** Compiles the model to `tflite`/`edgetpu` format transparently and runs on the TPU.

#### `initializePlatform(self, config, config_id)`
Delegates setup to the **Initializer**.
* Ensures directories exist.
* Checks if the platform compiler (e.g., `edgetpu_compiler`) is accessible.

#### `checkDownloadedDependencies(self)`
Delegates to the **PackageDownloadManager**.
* Checks if system-level dependencies (like `libedgetpu`) are installed.

#### `createConfigFile(self, config) -> str`
Delegates to the **ConfigurationManager**.
* Validates the config against the **platform-specific** JSON schema (e.g., forbidding Quantization on generic if not supported, or enforcing specific parameters for Coral).

#### `createPlots(self, df, save_path)`
Delegates to the **Plotter**.
* Generates plots relevant to the specific platform (e.g., including power consumption metrics if the platform supports hardware probing).

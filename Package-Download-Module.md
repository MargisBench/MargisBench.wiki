**File:** [`PackageDownloadManager/packageDownloadManager.py`](../blob/main/PackageDownloadManager/packageDownloadManager.py)

The `PackageDownloadManager` module serves as the **Dependency Resolver** for the framework.

Since different hardware platforms (Coral, Fusion, Generic) require vastly different and often conflicting Python libraries, installing everything in a single environment would lead to "Dependency Hell." This module solves that by applying the **Strategy Pattern** to install only what is strictly necessary for the active platform.

It also handles **Environment Isolation** by automatically creating Python Virtual Environments (`venv`) for specific sub-modules (like Model Converters) that require older or modified package versions.



### Directory Structure
The module relies on a specific file structure to locate requirement lists and track state:

```text
PackageDownloadModule/
└── requirementsFileDirectory/
    ├── .installed.json             # State file (tracks which platforms are installed)
    ├── Generic/generic.txt         # Standard libraries (pandas, torch, etc.)
    ├── Coral/
    │   ├── coral.txt               # Runtime libs (pycoral, tflite_runtime)
    │   └── coral_converter.txt     # Converter libs (onnx2tf, tensorflow) -> Goes into VENV
    └── Fusion/
        ├── fusion.txt              # Runtime libs
        └── fusion_converter.txt    # Converter libs -> Goes into VENV
```

### The Abstract Base Class
**`class PackageDownloadManager(ABC)`**
Defines the workflow for dependency checking.
* **`checkDownloadedDependencies(self)`**: The public entry point.
    1.  Reads `.installed.json`.
    2.  Calls `_checkAlreadyInstalled()` to see if the current platform is marked `true`.
    3.  If `false`, calls `_downloadDependencies()` and updates the JSON file upon success.

---

### Strategy 1: Generic
**`class PackageDownloadManagerGeneric`**

Handles dependencies for standard x86/Nvidia execution.
* **Behavior:** Installs packages from `Generic/generic.txt` directly into the current Python environment using `pip`.
* **Use Case:** Standard ONNX Runtime execution.

---

### Strategy 2: Coral (Edge TPU)
**`class PackageDownloadManagerCoral`**

Handles the complex setup for Google Coral.

* **Global Dependencies:** Installs `Coral/coral.txt` (runtime libraries) into the main environment.
* **Isolated Environment:**
    * Creates a dedicated **Virtual Environment** at `Converters/CoralConverter/venv`.
    * Installs `Coral/coral_converter.txt` *inside* this venv.
    * *Reason:* The conversion tools (like `onnx2tf` or standard `tensorflow`) are heavy and often conflict with the lightweight runtime libraries needed for inference.

---

### Strategy 3: Fusion (Hailo-8)
**`class PackageDownloadManagerFusion`**

Handles setup for Fusion AI / Hailo-8.

* **Global Dependencies:** Installs `Fusion/fusion.txt` into the main environment.
* **Isolated Environment:**
    * Creates a dedicated **Virtual Environment** at `Converters/FusionConverter/venv`.
    * Installs `Fusion/fusion_converter.txt` inside this venv.
    * *Reason:* Ensures the Hailo Dataflow Compiler dependencies do not pollute the main framework.

### State Tracking (`.installed.json`)
To avoid running `pip install` on every startup, the module maintains a state file:

```json
{
    "generic": true,
    "coral": false,
    "fusion_844_ai": false
}
```

If you switch platforms (e.g., from Generic to Coral), the manager detects that coral is false and automatically triggers the download process.
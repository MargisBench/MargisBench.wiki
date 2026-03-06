**File:** [`Utils/utilsFunctions.py`](../blob/main/Utils/utilsFunctions.py)

This module is a collection of helper functions that support the entire framework. It handles cross-cutting concerns such as system cache management, string manipulation, interactive CLI prompts, and dynamic PyTorch model manipulation.

### 1. System & Platform Utilities

#### `cleanCaches() -> None`
To ensure fair and reproducible benchmarks, the system RAM must be "cold" before every run.
* **Mechanism:** It executes a shell script (`cleancache.sh`) that writes `3` to `/proc/sys/vm/drop_caches`.
* **Effect:** Drops PageCache, dentries, and inodes, forcing the OS to reload data from disk/SSD for the next inference.
* **Requirement:** Requires `sudo` privileges (handled by [[Platform Initializers]]).



#### `pickAPlatform() -> str`
Provides an interactive Command Line Interface (CLI) for the user to select the target hardware.
* **Library:** Uses `questionary` to create a selection arrow menu.
* **Source:** Reads valid options from `supported_devices_library.json`.

#### `subRunQueue(...)`
A wrapper function designed for the `multiprocessing` module.
* **Purpose:** It runs the `context.run()` method inside a separate process and puts the result (or error trace) into a `Queue`. This isolation ensures that memory leaks or crashes in the inference engine do not kill the main DoE orchestrator.

---

### 2. Model & Training Utilities

#### `trainEpoch(...) -> float`
Implements a **Fine-Tuning** strategy used during pruning.
* **Logic:**
    1.  **Freeze All:** Sets `requires_grad = False` for *all* parameters in the model.
    2.  **Unfreeze Classifiers:** Iterates through modules, finds `torch.nn.Linear` layers, and sets `requires_grad = True`.
    3.  **Train:** Performs one epoch of training using the provided optimizer and criterion.
* **Use Case:** Recovering accuracy after structural pruning by retraining only the head.

#### `getModelTransforms(model_info) -> transforms.Compose`
Dynamically loads the correct preprocessing pipeline for a model.
* **Reflection:** It imports the module string (e.g., `torchvision.models`) and retrieves the specific weights class (e.g., `MobileNet_V2_Weights.DEFAULT`) defined in the configuration.
* **Returns:** A standardized `torchvision.transforms` object matching the pre-training conditions.

#### `compareModelArchitecture(model1, model2)`
Uses Python's `difflib` to perform a line-by-line comparison of the string representations of two PyTorch models.
* **Output:** Prints a "Git Diff" style output showing exactly which layers were added, removed, or modified (e.g., during Pruning).

---

### 3. String & File Utilities

#### `getLongestSubString(string1, string2) -> str`
Uses `difflib.SequenceMatcher` to find the longest common substring.
* **Use Case:** Used by the [[Configuration Manager]] to intelligently match model names in the config (e.g., "mobilenet") to filenames on disk (e.g., "mobilenet_v2_quantized.pth") even if they aren't exact matches.

#### `getHumanReadableValue(value, suffix="B") -> str`
Converts raw bytes into human-readable formats (KB, MB, GB).
* **Example:** `getHumanReadableValue(1048576)` $\to$ `"1.00MB"`.


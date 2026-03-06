**File:** [`PlatformInitializers/initializer.py`](../blob/main/PlatformInitializers/initializer.py)

The `Initializers` module is responsible for the **Provisioning** and **Deployment** phases of the framework.

While the [[Platform Context]] detects *which* hardware is available, the `Initializer` is the worker that prepares that hardware for benchmarking. This involves complex tasks such as cross-compilation, model quantization, network file transfer, and setting up execution environments on remote boards.



### The Abstract Base Class
**`class Initializers(ABC)`**
Defines the standard lifecycle for preparing a platform:
1.  **`convertModels()`**: Transforms the standard `.onnx` models into the hardware-specific format (e.g., `.tflite`, `.hef`).
2.  **`setUpPlatform()`**: Configures the physical device (e.g., setting CPU frequency, establishing SSH, pushing files).
3.  **`initialize()`**: The template method that executes the pipeline.

---

### Strategy 1: Generic (x86/Nvidia)
**`class GenericInitializer`**

Designed for standard local execution (CPU or GPU), the GPU support is for future extension.

* **Model Conversion:** None. It uses the `.onnx` files directly.
* **Platform Setup:**
    * **Privilege Escalation:** Checks for `sudo` rights to execute `/usr/bin/tee` and `/proc/sys/vm/drop_caches`. This is crucial for **Flushing RAM** before every inference run to ensure accurate benchmarking.
    * **Performance Mode:** Sets the CPU scaling governor to `performance`.

---

### Strategy 2: Google Coral (Edge TPU)
**`class CoralInitializer`**

Handles the pipeline for the Coral Dev Board or USB Accelerator. It relies on the `mdt` (Mendel Development Tool) for device communication.

#### Workflow
1.  **Calibration Data Generation:** Extracts a subset of the dataset to be used for **Full Integer Quantization**.
2.  **Model Conversion (ONNX $\to$ TFLite):**
    * Uses `onnx2tf` in a subprocess to convert the model.
    * Applies quantization parameters (per-channel, int8 inputs/outputs).
3.  **Compilation (TFLite $\to$ EdgeTPU):**
    * Runs the `edgetpu_compiler` to map the TFLite operators to the TPU hardware.
    * Handles directory structures for Base, Pruned, and Distilled variants.
4.  **Deployment:**
    * **Device Prep:** Sets thermal limits and CPU frequency via `mdt exec`.
    * **Push:** Transfers compiled models (`.tflite`), the test dataset, and benchmark scripts (`benchmark_model_arm8_final`) to `/home/mendel/` on the board.

---

### Strategy 3: Fusion 844 AI (Hailo-8)
**`class FusionInitializer`**

Handles the pipeline for the Fusion embedded board equipped with a Hailo-8 accelerator.

#### Workflow
1.  **Docker-Based Compilation:**
    * Because the Hailo Dataflow Compiler is complex, this module orchestrates a **Docker Container** (`hailo8_compiler`) to perform the conversion.
    * **Pipeline:** ONNX $\to$ HAR (Hailo Archive) $\to$ HEF (Hailo Executable Format).
2.  **Dataset Serialization:**
    * Converts standard image files into raw **Binary Files (`.bin`)**. This is required by the C++ inference runtime on the target device.
3.  **SSH & Networking:**
    * **Key Exchange:** Automatically generates an SSH key pair and copies it to the target (`ssh-copy-id`) to enable password-less execution.
    * **Configuration:** Relies on the environment variable `FUSION_HOST_IP` to locate the board.
4.  **Deployment & compilation:**
    * Transfers models (`.hef`), binary datasets, and C source code (`inference.c`) via SCP.
    * **Remote Compilation:** Connects via SSH and compiles the C inference script *on the target device* using `gcc` and `libhailort`.

---

### Prerequisites
* **Generic:** `sudo` access for the user.
* **Coral:** `mdt` tool installed and device accessible via USB/Network.
* **Fusion:**
    * Docker installed on the host.
    * Environment variable `FUSION_HOST_IP` set.
    * SSH access to the board.
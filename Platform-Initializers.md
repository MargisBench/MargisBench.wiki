**Directory:** [`PlatformInitializers/`](../tree/main/PlatformInitializers)

This module handles the **Provisioning** and **Deployment** phases of the framework. It bridges the gap between the host machine (where the framework runs) and the target hardware (where the inference happens).

It consists of the main Python driver (`initializer.py`) and two sub-directories containing the specific payloads (scripts and binaries) that are pushed to the remote devices.



### 1. The Driver: `initializer.py`
**File:** [`PlatformInitializers/initializer.py`](../blob/main/PlatformInitializers/initializer.py)

This file implements the **Strategy Pattern** to handle hardware-specific setup routines.

* **GenericInitializer:** Prepares standard x86_64/ARM64 platforms. It ensures `sudo` privileges are available for cache clearing (`/usr/bin/tee`) and sets CPU frequency scaling to `performance`.
* **CoralInitializer:** * Converts ONNX models to **Quantized TFLite**.
    * Compiles TFLite for **Edge TPU**.
    * Uses `mdt push` to send models and the `CoralScripts` folder to the Dev Board.
* **FusionInitializer:** * Uses a Docker container to compile ONNX to **HEF** (Hailo Executable Format).
    * Converts the dataset to raw binary files.
    * Uses `scp` to send models and the `FusionScripts` folder to the target.

---

### 2. Coral Scripts
**Directory:** [`PlatformInitializers/CoralScripts/`](../tree/main/PlatformInitializers/CoralScripts)

These files are transferred to `/home/mendel/` on the Google Coral Dev Board. They are executed remotely by the `RunnerModuleCoral`.

#### `accuracy.py`
A Python script using the `pycoral` library to measure accuracy and generate a confusion matrix.

* **Preprocessing:** It implements a robust `preprocess_image` function that mimics Torchvision's `Resize` (Bicubic) and handling **Quantization** manually (converting Float32 inputs to Int8/UInt8 if the model metadata requires it).
* **Inference:** Uses `make_interpreter` to load the `.tflite` model and iterates through the test dataset.
* **Output:** Prints the final accuracy percentage and a CLI-formatted Confusion Matrix.

#### `run_suite.sh`
The main orchestration script (Bash) for the Coral board.

1.  **Cache Clearing:** Executes `sync; echo 3 | sudo tee /proc/sys/vm/drop_caches` to ensure the RAM is cold before benchmarking.
2.  **Accuracy Run:** Calls `accuracy.py`.
3.  **Latency Benchmark:** Calls the native binary `benchmark_model_arm8_final` (a Google TensorFlow Lite tool) to get precise microsecond-level timings for initialization and inference.
4.  **Logging:** Parses the text outputs of both tools and consolidates them into `benchmark_results.csv`.

---

### 3. Fusion Scripts
**Directory:** [`PlatformInitializers/FusionScripts/`](../tree/main/PlatformInitializers/FusionScripts)

These files are transferred to the Fusion 844 AI (Hailo-8) board. Unlike Coral (which uses Python), Fusion inference is performed using **C** for maximum efficiency.

#### `inference.c`
A C application that links against `libhailort`. It performs the low-level management of the accelerator.

* **Virtual Device Creation:** Initializes `hailo_vdevice` and loads the `.hef` model file.
* **Buffer Management:** Manually allocates memory (`malloc`) for Input and Output streams based on the model's layer requirements.
* **Inference Loop:**
    * Reads raw `.bin` images (created by `FusionInitializer`).
    * Calls `hailo_infer`.
    * Measures two types of latency:
        * **HW Latency:** Time spent purely on the Hailo chip.
        * **Overall Latency:** Time including data transfer (PCIe/m.2) and host overhead.
* **Statistics:** Tracks accuracy and generates memory profile stats from trace files.

#### `run_suite.sh`
The orchestration script (Bash) for the Fusion board.

1.  **Compilation:** It compiles `inference.c` *on the target device* using `gcc`:
    ```bash
    aarch64-ttcontrol-linux-gcc -o inference inference.c /usr/lib/libhailort.so...
    ```
2.  **Cache Clearing:** Clears system caches to ensure fair testing.
3.  **Execution:** Runs the compiled `./inference` binary pointing to the dataset binaries and HEF model.
4.  **Parsing:** Extracts metrics (Accuracy, Latency, Memory Peak) from the logs and saves them to `benchmark_results.csv`.
---

### 4. Generic Scripts
**Directory:** [`PlatformInitializers/GenericScripts/`](../tree/main/PlatformInitializers/GenericScripts)

These files are used for the Generic Platform. Unlike Coral and Fusion, the inference is performed inside the framework thanks to ONNXRuntime Envirnoment.  

#### `cleancache.sh`
This file is used to put the value `3` into `/proc/sys/vm/drop_caches` file in order to drop `pagecache`, `dentries` and `inodes. 
For more check the man pages with `man proc_sys_vm`. 
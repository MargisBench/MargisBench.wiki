**Directory:** [`Converters/`](../tree/main/Converters)

This directory contains the tools, scripts, and compilers required to translate standard **ONNX** models into hardware-accelerated formats (**TFLite** for Coral, **HEF** for Fusion).

Unlike the Python-heavy `PlatformInitializers`, this module contains the low-level "worker" scripts that are often executed inside subprocesses or Docker containers.

### Directory Structure
```text
Converters/
├── CoralConverter/
│   ├── Calibration/
│   │   └── calibration_data.py       # Generates .npy files for quantization
│   ├── coral_compiler/               # Contains the edgetpu_compiler binary
│   └── TfModels/                     # Output folder for .tflite files
│
└── FusionConverter/
    ├── Calibration/
    │   └── calibration_data.py       # Generates .npy files (same logic as Coral)
    ├── DatasetConverter/
    │   └── dataset_converter.py      # Converts images to raw .bin for C++
    ├── fusion_compiler/
    │   └── docker_hailo_compiler.sh  # Orchestrates the Hailo compiler container
    └── HefModels/                    # Output folder for .hef files
```


### 1. Calibration Data Generation
**File:** `calibration_data.py` (Present in both subdirectories)

Both Google Coral and Hailo-8 require **Full Integer Quantization** (Int8) to run efficiently. To perform this quantization, the compilers need a "Representative Dataset" to measure dynamic ranges.

* **Function:** `generate_calibration_data`
* **Process:**
    1.  **Load Subset:** Loads a subset (default 200 samples) of the calibration set.
    2.  **Preprocessing:** Applies the **exact** preprocessing transforms defined by the model's weights (Resize $\to$ CenterCrop $\to$ Normalize).
    3.  **Critical Step:** Transposes the tensor format from PyTorch's **NCHW** (Channels First) to TensorFlow/Hailo's **NHWC** (Channels Last).
    4.  **Output:** Saves the result as a `.npy` binary file used by the compilers.

---

### 2. Fusion Converter
The Fusion pipeline is more complex due to the requirements of the Hailo Dataflow Compiler and the C++ runtime on the target board.

#### Dataset Conversion
**File:** `dataset_converter.py`

Since the Fusion board runs a C/C++ inference application, it cannot easily process standard JPEG/PNG files with Python libraries. This script pre-processes the dataset on the host machine.

* **`convertImagesToBin`:** Resizes, crops, and serializes images into raw **Binary (`.bin`)** files.
* **`createClassesFile`:** Generates a C header file (`classes.h`) containing an X-Macro table of class names, allowing the C++ application to print human-readable predictions.

#### Docker Compilation
**File:** `docker_hailo_compiler.sh`

The Hailo Dataflow Compiler is distributed as a Docker image. This script wraps the complex `docker run` command.

* **Volume Mapping:** It mounts the local `ModelData/ONNXModels` and `Converters/FusionConverter/HefModels` directories into the container.
* **Execution:** It runs a unified pipeline inside the container to:
    1.  **Parse:** ONNX $\to$ HAR (Hailo Archive).
    2.  **Optimize:** Applies quantization using the `.npy` calibration data.
    3.  **Compile:** HAR $\to$ HEF (Hailo Executable Format).
    4.  **Profile:** Generates memory usage reports.
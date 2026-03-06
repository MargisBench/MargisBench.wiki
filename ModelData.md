**Directory:** [`ModelData/`](../tree/main/ModelData)

This directory serves as the persistent storage layer for the framework. It holds the input data, the raw model weights, and the intermediate ONNX artifacts generated during the initialization phase.

### 1. Dataset
**Directory:** `ModelData/Dataset/`

Contains the image datasets used for benchmarking.
* **Structure:** The framework requires datasets to follow the standard `ImageFolder` structure:
  ```text
  casting_data/
  ├── train/           # Used for Quantization Calibration and Fine-Tuning
  │   ├── class_A/
  │   └── class_B/
  └── test/            # Used for Inference Benchmarking (Accuracy/Latency)
      ├── class_A/
      └── class_B/
  ```

### 2. Weights
**Directory:** `ModelData/Weights/`

Contains the PyTorch state dictionaries (`.pth` files) for the models.
* **Pre-trained Models:** Includes weights for the "Native" models supported by the framework (e.g., `mobilenet_v2`, `resnet18`), pre-trained specifically on the casting dataset.
* **Distilled Models:** Contains the "Student" weights used by the [[Optimization]] module when the **Distillation** strategy is selected.

### 3. ONNXModels
**Directory:** `ModelData/ONNXModels/`

This is an **auto-generated** directory.
* When the [[Design of Experiments (DoE)]] runs, it converts the PyTorch models into `.onnx` format and saves them here, organized by the unique `config_id`.
* These files serve as the input for the [[Converters]] (to generate TFLite/HEF files) and the [[Runner]] (for Generic execution).
**File:** [`BenchmarkingFactory/aiModel.py`](../blob/main/BenchmarkingFactory/aiModel.py)

The `AIModel` class serves as a standardized wrapper for PyTorch and Torchvision models. It abstracts the complexity of dynamic model loading, weight initialization, architecture modification (e.g., replacing classification heads), and ONNX export.

This class ensures that any model—whether native to the framework or external—can be treated uniformly by the [[Design of Experiments (DoE)]].

### Configuration: `model_info`
The class is initialized using a configuration dictionary (`model_info`). This dictionary defines the model's architecture, source, and physical constraints.

| Key | Type | Description |
| :--- | :--- | :--- |
| `module` | `str` | The Python library path to import (e.g., `'torchvision.models'`). |
| `class_name` | `str` | The specific class name of the model architecture (e.g., `'efficientnet_b0'`). |
| `weights_path` | `str` | Absolute path to the `.pth` file containing pre-trained weights. |
| `num_classes` | `int` | The number of output classes for the specific task. |
| `image_size` | `int` | The input resolution (H x W) required by the model (e.g., `224`). |
| `qat_mode` | `bool` | *(Optional)* If `True`, prepares the model for Quantization Aware Training (adds FakeQuant nodes). |
| `device` | `str` | The target device for operations (`'cpu'` or `'gpu'`, gpu for future extension). |

### Key Features

#### 1. Dynamic Model Loading
The class uses Python's `importlib` to dynamically instantiate models based on the string names provided in the configuration. It supports loading weights from both raw `state_dict` and checkpoint dictionaries containing a `model_state_dict` key.

#### 2. Automatic Classifier Replacement
To facilitate Transfer Learning or benchmarking on custom datasets, `AIModel` includes a heuristic method `_replaceModelClassifier`.
* It scans the model to locate the final `torch.nn.Linear` layer.
* It handles complex nested architectures (e.g., `Sequential` containers or specific heads).
* It automatically replaces the layer to match the `num_classes` defined in your config, preserving the original input features.

#### 3. ONNX Export
The `createOnnxModel` method handles the conversion of the PyTorch model to the ONNX format.
* **Dummy Input:** It attempts to fetch a real batch from the [[DataWrapper]] loader to trace the graph. If that fails, it generates a random tensor based on `image_size`.
* **Optimization:** Applies constant folding and uses Opset version 13.
* **Pathing:** Automatically saves the `.onnx` file to `ModelData/ONNXModels/{config_id}/`.


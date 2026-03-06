**File:** [`BenchmarkingFactory/dataWrapper.py`](../blob/main/BenchmarkingFactory/dataWrapper.py)

The `DataWrapper` class abstracts the complexity of dataset management. It is responsible for loading image data from the filesystem, applying model-specific transformations, and serving data via PyTorch `DataLoaders` for different stages of the benchmarking process (Inference, Fine-Tuning, and Quantization Calibration).

It acts as the bridge between the raw data on disk and the [[AIModel]].

### Configuration: `dataset_info`
The class requires a simple configuration dictionary (`dataset_info`) combined with the `model_info` (from [[AIModel]]) to correctly process images.

| Key | Type | Description |
| :--- | :--- | :--- |
| `data_dir` | `str` | Relative path to the dataset root. The folder must contain `train/` and `test/` subdirectories. |
| `batch_size` | `int` | The number of samples per batch to load during inference or training. |

### Key Features

#### 1. Automated Split Loading
When `loadInferenceData` is called, the wrapper automatically looks for standard subdirectory structures:
* **`.../test`**: Used to populate the **Inference Loader** (for benchmarking accuracy).
* **`.../train`**: Used to populate the **Fine-Tuning Loader** (for QAT or retraining).

#### 2. Dynamic Transformations
Instead of hardcoding transforms, the wrapper uses the `model_info` dictionary to fetch the exact preprocessing steps required by the specific model architecture (e.g., specific normalization means/stds or resizing to `224x224`).

#### 3. Quantization Calibration Support
For Post-Training Quantization (PTQ), algorithms often require a small, representative set of data to calibrate activation ranges. The `getCalibrationLoader` method generates a random `Subset` of the data (default 100 samples) specifically for this purpose.


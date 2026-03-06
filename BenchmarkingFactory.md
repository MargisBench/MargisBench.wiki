# BenchmarkingFactory Module

The **BenchmarkingFactory** is the core orchestration layer of the **MargisBench** framework. It acts as the central hub for managing the "Design of Experiments" (DoE), wrapping AI models, handling data pipelines, and applying optimization strategies.

## Directory Structure

The module is located in [`BenchmarkingFactory/`](../blob/main/BenchmarkingFactory) and contains the following key components:

*   **`doe.py`**: The main manager for running experiments (Design of Experiments).
*   **`aiModel.py`**: A wrapper class for PyTorch/ONNX models.
*   **`dataWrapper.py`**: Manages dataset loading, splitting, and transforms.
*   **`optimization.py`**: logic for model optimizations (e.g., Pruning).
*   **`calibrationDataReader.py`**: Utilities for ONNX quantization calibration.

---

## 1. Design of Experiments (`DoE`)
**File:** [`BenchmarkingFactory/doe.py`](../blob/main/BenchmarkingFactory/doe.py)

The `DoE` class is a **Singleton** responsible for orchestrating the entire benchmarking experiment. It takes a high-level configuration and a platform context, then manages the lifecycle of:
1.  Initializing the list of models.
2.  Applying requested optimizations (like pruning, quantization and distillation).
3.  Preparing the dataset.
4.  Running repetitions for statistical significance.


## 2. AIModel

**File:** [`BenchmarkingFactory/aiModel.py`](../blob/main/BenchmarkingFactory/aiModel.py)

The AIModel class is a wrapper that standardizes how the framework interacts with different neural networks. It encapsulates all necessary metadata and functionality for model manipulation.



## 3. DataWrapper

**File**: [`BenchmarkingFactory/dataWrapper.py`](../blob/main/BenchmarkingFactory/dataWrapper.py)

The DataWrapper abstracts the complexity of loading datasets from the filesystem. It creates PyTorch DataLoader instances for both inference and training (fine-tuning).


## 4. Optimization

**File**: [`BenchmarkingFactory/optimization.py`](../blob/main/BenchmarkingFactory/optimization.py)

This module implements the Strategy pattern for applying optimizations to models. The optimization supported by this module are:
 * **Pruning**: It applies pruning on the model, executes a fine-tuning depending on the given config
 * **Quantization**: It applies an INT8 / UINT8 quantization, uses a calibration set to tune quantization parameters
 * **Distillation**: It retrieves pre-trained distilled models relative to the models chosen

## 5. Calibration Data Reader
**File**: [`BenchmarkingFactory/calibrationDataReader.py`](../blob/main/BenchmarkingFactory/calibrationDataReader.py)

A utility class specifically designed for ONNX Runtime Quantization.
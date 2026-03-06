**File:** [`BenchmarkingFactory/optimization.py`](../blob/main/BenchmarkingFactory/optimization.py)

The `Optimization` module implements a **Strategy Pattern** to apply various model compression techniques. It defines a common interface (`Optimization` Abstract Base Class) that allows the [[Design of Experiments (DoE)]] to apply different optimization strategies interchangeably without knowing the specific implementation details.

### The Abstract Base Class
**`class Optimization(ABC)`**
Defines the contract for all optimization strategies.

* **`applyOptimization(...) -> Tuple[AIModel, bool]`**: The core method that transforms an [[AIModel]]. It returns the new optimized model and a boolean flag indicating if the model was loaded from cache (`True`) or newly created (`False`).
* **`getOptimizationInfo(info: str)`**: Retrieves specific configuration parameters.

---

### Strategy 1: Pruning
**`class PruningOptimization(Optimization)`**

Implements **Structural Pruning** using the `torch_pruning` library. This strategy physically removes parameters (channels/layers) from the model to reduce its size and FLOPs.

#### Key Features
* **Dependency Graph:** Uses an input batch to trace the model's dependency graph, ensuring that pruning one layer correctly propagates to connected layers (e.g., handling Residual connections).
* **Iterative Pruning:** Supports gradual pruning over `steps`, with optional **Fine-Tuning** between steps to recover accuracy.
* **Importance Methods:**
    * `Random`: Randomly selects channels to prune.
    * `LnStructured`: Prunes channels based on the Magnitude ($L_n$ norm) of weights.
* **Classifier Safety:** Automatically detects and ignores the final classification layer to prevent modifying the output dimension.

### Strategy 2: Quantization
**`class QuantizationOptimization(Optimization)`**

Implements Post-Training Static Quantization (PTQ) using ONNX Runtime. This strategy converts 32-bit floating-point weights and activations into 8-bit integers (Int8 or UInt8).

#### Key Features
* ONNX Workflow:

    1. Exports the PyTorch model to ONNX.
    2. Runs SymbolicShapeInference to fix dynamic axes.
    3. Performs Calibration using a subset of data (via CalibrationDataReader) to determine dynamic ranges.
    4. Quantizes the model using the QDQ (Quantize-Dequantize) format.

* Device Awareness: Automatically selects symmetric vs. asymmetric quantization schemes based on the target device (CPU vs GPU).

### Strategy 3: Distillation

**`class DistillationOptimization(Optimization)`**

Implements Knowledge Distillation (loading). Currently, this strategy is designed to load pre-distilled weights rather than performing the distillation training process itself. It replaces the current model's weights with a "Student" model that has already been trained to mimic a "Teacher".

#### Key Features 
* **Weight Replacement**: Swaps the standard weights with a specific path defined in the configuration.
* **Seamless Integration**: Wraps the new weights in a new [[AIModel]] instance, preserving the original architecture definition but changing the underlying parameters.

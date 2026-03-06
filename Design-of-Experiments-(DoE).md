**File:** [`BenchmarkingFactory/doe.py`](../blob/main/BenchmarkingFactory/doe.py)

The `DoE` class is the central orchestrator of the benchmarking framework. Implemented as a **Singleton**, it is responsible for the entire lifecycle of an experiment: initializing models, applying optimization strategies, executing the full factorial design, and performing statistical analysis on the results.

It bridges the gap between the abstract configuration and the physical execution on the [[Platform Context]].

### Experiment Lifecycle

#### 1. Initialization & Design Generation
Upon instantiation, the `DoE` parses the configuration to create a **Full Factorial Design**. This means every configured **Model** is paired with every configured **Optimization**.
* **Input:** A configuration dictionary containing lists of models, optimization techniques, and dataset parameters.
* **Output:** A schedule of tasks (e.g., `ResNet18 + Base`, `ResNet18 + Pruning`, `ResNet18 + Quantization`).

#### 2. Optimization Phase (`initializeDoE`)
Before any benchmarking begins, the `DoE` prepares the artifacts.
* It loads the [[DataWrapper]].
* It iterates through the design and applies the requested strategies (via the [[Optimization]] module).
* It generates the final `.onnx` files for inference.

#### 3. Execution Phase (`runDesign`)
The class iterates through the schedule and executes benchmarks.
* **Process Isolation:** Each inference run is executed in a separate `multiprocessing.Process` (via `runProcessBenchmark`). This ensures that memory states (e.g., Garbage Collection artifacts) from previous runs do not affect the timing of the current run.
* **Raw Data:** Metrics (Latency, FPS, etc.) are collected and saved to `doe_results_raw.csv`.

#### 4. Statistical Analysis Phase (`runAnova`)
Once the design is complete, the module analyzes the results to determine statistical significance. It automatically checks assumptions to select the correct statistical test.

### Automated Statistical Logic
The `DoE` uses `scipy`, `statsmodels`, and `pingouin` to rigorously analyze the data. It follows this decision tree:

1.  **Check Normality:** Uses the **Shapiro-Wilk** test on the residuals.
2.  **Check Homoscedasticity:**
    * If Normal: Uses **Bartlett’s Test**.
    * If Non-Normal: Uses **Levene’s Test**.
3.  **Select Test:**

| Normality (p > 0.05) | Homoscedasticity (p > 0.05) | Test Applied |
| :--- | :--- | :--- |
| **True** | **True** | **Standard ANOVA (F-Test)** |
| **True** | **False** | **Welch ANOVA** (Robust to unequal variances) |
| **False** | *(Ignored)* | **Kruskal-Wallis** (Non-parametric) |

### Class API

#### `__init__(self, context, config, config_id)`
Initializes the singleton. Parses the configuration to build the lists of [[AIModel]] and [[Optimization]] objects.

#### `initializeDoE(self)`
Triggers the "Setup" phase. It loads the dataset and creates all optimized versions of the models (creating ONNX files and applying pruning/quantization) so they are ready for the run phase.

#### `runDesign(self)`
Executes the loops.
* Sets up the `multiprocessing` context (spawn).
* Runs the `subRunQueue` for every combination in the design.
* Saves raw results to CSV.

#### `runAnova(self)`
Loads the raw CSV and performs the statistical analysis described above. It generates an `anova_results_summary.csv` and triggers the creation of interaction plots.

### Usage Example

```python
from BenchmarkingFactory.doe import DoE
from PlatformContext.platform_context import PlatformContext

# 1. Define the experiment configuration
config = {
    "models": [
        {"model_name": "resnet18", "native": True},
        {"model_name": "mobilenet_v2", "native": True}
    ],
    "optimizations": {
        "Pruning": {"method": "LnStructured", "amount": 0.5}
    },
    "dataset": {"data_dir": "ModelData/Dataset/casting_data", "batch_size": 1},
    "repetitions": 30
}

# 2. Setup Context
context = PlatformContext()
config_id = context.createConfigFile(config)

# 3. Initialize DoE (Singleton)
doe = DoE(context, config, config_id)

# 4. Lifecycle
doe.initializeDoE()  # Prepares models/optimizations
doe.runDesign()      # Runs the benchmarks
doe.runAnova()       # Generates stats and plots
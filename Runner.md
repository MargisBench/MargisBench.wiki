**File:** [`Runner/runner.py`](../blob/main/Runner/runner.py)

The `RunnerModule` is the **Execution Engine** of the framework. It is responsible for the actual act of "running inference."

It implements the **Strategy Pattern** to decouple the *benchmarking logic* (handled by the [[Design of Experiments (DoE)]]) from the *execution mechanism* (Local ONNX Runtime vs. Remote SSH/MDT commands).



### The Abstract Base Class
**`class RunnerModule(ABC)`**
Defines the contract for all execution strategies.
* **`_runInference(aimodel, input_data, config_id) -> dict`**: The single entry point. It takes a model and a dataset, executes the workload, and returns a standardized dictionary of statistics (Latency, FPS, Accuracy, Memory).

---

### Strategy 1: Generic (Local Execution)
**`class RunnerModuleGeneric`**

Executes the model **locally** on the host machine (CPU or GPU for future extension) using **ONNX Runtime**.

#### Key Features
* **IO Binding:** Uses `ort_session.io_binding()` to efficiently bind input/output tensors to the device (CPU/GPU), reducing data copy overhead between Python and the C++ runtime.
* **Profiling:** Enables `sess_options.enable_profiling = True` to generate a detailed JSON trace of execution time per operator.
* **Cache Cleaning:** Calls `cleanCaches()` (which triggers `sudo /usr/bin/tee /proc/sys/vm/drop_caches`) before the loop to ensure the benchmark measures cold-start or pure computation time without OS caching interference.
* **Metric Calculation:** Uses `CalculateStatsGeneric` to parse the ONNX profiling file and compute metrics.

---

### Strategy 2: Google Coral (Remote Execution)
**`class RunnerModuleCoral`**

Executes the model **remotely** on a connected Google Coral Dev Board.

#### Workflow
1.  **Command Construction:** It constructs a bash command to execute the `run_suite.sh` script (previously deployed by the [[Platform Initializers]]) on the target.
2.  **MDT Bridge:** Uses `mdt exec` (Mendel Development Tool) to send the command over USB/Network.
    ```bash
    mdt exec bash run_suite.sh ./Models/my_model.tflite 224 "class1 class2"
    ```
3.  **Result Retrieval:** Uses `mdt pull` to retrieve the `benchmark_results.csv` generated on the device.
4.  **Parsing:** Passes the CSV to `CalculateStatsCoral` to format the final dictionary.

---

### Strategy 3: Fusion / Hailo-8 (Remote Execution)
**`class RunnerModuleFusion`**

Executes the model **remotely** on a Fusion 844 AI (Hailo-8) board.

#### Workflow
1.  **SSH Connection:** Establishes a connection using the specific SSH private key generated during initialization (`~/.ssh/fusion_844_ai`).
2.  **Remote Execution:** Triggers the C inference binary wrapper.
    ```bash
    ssh -i key root@192.168.x.x ./run_suite.sh model_name ./hef_files/model.hef 1 224
    ```
3.  **Result Retrieval:** Uses `scp` (Secure Copy) to download the results CSV.
4.  **Parsing:** Passes the CSV to `CalculateStatsFusion`.

---

### Summary of Differences

| Feature | Generic | Coral | Fusion |
| :--- | :--- | :--- | :--- |
| **Runtime Engine** | ONNX Runtime | TFLite / EdgeTPU | HailoRT |
| **Execution Loc.** | Local Host | Remote (MDT) | Remote (SSH) |
| **Input Format** | `.onnx` | `.tflite` | `.hef` |
| **Profiling Source** | ONNX JSON Trace | Native Benchmark Tool | Standard POSIX timers|

**File:** [`Utils/plotter.py`](../blob/main/Utils/plotter.py)

This module handles the output of the framework. Once the [[Design of Experiments (DoE)]] completes the benchmarking and statistical analysis, the `Results` folder is populated with both raw data and generated visualizations.

The `Plotter` class follows the **Strategy Pattern** (Generic/Coral/Fusion) to generate hardware-specific profiling charts while sharing common logic for general performance metrics.



### Visualization Types

#### 1. Pareto Frontier Plot
**Method:** `pareto_plot`
This is the most critical chart for decision-making. It plots **Speed (FPS)** on the X-axis against **Accuracy (%)** on the Y-axis.
* **Yellow Line:** The "Pareto Frontier." Points on this line represent the optimal trade-offs (no other configuration is faster without losing accuracy, or more accurate without losing speed).
* **Grey Dashed Lines:** Visual delimiters indicating the bounds of the solution space.
* **Logic:** Uses the `oapackage` library to mathematically calculate the dominant set of solutions.

#### 2. Optimization Heatmap
**Method:** `heatmap_plot`
Shows the **relative improvement** compared to the unoptimized "Base" model.
* **Left Heatmap:** Speed Efficiency (% reduction in inference time).
* **Right Heatmap:** Accuracy Cost (Absolute % change in accuracy).
* **Usage:** Quickly identify which optimization (e.g., Pruning 50%) destroys accuracy too much for the gained speed.

#### 3. Stability Box Plots
**Method:** `time_box_plot`
Visualizes the consistency of the inference engine.
* **Scale:** Logarithmic (`log`) Y-axis is used to handle large variances between unoptimized and optimized models.
* **Interpretation:** A short box indicates stable, deterministic latency. A tall box with outliers indicates jitter or throttling.

---

### Platform-Specific Profiling
The `profile_plot` method differs based on the active [[Platform Context]] to reflect the underlying hardware execution model.

| Platform | Class | Stack Components | Description |
| :--- | :--- | :--- | :--- |
| **Generic** | `PlotterGeneric` | **Kernel** + **Seq Overhead** + **ORT Overhead** | Deconstructs ONNX Runtime execution into pure compute time vs. framework overhead. |
| **Coral** | `PlotterCoral` | **Init Time** + **Run Time** | Highlights the cost of loading the model onto the TPU vs. the actual execution loop. |
| **Fusion** | `PlotterFusion` | **Kernel** + **Total Overhead** | Separates the time spent on the Hailo-8 chip (Kernel) from host-device communication overhead (PCIe/M.2). |

## Plot Examples

### Interaction Plot

This plot tells how the optimization interact with the calculated Inference Time for each Model. 

![Interaction Plot](https://i.imgur.com/ciihauC.png)

### Optimization Heatmap

This plot shows the gain of Accuracy and Inference Time for each Model Configuration (Model + Optimization).

![Optimization Heatmap](https://i.imgur.com/V0tt2PC.png)

### Pareto Plot

This plot shows the Pareto Curve calculated maximizing the Inference Time and Accuracy. 

![Pareto Plot](https://i.imgur.com/VBSUYQS.png)


### Accuracy Plot

This plot shows the Accuracy reached by every executed Model Configuration (Model + Optimization).

![Accuracy Plot](https://i.imgur.com/wHKOPUU.png)

### Box Plot

This plot shows the variance of the Inference Time for each Model Configuration (Model + Optimization).

![BoxPlot](https://i.imgur.com/J6UTZiH.png)

### Profiling plot

This plot is created for each model and shows the profiling of the execution for each Optimization applied. 

![Profiling Plot](https://i.imgur.com/MgBVsHR.png)







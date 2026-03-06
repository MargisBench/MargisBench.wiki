**File:** [`Utils/plotter.py`](../blob/main/Utils/plotter.py)

This module handles the output of the framework. Once the [[Design of Experiments (DoE)]] completes the benchmarking and statistical analysis, the `Results` folder is populated with both raw data and generated visualizations.

The `Plotter` class follows the **Strategy Pattern** (Generic/Coral/Fusion) to generate hardware-specific profiling charts while sharing common logic for general performance metrics.

### Directory Structure
For every unique configuration run (identified by `config_id`), the framework creates a specific results folder:

```text
Results/
└── {config_id}/
    ├── DoEResults/
    │   ├── doe_results_raw.csv        # Contains every single repetition (Latency, FPS, Accuracy, Memory)
    │   └── anova_results_summary.csv  # Results of the Statistical Analysis (P-values, Significance)
    └── Plots/
        ├── Accuracy/                  # Bar charts comparing model accuracy
        ├── BoxPlots/                  # Log-scale distribution of inference times (Stability analysis)
        ├── Profiling/                 # Hardware-specific stacked bar charts
        ├── pareto_plot.png            # Speed vs Accuracy trade-off curve
        ├── interaction_plot.png       # Model vs Optimization interaction
        └── optimization_heatmap.png   # Relative improvement vs Base model
```

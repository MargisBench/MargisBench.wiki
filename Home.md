# Welcome to MargisBench

**MargisBench** is a modular, multi-platform benchmarking framework designed to evaluate and optimize Deep Neural Networks (DNNs) on edge devices.

It automates the **Design of Experiments (DoE)** lifecycle, allowing researchers and engineers to systematically explore the trade-offs between accuracy, latency, and resource consumption across different hardware architectures.

---

## High-Level Architecture

MargisBench is built around a **Factory Pattern** that abstracts the complexity of the underlying hardware. Whether you are running on a standard laptop (Generic), a Google Coral Dev Board, or a custom Fusion (Hailo-8) board, the framework provides a unified API for execution.

![High Level Block Diagram](images/HighLevel_blockDiagram.jpg)

### Core Components
* **[[Design of Experiments (DoE)]]:** The orchestrator that generates and executes the full factorial design of models $\times$ optimizations.
* **[[Platform Context]]:** The hardware abstraction layer. It automatically detects the device and loads the appropriate drivers (Runners, Initializers, Compilers).
* **[[Optimization]]:** A plug-and-play module for applying compression techniques like Structural Pruning, Quantization, and Knowledge Distillation.
* **[[AIModel]] & [[DataWrapper]]:** Standardized wrappers that ensure any PyTorch model and dataset can be plugged into the framework seamlessly.

---

## Workflow

The framework separates the logic between the **Host Device** (where the configuration, compilation, and statistical analysis happen) and the **Target Device** (where the physical inference occurs).

![Framework Flowchart](https://i.imgur.com/Zu1GOFr.jpeg)

1.  **Configuration:** Define your experiment (Models, Optimizations, Dataset) in a JSON file.
2.  **Provisioning:** The **[[Platform Initializers]]** prepare the target device (installing drivers, pushing assets via SSH/MDT).
3.  **Conversion:** The **[[Converters]]** translate PyTorch models into hardware-specific formats (ONNX $\to$ TFLite/HEF).
4.  **Execution:** The **[[Runner]]** execute the benchmark on the target.
5.  **Analysis:** The host collects raw logs, performs **[[Calculate Stats]]**, and generates **[[Plotter]]** (Pareto curves, Heatmaps, ANOVA).

---

## Documentation Index

### Core Modules
1.  **[[Design of Experiments (DoE)]]** - *The main orchestration engine.*
2.  **[[AIModel]]** - *Wrapper for model definition and manipulation.*
3.  **[[DataWrapper]]** - *Dataset loading and preprocessing.*
4.  **[[Optimization]]** - *Pruning, Quantization, and Distillation strategies.*

### Platform & Hardware
5.  **[[Configuration Manager]]** - *JSON validation and experiment history.*
6.  **[[Configuration Module]]** - *Format of config files and libraries.*
7.  **[[Platform Context]]** - *Hardware detection and strategy selection.*
8.  **[[Platform Initializers]]** - *Device provisioning and setup.*
9.  **[[Runner]]** - *Execution engines (Local vs Remote).*

### Deployment & Tools
10. **[[Plotter]]** - *Plotting and output directory structure.*
11. **[[Calculate Stats]]** - *Parsing logs and normalizing metrics.*
12. **[[Package Download Module]]** - *Dependency management and virtual environments.*
13. **[[Converters]]** - *Model compilation (TFLite, HEF) and calibration.*
14. **[[ModelData]]** - *Storage for Datasets, Weights, and ONNX files.*
15. **[[Utils Functions]]** - *Helper utilities for system and model tasks.*
16. **[[Command Line Interface]]** - *Command Line Interface for MargisBench*

### Extensibility and Possible Problems
17. **[[Extend MargisBench]]** - *A comprehensive guide to extend MargisBench.*
18. **[[Possible Problems]]** - *Possible problems that can be encountered and how manage them.*

---


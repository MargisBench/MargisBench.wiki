**File:** [`cli.py`](../blob/main/cli.py)

The **Command Line Interface (CLI)** is the primary entry point for the user. It wraps the complex underlying architecture (DoE, Platform Context, Runners) into a user-friendly terminal application.

It utilizes **Rich** for beautiful formatted output (tables, colors) and **Questionary** for interactive prompts, making it easy to generate configurations without manually editing JSON files.

### Key Features

#### 1. Interactive Configuration Wizard (`-i`)
Instead of writing the `config.json` manually, users can launch a step-by-step wizard.
* **Mechanism:** It queries the `models_library.json` and `optimizations_library.json` to present valid choices.
* **Platform Awareness:** It detects the current platform (via [[Platform Context]]) and only offers optimizations supported by that hardware (e.g., hiding unavailable quantization schemes).
* **Validation:** Automatically validates inputs (e.g., checking if `batch_size > 0`) before generating the file.

#### 2. Resource Discovery (`-l`)
The CLI can query the static libraries and display them in formatted tables.
* **Models Table:** Shows Model Name, Task, and Description.
* **Optimizations Table:** Shows available techniques valid for the current platform.

#### 3. Execution modes
The `main()` function handles the orchestration lifecycle based on the arguments provided:
1.  **Platform Detection:** Initializes [[Platform Context]].
2.  **Dependency Check:** Calls [[Package Download Module]].
3.  **DoE Initialization:** Sets up the [[Design of Experiments (DoE)]].
4.  **Execution:** Runs the benchmarks and statistical analysis.

---

### Command Arguments

| Argument | Long Flag | Description |
| :--- | :--- | :--- |
| **`-c`** | `--config-path` | Executes a benchmark run using a specific configuration file. If no path is provided, defaults to `config.json`. |
| **`-i`** | `--interactive` | Starts the interactive wizard to build a new configuration. |
| **`-l`** | `--list` | Lists all supported Models and Optimizations for the detected platform. |
| **`-a`** | `--anova` | Skips the benchmarking phase and re-runs the Statistical Analysis (ANOVA) on existing results. Useful for tweaking plots without re-running heavy inference. |
| **`-v`** | `--version` | Displays the current package version. |


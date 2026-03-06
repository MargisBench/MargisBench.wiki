MargisBench uses JSON-based configuration files to define benchmarking experiments across different hardware platforms. The configuration system is built around **platform-specific JSON schemas** that validate the structure and content of configuration files before execution.

## Configuration File Structure

The main configuration file (`config.json`) consists of four primary sections:

1. **models** - Array of model definitions to benchmark
2. **optimizations** - Collection of optimization techniques to apply
3. **dataset** - Dataset configuration for inference
4. **repetitions** - Number of times to repeat each experiment

---

## Supported Platforms

The framework supports three hardware platforms (at the moment), each with its own schema:
| Platform | Schema File | Supported Optimizations |
|----------|-------------|------------------------|
| **Generic** | [`configSchemeGeneric.json`](../blob/main/ConfigurationModule/ConfigFiles/Schemas/configSchemeGeneric.json) | Quantization, Pruning, Distillation |
| **Coral** | [`configSchemeCoral.json`](../blob/main/ConfigurationModule/ConfigFiles/Schemas/configSchemeCoral.json) | Pruning, Distillation |
| **Fusion 844 AI** | [`configSchemeFusion.json`](../blob/main/ConfigurationModule/ConfigFiles/Schemas/configSchemeFusion.json) | Pruning, Distillation |

> **Note**: The key difference is that **Generic platform** supports **Quantization**, while Coral and Fusion platforms do not, because all the model will be Quantized to execute the Inference on Hardware Accelerators. 


## Configuration File Fields

### 1. **Models Section**

The `models` field is an **array** containing at least **2 model definitions**. 
Every model definition is represented by a dictionary. 

#### Required Fields (Always):
- **`model_name`** (string): Name of the model 
- **`native`** (boolean): Whether the model is native to the framework or custom

These fields are always required. If the model is marked as `native`, the user should provide only the name of the model and the corresponding model definition will be loaded from [models_library.json](../blob/main/ConfigurationModule/ConfigFiles/models_library.json) (The name of each selected model should match a key of the model library). 

If the model is not marked as `native: false` the model is not considered native. 
In this case, the user should provide other fields, as shown below. 

> [!NOTE]
> 
> The custom model should be available on PyTorch

#### Conditional Fields (Required when `native` is `false`):
- **`module`** (string): Python module for model loading form Torchvision. 
  - Recommended: `"torchvision.models"`
- **`weights_path`** (string): File path to model weights trained on the target dataset provided by the user.
  - Example: `"ModelData/Weights/resnet18.pth"`
- **`class_name`** (string): Model class name for instantiation from Torchvision. 
  - Example: `"resnet18"` for ResNet-18
- **`weights_class`** (string): Weights class name from Torchvision.
  - Example: `"ResNet18_Weights.DEFAULT"`
- **`image_size`** (number): Input image size in pixels for the Model
  - Example: `224`
- **`num_classes`** (number): Number of output classes
  - Example: `2` for binary classification, `1000` for ImageNet etc.
- **`task`** (string): Type of task
  - Example: `"classification"`

#### Optional Fields:
- **`device`** (enum): Device for model execution (for future extensions)
  - Allowed values: `"cpu"`, `"gpu"`, `"cuda"`
- **`description`** (string): Human-readable model description 

#### Example:

**Native Model**
```json
{
  "model_name": "resnet18",
  "native": true
}
```

**Custom Model**
```json
{
  "module": "torchvision.models",
  "model_name": "mobilenet_v2",
  "native": false,
  "weights_path": "<your-path-to-mobilenet_v2-pth>",
  "class_name": "mobilenet_v2",
  "weights_class": "MobileNet_V2_Weights.DEFAULT",
  "image_size": 224,
  "num_classes": 2,
  "task": "classification",
  "description": "mobilenet_v2 from torchvision"
}
```

---

### 2. **Optimizations Section**

The `optimizations` field is a **dictionary** containing optimization technique configurations. Every optimization is represented by the key and the specific dictionary for that optimization as value.

*Example*:
```json
"optimizations":{
	"Quantization":{
	  
	},
	"Pruning":{
		
	}, 
	"Distillation": {
	
	}
}
```


#### Available Optimizations by Platform:

**Generic Platform**: Quantization, Pruning, Distillation  
**Coral/Fusion Platforms**: Pruning and Distillation only (all models will be Quantized).

#### **Quantization** (Generic Only)

**Required Fields**:
- **`method`** (string): Quantization method
  - Allowed values: `"QInt8"`, `"QUInt8"`

**Example**:
```json
"Quantization": {
  "method": "QInt8"
}
```

#### **Pruning** (All Platforms)

**Required Fields**:
- **`method`** (string): Pruning algorithm
  - Allowed values: `"Random"`, `"LnStructured"`
- **`amount`** (number): Proportion of weights to prune
  - Range: `(0, 1]` (exclusive minimum 0, inclusive maximum 1)
  - Example: `0.05` means prune 5% of weights
- **`epochs`** (integer): Number of retraining epochs after pruning
  - Range: `> 0`

**Conditional Fields**:
- **`n`** (integer): Required **only when `method` is `"LnStructured"`**
  - Minimum value: `1`
  - Specifies the norm dimension for structured pruning

**Example (Random Pruning)**:
```json
"Pruning": {
  "method": "Random",
  "amount": 0.3,
  "epochs": 5
}
```

**Example (Structured Pruning)**:
```json
"Pruning": {
  "method": "LnStructured",
  "n": 2,
  "amount": 0.05,
  "epochs": 1
}
```

#### **Distillation** (All Platforms)

**Required Fields**:
- **`method`** (boolean): Enable/disable distillation
  - `true` = use distilled models
  - `false` = use original models

**Optional Fields**:
- **`distilled_paths`** (object): Map of model names to distilled weight file paths
  - Key: Model name (string)
  - Value: File path (string)
  
 >[!WARNING]
 >
>It's recommended to not put the field the configuration or at least leave it empty as shown below. The framework will search in [`ModelData/Weights`](../blob/main/ModelData/Weights) folder the matching distilled .pth files that should end with '_distilled.pth' 
  
**Example**: 
```json
"Distillation": {
  "method": true,
  "distilled_paths": {}
}
```

---

### **Dataset Section**

The `dataset` field is an **dictionary** defining the dataset configuration.

#### Required Fields:
- **`data_dir`** (string): Path to the dataset directory
  - Must follow Kaggle standard structure with at least 2 subdirectories
  
- **`batch_size`** (number): Number of samples per batch
  - Example: `1` for single-sample inference, `32` for batch processing

#### Expected Directory Structure:
```
ModelData/Dataset/
└── dataset_name
    ├── test
    │   ├── class1
    │   └── class2
    └── train
        ├── class1
        └── class2
```

**Example**:
```json
"dataset": {
  "data_dir": "ModelData/Dataset/casting_data",
  "batch_size": 1
}
```
>[!WARNING]
>
> The models used should be trained or fine-tuned on the specified dataset.

<br />

---

### **Repetitions**

The `repetitions` field is an **integer** specifying experiment repetitions. Specifies the number of times to repeat each (Model, Optimization) combination for statistical significance.

- **Type**: Integer
- **Range**: `> 1` (exclusive minimum)

**Example**:
```json
"repetitions": 30
```

---

### **Auto-Generated Fields** (Added by Framework)

These fields are automatically added during configuration validation:

#### **`platform`** (string)
- Hardware platform name
- Values: `"generic"`, `"coral"`, `"fusion_844_ai"`

#### **`arch`** (string)
- CPU architecture where **framework is executed**
- Automatically detected using `platform.uname().machine`
- Example: `"x86_64"`, `"aarch64"`

---


>[!NOTE]
>To learn more about Framework extensibility check [[Extend MargisBench]] page.

## Supporting Configuration Files

### 1. **`models_library.json`**

Registry of available native models.
```json
{
  "resnet18": {
    "module": "torchvision.models",
    "model_name": "resnet18",
    "native": true,
    "weights_path": "ModelData/Weights/resnet18.pth",
    "device": "cpu",
    "class_name": "resnet18",
    "weights_class": "ResNet18_Weights.DEFAULT",
    "image_size": 224,
    "num_classes": 2,
    "task": "classification",
    "description": "resnet18 from torchvision"
  }
}
```

### 2. **`optimizations_library.json`**
Defines available optimization methods per optimization type.

```json
{
  "Quantization": ["QInt8", "QUInt8"],
  "Pruning": ["Random", "LnStructured"],
  "Distillation": [true, false]
}
```

### 3. **`supported_optimizations.json`**
Maps platforms to their supported optimization techniques. 

> [!IMPORTANT]
> 
> **DO NOT CHANGE THIS FILE AT LEAST AT LEAST YOU DON'T WANT TO ADD ANOTHER PLATFORM**

```json
{
  "generic": ["Quantization", "Pruning", "Distillation"],
  "coral": ["Pruning", "Distillation"],
  "fusion_844_ai": ["Pruning", "Distillation"]
}
```

### 4. **`supported_devices_library.json`**
Lists all supported hardware platforms

> [!IMPORTANT]
> 
> **DO NOT CHANGE THIS FILE AT LEAST AT LEAST YOU DON'T WANT TO ADD ANOTHER PLATFORM**

```json
{
  "devices": ["generic", "coral", "fusion_844_ai"]
}
```

### 5. **`configHistory.json`**
Stores historical configurations with SHA-512 + platform hash identifiers
Every field is an object with hash keys mapping to complete configurations. 

```json
{
  "d929f85cc9d0_generic": {
    "models": [...],
    "optimizations": {...},
    "dataset": {...},
    "repetitions": 30
  }
}
```



## Validation Logic

The configuration validation process follows these steps:

### 1. **Schema Validation**
- JSON Schema validation using `jsonschema` library
- Platform-specific schema loaded based on target platform
- Ensures structural correctness and type compliance

### 2. **Model Validation**
- Checks if native models exist in `models_library.json` (if `native: true`)
- Verifies weight files exist at specified paths
- Removes unavailable models from configuration

### 3. **Optimization Validation**
- Validates optimization methods against `optimizations_library.json`
- Checks platform compatibility using `supported_optimizations.json`
- For Quantization: Verifies architecture compatibility

### 4. **Dataset Validation**
- Confirms dataset directory exists
- Verifies minimum 2 subdirectories in `test` folder
- Ensures Kaggle-standard structure

---

## Complete Configuration Examples

**Configuration Eligible for *Generic* platform** 
```json
{
        "models": [
            {
                "model_name": "resnet18",
                "native": true
            },
            {
                "module": "torchvision.models",
                "model_name": "mobilenet_v2",
                "native": false,
                "weights_path": "ModelData/Weights/mobilenet_v2.pth",
                "device": "cpu",
                "class_name": "mobilenet_v2",
                "weights_class": "MobileNet_V2_Weights.DEFAULT", 
                "image_size": 224, 
                "num_classes": 2,
                "task": "classification",
                "description": "Mobilenet V2 from torchvision"
            }, 
            {
                "model_name": "efficientnet_b0",
                "native": true
            },  
            {
                "module": "torchvision.models",
                "model_name": "mnasnet1_0",
                "native": false,
                "weights_path": "ModelData/Weights/mnasnet1_0.pth",
                "device": "cpu",
                "class_name": "mnasnet1_0",
                "weights_class": "MNASNet1_0_Weights.DEFAULT",
                "image_size": 224,
                "num_classes": 2,
                "task": "classification",
                "description": "mnasnet_v2 from torchvision"
            }
        ],
        "optimizations": {
            "Quantization": {
                 "method": "QInt8"
            }, 
            "Pruning": {
                "method": "LnStructured",
                "n": 1, 
                "amount": 0.05,
                "epochs": 1
            },
            "Distillation":{
                "method": true,
                "distilled_paths": {}
            }
        },
        "dataset": {
            "data_dir": "ModelData/Dataset/casting_data",
            "batch_size": 1
        },
        "repetitions": 30
 }
```

**Configuration Eligible for *All* the platforms** 
```json
{
        "models": [
            {
                "model_name": "resnet18",
                "native": true
            },
            {
                "module": "torchvision.models",
                "model_name": "mobilenet_v2",
                "native": false,
                "weights_path": "ModelData/Weights/mobilenet_v2.pth",
                "device": "cpu",
                "class_name": "mobilenet_v2",
                "weights_class": "MobileNet_V2_Weights.DEFAULT", 
                "image_size": 224, 
                "num_classes": 2,
                "task": "classification",
                "description": "Mobilenet V2 from torchvision"
            }, 
            {
                "model_name": "efficientnet_b0",
                "native": true
            },  
            {
                "module": "torchvision.models",
                "model_name": "mnasnet1_0",
                "native": false,
                "weights_path": "ModelData/Weights/mnasnet1_0.pth",
                "device": "cpu",
                "class_name": "mnasnet1_0",
                "weights_class": "MNASNet1_0_Weights.DEFAULT",
                "image_size": 224,
                "num_classes": 2,
                "task": "classification",
                "description": "mnasnet_v2 from torchvision"
            }
        ],
        "optimizations": {
            "Pruning": {
                "method": "LnStructured",
                "n": 1, 
                "amount": 0.05,
                "epochs": 1
            },
            "Distillation":{
                "method": true,
                "distilled_paths": {}
            }
        },
        "dataset": {
            "data_dir": "ModelData/Dataset/casting_data",
            "batch_size": 1
        },
        "repetitions": 30
 }
```


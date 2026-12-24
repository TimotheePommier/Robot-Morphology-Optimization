# Robot Morphology Optimization

## Description

This project uses the **D’Kitty robot morphology dataset**, which contains approximately 25,000 simulated robot designs, each represented by physical characteristics and an associated locomotion performance score.

The objective is to investigate how machine learning can be used to predict robot performance and identify potentially better robot morphologies without having to simulate every new design.

The project is divided into three main stages:

1. **Performance prediction:** Train supervised machine learning models using the D’Kitty dataset to learn the relationship between robot morphology (body dimensions, leg configurations, and other design parameters) and locomotion performance.

2. **Morphology optimization:** Use the trained predictive model as a surrogate to explore new robot configurations and identify designs with higher predicted performance than those in the original dataset.

3. **Reliability assessment:** Evaluate whether the optimized designs are trustworthy. Since the predictive model is trained on a finite dataset, it may produce overly optimistic predictions for unfamiliar designs. Investigate uncertainty estimation and out-of-distribution detection to assess this risk.

## Dataset

The project uses the D’Kitty morphology dataset from [Design-Bench](https://github.com/brandontrabucco/design-bench).

The dataset contains:

- **25,009 robot designs**
- **56 input parameters** describing each robot morphology
- One locomotion performance score per design (`average_return`)

The dataset files were retrieved from the [Hugging Face Design-Bench data repository](https://huggingface.co/datasets/beckhamc/design_bench_data), because the original Google Cloud Storage download source was unavailable.

## How to Replicate

### 1. Requirements

- Windows 10/11
- Python 3.10.11
- PowerShell
- Internet connection

### 2. Create the environment

Clone or copy the project and navigate to its directory:

```powershell
cd "C:\ML\Final Project"
```

Create and activate a virtual environment:

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Upgrade pip and install Design-Bench:

```powershell
python -m pip install --upgrade pip
python -m pip install design-bench==2.0.20
```

Install the compatible NumPy version:

```powershell
python -m pip install numpy==1.23.5
```

### 3. Apply the Design-Bench compatibility workaround

The original Design-Bench installation attempts to initialize molecular feature extractors that are not required for this project. Their initialization also relies on an unavailable download resource.

To avoid this issue, modify:

` .venv\Lib\site-packages\design_bench\__init__.py `

Remove:
- The import of `MorganFingerprintFeatures`.
- The six `feature_extractor=MorganFingerprintFeatures(...)` initialization arguments in the molecular dataset registrations.

This workaround does not remove the molecular dataset registrations; it only skips their unnecessary feature extractor initialization.

### 4. Download the D’Kitty dataset

Create the expected dataset directory:

```powershell
New-Item -ItemType Directory -Force -Path ".venv\Lib\site-packages\design_bench_data\dkitty_morphology"
```

Download the robot designs (`X`):

```powershell
Invoke-WebRequest "https://huggingface.co/datasets/beckhamc/design_bench_data/resolve/main/dkitty_morphology/dkitty_morphology-x-0.npy" -OutFile ".venv\Lib\site-packages\design_bench_data\dkitty_morphology\dkitty_morphology-x-0.npy" -UseBasicParsing
```

Download the performance scores (`y`):

```powershell
Invoke-WebRequest "https://huggingface.co/datasets/beckhamc/design_bench_data/resolve/main/dkitty_morphology/dkitty_morphology-y-0.npy" -OutFile ".venv\Lib\site-packages\design_bench_data\dkitty_morphology\dkitty_morphology-y-0.npy" -UseBasicParsing
```

### 5. Verify the installation

Run:

```powershell
python -c "from design_bench.datasets.continuous.dkitty_morphology_dataset import DKittyMorphologyDataset; dataset = DKittyMorphologyDataset(max_percentile=100.0, min_percentile=0.0); print('Dataset loaded successfully'); print('Number of samples:', dataset.dataset_size); print('Input shape:', dataset.input_shape); print('Input size:', dataset.input_size)"
```

Expected output:

```text
Dataset loaded successfully
Number of samples: 25009
Input shape: (56,)
Input size: 56
```

If these values are displayed, the environment and dataset have been successfully initialized.

## Project Structure

```text
Final Project/
│
├── robot.ipynb
├── README.md
│
└── .venv/
    └── ...
```

The `.venv` directory contains the local Python environment, installed packages, and downloaded dataset files.
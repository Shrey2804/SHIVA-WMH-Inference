# SHIVA White Matter Hyperintensity (WMH) Inference

This repository contains two Jupyter notebooks for preparing brain MRI inputs and running SHIVA-WMH inference.

## Repository contents

- `notebooks/preprocess-for-inference.ipynb` — prepares T1-weighted and FLAIR MRI volumes. The notebook follows the SHiVAi-style preprocessing steps documented in the notebook: image conforming, brain-mask generation, cropping, FLAIR-to-T1 registration, and intensity normalisation.
- `notebooks/shiva-wmh-inference.ipynb` — runs the SHIVA-WMH prediction workflow, inspects probability maps, visualises selected slices, and includes comparison steps for a subject with ground-truth labels.

## Requirements

The preprocessing notebook installs/uses ANTs, ANTsPyNet, NiBabel, SciPy, scikit-image, NumPy, and Matplotlib. The inference notebook uses NiBabel, NumPy, and Matplotlib, and invokes the external SHIVA_WMH prediction code.

Install the Python dependencies with:

```bash
pip install -r requirements.txt
```

The notebooks were authored for a Kaggle-style environment and contain `/kaggle/input` and `/kaggle/working` paths. Update those paths to match your dataset and runtime before execution.

## External resources required

The inference notebook clones the external [SHIVA_WMH repository](https://github.com/pboutinaud/SHIVA_WMH). It also expects the required model directories/checkpoints and input MRI files to be available in the runtime. Those external model files and MRI datasets are not included here.

## Running the notebooks

1. Open the notebooks in Jupyter or Kaggle.
2. Provide the required T1 and FLAIR MRI files.
3. Run `preprocess-for-inference.ipynb` when preprocessing is required.
4. Configure the input paths and model locations in `shiva-wmh-inference.ipynb`.
5. Run the inference and review the generated probability maps and visualisations.

## Data and privacy

This repository contains notebooks only. Do not commit patient-identifiable information, raw MRI scans, ground-truth labels, model weights, credentials, or other restricted data. Confirm that you have permission to publish any data or derived outputs before adding them to this public repository.

## Disclaimer

This repository is provided for research and educational use. It is not a medical device and its outputs should not be used as a standalone basis for clinical diagnosis or treatment.

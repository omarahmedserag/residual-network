# Residual Network

Two TensorFlow/Keras machine-learning experiments exploring diabetes classification and diabetic retinopathy image detection.

## Repository structure

```text
.
├── notebooks/
│   ├── diabetes_prediction.ipynb
│   └── retinopathy_detection.ipynb
├── requirements.txt
└── README.md
```

## Notebooks

- **[Diabetes prediction](notebooks/diabetes_prediction.ipynb)** loads a diabetes CSV dataset, prepares scaled feature vectors, trains a small 1D CNN, and reports test accuracy and classification metrics.
- **[Retinopathy detection](notebooks/retinopathy_detection.ipynb)** is a Colab-oriented workflow for mounting Google Drive, preprocessing retinal images, and training/evaluating an image classifier.

## Setup

The notebooks can run in Google Colab or in a local Jupyter environment.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter notebook
```

For the retinopathy workflow, place the dataset under Google Drive in a `retinopathy-dataset` directory or update `dataset_path` in the notebook to match a local dataset path.

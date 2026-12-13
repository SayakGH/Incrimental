# Incrimental

A hands-on machine learning, deep learning, and natural language processing workspace built with Python notebooks. The project contains experiments for classification, customer churn, sentiment analysis, image classification, time-series forecasting, retrieval, and text-to-speech workflows.

## What is included

- **Machine learning:** churn prediction experiments covering baselines, candidate models, feature engineering, hyperparameter tuning, and evaluation.
- **Deep learning:** ANN and CNN image classifiers, VGG16 transfer learning, and an LSTM demand-forecasting experiment.
- **NLP:** TF-IDF and logistic-regression sentiment classification, transformer-based experiments, semantic retrieval, and generative-AI examples.
- **Supporting assets:** sample tabular data, PDFs, image data, saved model artifacts, and generated notebook outputs.

## Project structure

```text
.
├── data/                  # Datasets and reference documents
│   └── sales/             # Train/test sales data
├── models/                # Locally generated trained models and preprocessors
├── notebooks/
│   ├── ML/                # Classical ML experiments
│   ├── DL/                # Deep learning and multimodal experiments
│   └── NLP/               # NLP experiments
├── pyproject.toml         # Project metadata and dependencies
├── uv.lock                # Locked dependency versions
└── .gitignore
```

## Requirements

- Python 3.11 or newer
- [`uv`](https://docs.astral.sh/uv/)
- A working Jupyter environment
- Optional: GPU support for TensorFlow or PyTorch workloads
- Optional: API credentials for notebooks that use external generative-AI services

## Setup

From the project root:

```bash
uv sync
source .venv/bin/activate
uv run jupyter lab
```

Then open a notebook under `notebooks/`. Run notebooks from the project root so relative paths such as `data/...` and `models/...` resolve correctly.

## Suggested notebook order

For the churn experiments, use the numbered notebooks in `notebooks/ML/`:

1. `01_baseline.ipynb`
2. `02_candidate_models.ipynb`
3. `03_hyperparameter_tuning .ipynb`
4. `04_feature_engineering.ipynb`
5. `05_test_all_models.ipynb`

The deep-learning and NLP notebooks are independent explorations and can be run according to the dataset or technique being studied.

## Data and artifacts

The repository currently contains local datasets, saved model binaries, images, audio/video files, and notebook outputs. Generated and machine-specific content is excluded by `.gitignore`; keep large or sensitive assets out of version control unless they are intentionally being distributed with the project.

The `.env` file is ignored. Add any required API keys locally and never commit them. If configuration becomes necessary, document variable names in a safe `.env.example` file.

## Notes

- Some notebooks download datasets or pretrained models when executed.
- Notebook outputs may depend on local hardware, package versions, and external services.
- There is currently no standalone application entry point or automated test suite; the notebooks are the primary executable artifacts.

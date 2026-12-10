# 🚆 Indian Railways Delay Prediction

**A Machine Learning-Based Train Delay Prediction System**

## 📌 Overview

IndianRailways-DelayPrediction is a machine learning project focused on predicting train delays across the Indian Railways network using historical running data and engineered features.

The project explores how historical train movements, operational patterns, and relevant contextual information can be used to understand and predict railway delays. It combines data processing, feature engineering, and machine learning techniques to build a predictive pipeline.

## 🎯 Project Objectives

- Analyze historical Indian Railways running data.
- Identify patterns and factors associated with train delays.
- Perform data preprocessing and feature engineering.
- Develop machine learning models for delay prediction.
- Explore the impact of network-wide operational history on prediction performance.

## ✨ Key Components

- **Data Ingestion:** Processes and prepares railway-related datasets.
- **Feature Engineering:** Extracts meaningful features from historical and operational data.
- **Weather Data Processing:** Includes weather-related data retrieval and processing.
- **Model Training:** Supports machine learning model development and experimentation.
- **Prediction Pipeline:** Provides scripts for generating delay predictions.
- **Model Evaluation:** Includes baseline modelling and experimentation workflows.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, Polars, NumPy, PyArrow |
| Machine Learning | Scikit-learn, LightGBM |
| Deep Learning | PyTorch |
| Hyperparameter Optimization | Optuna |
| Data Integration | Hugging Face Hub |
| Environment & Dependency Management | uv |

## 📁 Project Structure

```text
IndianRailways-DelayPrediction/
│
├── scripts/              # Execution and pipeline scripts
│
├── src/
│   ├── ingest.py         # Data ingestion
│   ├── features.py       # Feature engineering
│   ├── train.py          # Model training
│   ├── predict.py        # Delay prediction
│   ├── model.py          # Model-related functionality
│   ├── fetch_weather.py  # Weather data processing
│   └── lgbm_baseline.py  # LightGBM baseline
│
├── pyproject.toml        # Project configuration and dependencies
├── uv.lock               # Dependency lock file
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.12
- uv package manager

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/ritika913/IndianRailways-DelayPrediction.git
```

**2. Navigate to the project directory**

```bash
cd IndianRailways-DelayPrediction
```

**3. Install dependencies**

```bash
uv sync
```

**4. Explore the project scripts**

The `scripts/` directory contains execution scripts for different stages of the workflow, while the `src/` directory contains the core data processing and machine learning modules.

Refer to the individual scripts for their execution requirements and configuration.

## 🧠 Machine Learning Approach

The project uses a data-driven approach to train predictive models using historical railway running information.

The workflow includes:

1. Data collection and ingestion.
2. Data cleaning and preprocessing.
3. Feature extraction and engineering.
4. Model training and experimentation.
5. Prediction and evaluation.

LightGBM and Scikit-learn are included in the machine learning stack, with PyTorch and Optuna supporting further experimentation.

## 🎓 Learning Outcomes

Through this project, the key areas explored include:

- Practical machine learning pipeline development.
- Working with structured and large-scale datasets.
- Feature engineering and data preprocessing.
- Predictive modelling and experimentation.
- Python-based data science workflows.

## 👩‍💻 Author

**Ritika Rajak**

GitHub: [@ritika913](https://github.com/ritika913)

---

*Building data-driven solutions for smarter railway operations.*

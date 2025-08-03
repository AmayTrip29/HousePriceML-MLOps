# HousePriceML-MLOps

An end-to-end **House Price Prediction** machine learning system built to reflect a real-world ML pipeline — from raw data to production-ready deployment. This project features structured EDA, engineered features, and robust experiment tracking using **Scikit-learn**, **ZenML**, and **MLflow**.

Designed with modular code, defensive design patterns, and full MLOps integration, it serves as a strong showcase of real-world ML and deployment readiness.

---

## 📦 Features

* 🧪 **Exploratory Data Analysis (EDA)**
  Insightful visualizations and correlations to drive informed feature decisions.

* 🔧 **Feature Engineering**
  Carefully crafted features with proper handling of nulls, outliers, and skewness.

* 🧠 **Model Training & Evaluation**
  Reproducible model pipelines with clean separation of logic and scalable architecture.

* 🔬 **MLflow Experiment Tracking**
  Integrated experiment logging for model comparison and analysis.

* 🚀 **ZenML-Powered Deployment**
  Custom stack with MLflow components for seamless local deployment and testing.

---

## ⚙️ Tech Stack

* **Python 3.10+**
* **Scikit-learn**
* **ZenML**
* **MLflow**
* **Pandas / NumPy / Seaborn / Matplotlib**
* **Joblib**
* **YAML / JSON**

---

## 🛠️ Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/AmayTrip29/HousePriceML-MLOps.git
cd HousePriceML-MLOps
```

### Step 2: Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate      # macOS/Linux
venv\Scripts\activate         # Windows
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔌 ZenML Setup

Install ZenML and required integrations:

```bash
pip install zenml
zenml integration install mlflow -y
```

Register and configure the stack:

```bash
zenml experiment-tracker register mlflow_tracker --flavor=mlflow
zenml model-deployer register mlflow --flavor=mlflow
zenml stack register local-mlflow-stack -a default -o default -d mlflow -e mlflow_tracker --set
```

---

## 🚀 Run the Pipeline

```bash
python run_deployment.py
```

This executes the full ML pipeline — including data processing, model training, evaluation, and logging.

### View Experiment Results

Open the MLflow dashboard:

```
http://127.0.0.1:5000
```

---

## 📁 Project Structure

```
.
├── pipelines/              # ZenML pipelines
├── steps/                  # Feature engineering & model training steps
├── config/                 # YAML configuration files
├── utils/                  # Custom utility functions
├── data/                   # Input data & generated artifacts
├── run_deployment.py       # Main script to run pipeline
├── requirements.txt
└── README.md
```

---

## 👤 Author

Developed by **Amay Tripathi**
GitHub: [@AmayTrip29](https://github.com/AmayTrip29)

---

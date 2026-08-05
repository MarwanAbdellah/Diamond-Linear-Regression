# 💎 Diamond-Linear-Regression - Diamond Price Prediction

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Linear%20Regression-F7931E.svg)](https://scikit-learn.org/)
[![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458.svg)](https://pandas.pydata.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Diamond-Linear-Regression** is a Jupyter notebook project that predicts diamond prices using a **Linear Regression** model. It walks through exploratory data analysis, outlier detection and removal, categorical encoding, feature scaling, model training, and evaluation against the classic Diamonds dataset.

---

## ✨ Key Features

### 🎯 1. Price Prediction with Linear Regression
- Trains a `LinearRegression` model from scikit-learn on the Diamonds dataset.
- Predicts the `price` target from features such as carat, cut, color, clarity, and dimensions (x, y, z).

### ⚡ 2. Exploratory Data Analysis
- Visualizes feature relationships with Seaborn pairplots colored by cut.
- Uses violin plots to explore how price varies across categorical features.

### 🔍 3. Outlier Detection & Removal
- Detects outliers across all numerical features using the **Interquartile Range (IQR)** method.
- Removes outliers and drops duplicate rows to ensure data integrity.

### 📊 4. Feature Engineering & Scaling
- Encodes ordinal categorical features (`cut`, `color`, `clarity`) with `LabelEncoder`.
- Applies `StandardScaler` to normalize features and an 80/20 train-test split with a fixed seed.

### 🧪 5. Model Evaluation
- Evaluates performance using **R²**, **MAE**, **MSE**, and **RMSE** metrics.
- Compares a full-feature model against a reduced-feature model to analyze the impact of low-correlation features.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[diamonds.csv] --> B[EDA & Visualization]
    B --> C[Outlier Detection & Removal]
    C --> D[Label Encoding of Categorical Features]
    D --> E[StandardScaler + Train/Test Split]
    E --> F[Linear Regression Model]
    F --> G[Evaluation - R2, MAE, MSE, RMSE]
    G --> H[Save Model with joblib]
```

---

## 🛠️ Technology Stack

### Backend / Core
- **Machine Learning**: scikit-learn (`LinearRegression`, `StandardScaler`, `LabelEncoder`)
- **Programming Language**: Python

### Data & Processing
- **Data Handling**: pandas, numpy
- **Model Persistence**: joblib

### Visualization
- **Libraries**: matplotlib, seaborn, plotly

---

## 🚀 Getting Started

### Prerequisites
- **Python**: 3.x
- **Dataset**: Diamonds dataset (available on Kaggle)

### 1. Repository Setup
```bash
git clone https://github.com/MarwanAbdellah/Diamond-Linear-Regression.git
cd Diamond-Linear-Regression
```

### 2. Install Dependencies
```bash
pip install numpy pandas matplotlib seaborn scikit-learn plotly
```

### 3. Run the Notebook
```bash
jupyter notebook diamond-linear-regression.ipynb
```

Execute the notebook cells sequentially to perform data loading, EDA, preprocessing, model training, and evaluation.

---

## 🧪 Testing & Verification

There are no automated tests in this repository. To verify the pipeline:

- Confirm the model achieves an **R² of 0.89 (89%)** on the full-feature model, explaining most of the variance in price.
- Review the MAE, MSE, and RMSE metrics printed after each model training run.
- The reduced-feature experiment shows the effect of dropping low-correlation features on model performance.

---

## 📁 Project Structure

```text
Diamond-Linear-Regression/
├── diamond-linear-regression.ipynb    # Full EDA → preprocessing → modeling pipeline
└── README.md
```

---

## 👤 Author

**Marwan Abdellah**
- **GitHub**: [@MarwanAbdellah](https://github.com/MarwanAbdellah)
- **LinkedIn**: [Marwan Abdellah](https://www.linkedin.com/in/marwan-abdellah/)

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

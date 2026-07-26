
# Heart Disease Prediction using Support Vector Machine (SVM)

## Overview

This project demonstrates the complete workflow of building a machine learning model to predict heart disease using the Support Vector Machine (SVM) algorithm with Scikit-learn.

The notebook includes data exploration, preprocessing, model training, and evaluation.

---

## Dataset

The project uses the Heart Disease dataset containing 303 patient records and 13 input features.

### Features

- age
- sex
- cp
- trtbps
- chol
- fbs
- restecg
- thalachh
- exng
- oldpeak
- slp
- caa
- thall

Target:

- output
    - 0 → No Heart Disease
    - 1 → Heart Disease

---

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

- Dataset information
- Statistical summary
- Class distribution
- Histograms
- Boxplots
- Correlation Heatmap
- Pairplot

### 2. Data Preprocessing

- Train/Test Split
- Feature Scaling using StandardScaler

### 3. Model Training

Support Vector Machine (SVC)

Kernel used:

```python
SVC(kernel="rbf")
```

Pipeline implementation is also included.

### 4. Model Evaluation

- Accuracy Score
- Confusion Matrix
- Classification Report

---

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Installation

Clone the repository

```bash
git clone https://github.com/Erfanuu4/Heart-Disease-SVM.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook

```bash
jupyter notebook
```

---

## Project Structure

```
Heart-Disease-SVM/
│
├── data/
│   └── heart.csv
│
├── heart svm.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Results

The notebook evaluates the trained SVM classifier using:

- Accuracy
- Confusion Matrix
- Classification Report

The workflow follows standard machine learning practices, including proper train-test splitting and feature standardization before model training.

---

## License

This project is licensed under the MIT License.

# 🩺 Diabetes Prediction Model

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-yellowgreen?logo=scikit-learn&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A machine learning project that predicts the likelihood of diabetes in patients based on diagnostic health measurements. Built using the **Pima Indians Diabetes Dataset**, this model applies supervised learning techniques to assist in early-stage diabetes detection.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Results](#results)
- [Disclaimer](#disclaimer)
- [Author](#author)

---

## Overview

Diabetes is one of the most prevalent chronic diseases globally, and early detection can significantly improve patient outcomes. This project builds a binary classification model to predict whether a patient is diabetic (`1`) or non-diabetic (`0`) based on a set of clinical features.

The workflow covers the full machine learning pipeline — from data exploration and preprocessing to model training, evaluation, and interpretation.

---

## Dataset

The project uses the **Pima Indians Diabetes Dataset**, a widely-used benchmark dataset in medical machine learning research.

| Property       | Details                                      |
|----------------|----------------------------------------------|
| Source         | National Institute of Diabetes and Digestive and Kidney Diseases |
| File           | `diabetes.csv`                               |
| Samples        | 768 patients                                 |
| Features       | 8 diagnostic measurements                   |
| Target         | `Outcome` — `1` (Diabetic) / `0` (Non-Diabetic) |

### Feature Description

| Feature                    | Description                                              |
|----------------------------|----------------------------------------------------------|
| `Pregnancies`              | Number of times pregnant                                 |
| `Glucose`                  | Plasma glucose concentration (2-hour oral glucose test) |
| `BloodPressure`            | Diastolic blood pressure (mm Hg)                        |
| `SkinThickness`            | Triceps skin fold thickness (mm)                        |
| `Insulin`                  | 2-Hour serum insulin (mu U/ml)                          |
| `BMI`                      | Body mass index (weight in kg / height in m²)           |
| `DiabetesPedigreeFunction` | Diabetes pedigree function (genetic risk score)         |
| `Age`                      | Age in years                                             |

---

## Project Structure

```
Diabetes_Prediction_Model/
│
├── Diabetes_Prediction_model.ipynb   # Main Jupyter Notebook (EDA + Modeling)
├── diabetes.csv                      # Dataset
└── README.md                         # Project documentation
```

---

## Methodology

The notebook follows a structured machine learning pipeline:

1. **Exploratory Data Analysis (EDA)**
   - Distribution plots for all features
   - Correlation heatmap
   - Class balance check

2. **Data Preprocessing**
   - Handling zero/missing values in medical features
   - Feature scaling using `StandardScaler`
   - Train-test split

3. **Model Training**
   - Supervised classification model(s) trained on the processed data

4. **Evaluation**
   - Accuracy Score
   - Confusion Matrix
   - Classification Report (Precision, Recall, F1-Score)

---

## Technologies Used

- **Python 3.8+**
- **Jupyter Notebook**
- **pandas** — Data manipulation
- **NumPy** — Numerical operations
- **Matplotlib / Seaborn** — Data visualization
- **scikit-learn** — Machine learning (preprocessing, modeling, evaluation)

---

## Getting Started

### Prerequisites

Ensure you have Python 3.8+ and the following packages installed:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Running the Project

1. Clone the repository:

```bash
git clone https://github.com/AliRaza-Dev678/Diabetes_Prediction_Model.git
cd Diabetes_Prediction_Model
```

2. Launch Jupyter Notebook:

```bash
jupyter notebook
```

3. Open `Diabetes_Prediction_model.ipynb` and run all cells sequentially.

---

## Results

The model was evaluated on a held-out test set. Below is a summary of performance:

| Metric    | Score       |
|-----------|-------------|
| Accuracy  | ~77–80%     |
| Precision | Varies by class |
| Recall    | Varies by class |

> Exact metrics are available in the notebook output.

---

## Disclaimer

> ⚠️ This project is intended **for educational and research purposes only**. The predictions made by this model should **not** be used as a substitute for professional medical diagnosis, advice, or treatment. Always consult a qualified healthcare professional for medical concerns.

---

## Author

**Ali Raza**
GitHub: [@AliRaza-Dev678](https://github.com/AliRaza-Dev678)

---

> If you found this project useful, feel free to ⭐ star the repository!

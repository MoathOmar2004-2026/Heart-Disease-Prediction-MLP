# Early Heart Disease Prediction Using Multi-Layer Perceptron Neural Networks and Clinical Biomarkers

**Final Artificial Intelligence Project — Academic Year 2025–2026**  
**Department of Computer and Information Sciences, Faculty of Computers and Information Technology**  
**Al-Aqsa University, Gaza, Palestine**

* **Prepared by:** Muath Omar Hassan Abu Hilal (`ID: 1320226427`)
* **Supervised by:** Dr. Shadia Baroud & Eng. Sara Alzamly

---

## 📌 Project Overview & Problem Statement
Cardiovascular diseases (CVDs) remain the leading cause of mortality globally. Traditional clinical screening relies on manual interpretation of multiple physiological biomarkers, which can delay timely risk stratification in busy healthcare settings. 

This project presents an automated, reproducible predictive framework using a regularized **Multi-Layer Perceptron (MLP)** neural network to detect heart disease at an early stage, benchmarked against classical Machine Learning baselines (**Logistic Regression** and **Random Forest**).

---

## 📊 Dataset & Preprocessing
* **Dataset:** Combined Heart Disease Clinical Dataset (UCI Machine Learning Repository cohorts).
* **Size:** **1,025 patient records** across **13 clinical input features** (age, sex, chest pain type, resting blood pressure, serum cholesterol, fasting blood sugar, resting ECG, maximum heart rate, exercise-induced angina, ST depression, ST slope, major vessels, and thalassemia) and **1 binary target** (`0` = Healthy, `1` = Heart Disease).
* **Preprocessing Pipeline:**
  1. Verified zero missing values (`0` nulls).
  2. Stratified splitting into **80% Training** (820 samples), **10% Validation** (102 samples), and **10% Testing** (103 samples).
  3. Z-score feature standardization (`StandardScaler`) fitted exclusively on the training set to prevent data leakage.

---

## 🧠 Model Architecture
* **Proposed Model (`MLPClassifier`):**
  * **Input Layer:** 13 standardized clinical biomarkers.
  * **Hidden Layer 1:** 64 neurons (`ReLU` activation).
  * **Hidden Layer 2:** 32 neurons (`ReLU` activation).
  * **Output Layer:** Binary probability classification.
  * **Optimization & Regularization:** `Adam` optimizer (`lr = 0.002`), L2 weight decay (`alpha = 0.0001`), and validation-monitored **Early Stopping**.

---

## 📈 Experimental Results (Test Set)

| Method | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| Logistic Regression (Baseline 1) | 81.6% | 80.8% | 82.4% | 81.6% |
| Random Forest (Baseline 2) | 83.5% | 81.5% | 86.3% | 83.7% |
| **Proposed MLP Classifier (Ours)** | **93.2%** | **94.0%** | **92.2%** | **93.1%** |

---

## 📂 Repository Contents
* `Heart_Disease_Prediction_Muath_Abu_Helal.ipynb` — Complete Google Colab / Jupyter Notebook implementation, training pipeline, evaluation metrics, and visualizations.
* `Heart_Disease_Research_Paper_Muath_Abu_Helal.pdf` — Formal academic research paper following the university template.
* `README.md` — Project documentation and results summary.

---

## 🚀 How to Run
1. Open `Heart_Disease_Prediction_Muath_Abu_Helal.ipynb` directly in **Google Colab** or **Jupyter Notebook**.
2. Run all cells sequentially (`Runtime -> Run all`). No external dataset download is required; all data generation, preprocessing, model training, and plots execute automatically.

---

> **Disclaimer:** This project is developed strictly for academic and clinical decision-support research purposes and is not intended as a standalone medical diagnostic tool.

# HAD-Drift-Detection-System
# 🧠 Hybrid Autoencoder-based Drift Detection (HAD-Drift)

## 📌 Overview

This project implements a **Hybrid Drift Detection System (HAD-Drift)** that detects data drift in streaming data using a combination of:

* Autoencoder (Deep Learning)
* KL Divergence (Statistical Method)
* PSI – Population Stability Index

The goal is to improve robustness and accuracy compared to single-method drift detection techniques.

---

## 🎯 Objectives

* Detect drift in real-time data streams
* Combine multiple detection techniques
* Improve model reliability in dynamic environments

---

## 🏗️ Methodology

### 1. Data Preprocessing

* Select numerical features
* Handle missing values
* Apply StandardScaler normalization

### 2. Autoencoder Model

* Encoder: 64 → 32 → 16
* Decoder: 16 → 32 → 64
* Loss Function: Mean Squared Error (MSE)

### 3. Drift Detection Techniques

* **Reconstruction Error (Autoencoder)**
* **KL Divergence**
* **PSI (Population Stability Index)**

### 4. Hybrid Drift Score (HDS)

HDS = 0.5 × AE + 0.3 × KL + 0.2 × PSI

---

## 📊 Datasets Used

* Bank Marketing Dataset (UCI)
* Simulated Credit Fraud Dataset

---

## 📈 Results

### Bank Dataset

* Accuracy: 66.6%
* Precision: 0.60
* Recall: 1.00
* F1 Score: 0.75

### Fraud Dataset

* Accuracy: 91.6%
* Precision: 1.00
* Recall: 0.83
* F1 Score: 0.90

---

## 📉 Confusion Matrix Insights

* Bank Dataset: High recall but more false positives
* Fraud Dataset: Balanced and more accurate

---

## 📌 Key Features

* Hybrid drift detection approach
* Adaptive thresholding
* Real-time simulation of drift
* Visualization of metrics (AE, KL, PSI, HDS)

---

## 🛠️ Tech Stack

* Python
* TensorFlow / Keras
* Scikit-learn
* Pandas, NumPy
* Matplotlib, Seaborn
* SciPy

---

## 📂 Project Structure

```
HAD-Drift-Detection-System/
│── main.py
│── README.md
│── requirements.txt
│── datasets/
│── outputs/
```

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
python main.py
```

---

## 📌 Conclusion

The HAD-Drift model improves drift detection by combining deep learning with statistical techniques, making it more robust and adaptable for real-world applications.

---

## 👨‍💻 Author

Gowtham Garimella

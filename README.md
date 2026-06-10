# Credit Card Fraud Detection System

## Overview

This project is a Machine Learning-based Credit Card Fraud Detection System developed using Python, Scikit-learn, and Streamlit. The application predicts whether a credit card transaction is legitimate or fraudulent based on transaction features.

The model uses Logistic Regression for binary classification and provides an interactive web interface where users can enter transaction details and receive instant predictions.

---

## Features

* Detects fraudulent credit card transactions.
* Interactive web application built with Streamlit.
* Logistic Regression classification model.
* Data preprocessing and class balancing using undersampling.
* Real-time prediction system.
* Simple and user-friendly interface.

---

## Technologies Used

* Python
* Streamlit
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

## Dataset

The project uses the Credit Card Fraud Detection Dataset.

Dataset Features:

* V1 to V28 (anonymized transaction features)
* Time
* Amount
* Class

Target Variable:

* 0 → Legitimate Transaction
* 1 → Fraudulent Transaction

---

## Machine Learning Workflow

### 1. Data Loading

The dataset is loaded using Pandas.

### 2. Data Balancing

Since fraudulent transactions are much fewer than legitimate transactions, undersampling is performed to create a balanced dataset.

### 3. Data Splitting

The dataset is divided into:

* Training Data (80%)
* Testing Data (20%)

### 4. Model Training

A Logistic Regression model is trained on the balanced dataset.

### 5. Model Evaluation

Accuracy is calculated on both training and testing datasets.

### 6. Prediction

Users provide transaction features, and the model predicts whether the transaction is fraudulent or legitimate.

---

## Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── app.py
├── creditcard.csv
├── README.md
└── requirements.txt
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/credit-card-fraud-detection.git
cd credit-card-fraud-detection
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

---

## Requirements

```text
streamlit
pandas
numpy
matplotlib
scikit-learn
```

---

## How to Use

1. Launch the Streamlit application.
2. Enter all transaction feature values separated by commas.
3. Click the **Submit** button.
4. The system will display:

   * Legitimate Transaction
   * Fraudulent Transaction

Example Input:

```text
0.0,-1.359807,-0.072781,2.536347,1.378155,...
```

---

## Results

The Logistic Regression model achieves good performance on the balanced dataset and can effectively classify legitimate and fraudulent transactions.

Metrics:

* Training Accuracy
* Testing Accuracy

These metrics are calculated automatically during model training.

---

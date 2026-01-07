## 📌 Project Overview

The goal of this project is to build an **automatic spam email filtering system**, similar to how Gmail and other email services detect unwanted emails.

Using a dataset of emails labeled as **Spam** or **Ham (Not Spam)**, a Machine Learning model is trained to predict the category of **new, unseen emails**.

---

## 🔄 Key Steps & Workflow

- Data collection and preprocessing  
- Feature extraction from email text  
- Model training using Logistic Regression  
- Model evaluation  
- Prediction on new user-inputted emails  

---

## 📘 Detailed Summary

### 1. Setup and Dependencies

- Importing Libraries  
  Uses `numpy`, `pandas`, and `scikit-learn` for data handling and machine learning tasks.

- Loading Data  
  The dataset is loaded from a CSV file into a Pandas DataFrame.

- Data Cleaning  
  Missing values are replaced with empty strings.

---

### 2. Data Preprocessing

- Label Encoding  
  - Spam → 0  
  - Ham → 1  

- Train-Test Split  
  80% data for training and 20% for testing.

---

### 3. Feature Extraction

- TF-IDF Vectorizer  
  Converts email text into numerical feature vectors.  
  Common words are ignored, while important words receive higher weight.

---

### 4. Model Training & Evaluation

- Logistic Regression  
  Used for binary classification between spam and ham emails.

- Accuracy Evaluation  
  The model achieves approximately **96% accuracy** on both training and test data.

---

### 5. Predictive System

- Email Classification  
  The system takes new email text as input and predicts:
  - Spam (0)
  - Ham (1)

---

## 🎯 Conclusion

This project demonstrates a complete machine learning pipeline for text classification and provides practical experience in building a spam detection system.

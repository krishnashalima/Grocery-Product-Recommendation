# Grocery-Product-Recommendation
A classification model built to predict the next likely product in a customer’s grocery basket using historical shopping data. Applied NLP-style vectorization on transactional item data and trained models like Logistic Regression and Ridge Classifier to improve layout design and drive smarter marketing.
# 🛒 Grocery Product Recommendation System  
**Optimizing Store Layout using Predictive Modeling and Basket Analysis**

---

## 🔍 Overview

This project builds a machine learning model to **recommend the next most likely grocery product** in a shopping basket. It simulates a real-world use case of optimizing **store layout and promotions** using predictive analysis and NLP-style techniques applied to transactional grocery data.

---

## 🎯 Problem Statement

Given a set of items in a customer’s shopping basket, can we **predict the next product** they are likely to buy?  
This model helps optimize shelf layout, product bundling, and personalized recommendation systems.

---

## 📂 Datasets

All datasets are provided as `.csv` files and divided into three parts:

| Dataset | Description | Rows | Columns |
|--------|-------------|------|---------|
| `training_data.csv` | Items in a customer’s basket | 6749 | 19 |
| `training_labels.csv` | Actual product purchased next | 6749 | 1 |
| `test_data.csv` | Test basket (to predict next item) | 750 | 20 |

---

## 🧪 Step 1: Exploratory Data Analysis (EDA)

- ✅ Checked for null values
- ✅ Flattened baskets into string format per row
- ✅ Verified data shapes and basket consistency

---

## 🔧 Step 2: Data Preparation & Feature Engineering

- Used **CountVectorizer** from `sklearn` to treat each basket as a "document" and each product as a "word"
- Created a **sparse feature matrix** with 136 unique products
- Split training data into `train` and `validation` sets (80/20)
- Converted all basket rows into feature vectors

---

## 📊 Data Shape Summary

| Dataset | Shape |
|--------|-------|
| `X_train_vec` | (5399, 136) |
| `X_val_vec` | (1350, 136) |
| `X_test_vec` | (750, 136) |

---

## 🧰 Tools & Libraries Used

- Python (3.10+)
- pandas, numpy
- scikit-learn
- matplotlib / seaborn (for EDA)
- Jupyter Notebook

---

---

## 👩‍💻 Author

Project by [Shalima Krishna] — Data Science Portfolio  
*Created as part of a predictive analysis coursework to demonstrate classification, EDA, and vectorization techniques.*



# 🛒 Grocery Product Recommendation (Learning Prototype)
Predicting the next product in a customer's basket from transaction data

> **Status: early learning prototype.** This was my first end-to-end machine learning project. The current models perform poorly (about 0.5% validation accuracy). I'm keeping it public because the mistakes taught me a lot. The "What I'd do differently" section shows how I would rebuild it.

---

## 🎯 Problem

Given the items already in a customer's basket, predict the **next product** they will buy. A retailer could use this kind of model for product recommendations, bundling or store layout. This project explores the problem; it does not deliver a working recommender.

---

## 📂 Dataset

| File | Description |
|------|-------------|
| `training_data.csv` | Items in each customer's basket |
| `training_labels.csv` | The next product actually purchased |
| `test_data.csv` | Baskets to predict for |

---

## 🧪 What I did

1. **Exploration:** checked for missing values, basket sizes and data consistency.
2. **Features:** treated each basket as a "document" of product names and turned it into count vectors with scikit-learn's `CountVectorizer`.
3. **Models:** split the data into training and validation sets, then tried classification models and regression models.

---

## 📊 Results

| Approach | Result on validation data |
|----------|---------------------------|
| Classification | About 0.5% accuracy |
| Regression | R² close to 0 |

**Why the results are poor:**
- There are many possible products and only one correct answer per basket, so plain accuracy is a very hard target.
- Regression doesn't suit this task: product labels are categories, not quantities.
- I had no simple baseline to compare against, so I couldn't tell whether the model learned anything at all.

---

## 🔁 What I'd do differently

- **Start with a baseline:** always recommend the most popular products, and measure everything against that.
- **Use a ranking metric:** a top-5 hit rate ("is the true product among my 5 suggestions?") instead of plain accuracy.
- **Try item-to-item methods:** products often bought together (association rules or co-occurrence counts) before heavier models.
- **Check alignment:** make sure predictions and labels line up row by row before scoring.

---

## 🛠️ Tools

Python · pandas · NumPy · scikit-learn · Jupyter Notebook

---

## 🚀 Key learnings

- Choose the evaluation metric before choosing the model.
- Match the model type to the target: classification for categories, regression for quantities.
- A baseline is what makes any result meaningful.
- Documenting what didn't work is part of honest analysis.

---

## 👩‍💻 Author

Shalima Krishna · Aspiring Data & Operations Analyst · [LinkedIn](https://www.linkedin.com/in/shalima-krishna-chithra-krishnapillai)

# Assignment_4
# 🩺 Breast Cancer Classification using K-Nearest Neighbors (KNN)

## 📌 Objective

The objective of this project is to classify breast tumors as **Malignant (M)** or **Benign (B)** using the **K-Nearest Neighbors (KNN)** classification algorithm. The model predicts tumor diagnosis based on diagnostic measurements after preprocessing and feature scaling.

---

## 📂 Dataset Link

**Dataset Name:** Breast Cancer Wisconsin Diagnostic Dataset

**Source:** https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data

---

## 🛠️ Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- KaggleHub

---

## ⚙️ Methodology

1. Imported required libraries.
2. Loaded the dataset using KaggleHub.
3. Explored the dataset and displayed summary statistics.
4. Checked for missing values.
5. Removed unnecessary columns.
6. Encoded the target variable.
7. Standardized the feature values.
8. Split the dataset into training and testing sets (80:20).
9. Trained a KNN classifier with **K = 5**.
10. Predicted tumor diagnosis.
11. Evaluated the model using:
    - Accuracy
    - Precision
    - Recall
    - F1-Score
    - Confusion Matrix

---

---

## ✅ Conclusion

The K-Nearest Neighbors classifier successfully classified breast tumors based on diagnostic measurements. Standardizing the input features was essential because KNN relies on distance calculations, making feature scaling a critical preprocessing step. The model achieved strong classification performance using K = 5. However, one limitation of KNN is that prediction becomes slower as the training dataset grows since the algorithm computes distances to all training samples.

---

## 📁 Project Structure

```
Assignment-4
│── Assignment-4.ipynb
│── README.md
```

---

## ▶️ How to Run

1. Open the notebook in Google Colab.
2. Install KaggleHub.

```bash
pip install kagglehub[pandas-datasets]
```

3. Run all notebook cells.
4. View the evaluation metrics and confusion matrix.

---


### Overall Performance

| Metric | Score |
|---------|------:|
| **Accuracy** | **94.74%** |
| **Precision** | **93.02%** |
| **Recall** | **93.02%** |
| **F1-Score** | **93.02%** |

---

### Classification Report

| Class | Precision | Recall | F1-Score | Support |
|------|----------:|-------:|---------:|--------:|
| **Benign (0)** | 0.96 | 0.96 | 0.96 | 71 |
| **Malignant (1)** | 0.93 | 0.93 | 0.93 | 43 |

**Overall Accuracy:** **94.74%**

A **Confusion Matrix** was generated to visualize the classification performance of the KNN model.

---

### Key Observations

- The KNN classifier achieved an overall **accuracy of 94.74%**, demonstrating excellent performance in classifying breast tumors.
- The model classified **Benign (Class 0)** tumors with **96% precision, recall, and F1-score**, indicating highly reliable predictions.
- The classifier also performed very well on **Malignant (Class 1)** tumors, achieving **93% precision, recall, and F1-score**, which is especially important for medical diagnosis.
- The weighted average **F1-score of 95%** indicates that the model provides balanced and consistent performance across both classes.

# Customer Churn Prediction using Logistic Regression

## Objective

To develop a Logistic Regression model that predicts whether a telecom customer is likely to churn based on demographic and service usage information.

---

## Dataset

**Telco Customer Churn Dataset**

https://www.kaggle.com/datasets/blastchar/telco-customer-churn

---

## Libraries Used

- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Methodology

1. Loaded the Telco Customer Churn dataset using Pandas.
2. Performed data preprocessing by handling missing values and encoding categorical variables.
3. Split the dataset into 80% training and 20% testing sets.
4. Trained a Logistic Regression model.
5. Evaluated the model using Accuracy, Precision, Recall, F1-Score, and Confusion Matrix.

---

## Results

### Classification Report

| Class | Precision | Recall | F1-Score | Support |
|--------|----------:|--------:|----------:|--------:|
| No Churn (0) | 0.86 | 0.90 | 0.88 | 1036 |
| Churn (1) | 0.68 | 0.58 | 0.63 | 373 |

### Overall Performance

- **Accuracy:** **82%**
- **Macro Average Precision:** 0.77
- **Macro Average Recall:** 0.74
- **Macro Average F1-Score:** 0.75
- **Weighted Average Precision:** 0.81
- **Weighted Average Recall:** 0.82
- **Weighted Average F1-Score:** 0.81

### Observations

- The model achieved an overall accuracy of **82%**, indicating good predictive performance.
- It predicted **non-churn customers** more accurately than **churn customers**.
- The recall for churn customers (**58%**) suggests that some customers likely to churn were missed by the model.

---

## Conclusion

The Logistic Regression model successfully predicts customer churn with an overall accuracy of **82%**. Customer characteristics such as tenure, contract type, monthly charges, and service usage significantly influence churn behavior. The model performs well for identifying customers who are unlikely to churn but is comparatively less effective in detecting customers who actually churn. One limitation of Logistic Regression is that it assumes a linear relationship between the input features and the target variable, making it less suitable for capturing complex, non-linear patterns in customer behavior.
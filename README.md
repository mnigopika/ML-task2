# 📊 Telco Customer Churn Prediction

<p align="center">

  **A Machine Learning project to predict whether a telecom customer is likely to leave the service.**

</p>

---

## 🚀 Project Overview

Customer churn is an important challenge for telecommunications companies. Understanding which customers are likely to leave helps businesses improve customer satisfaction and plan retention strategies.

This project uses the **Telco Customer Churn** dataset and a **Logistic Regression** model to predict whether a customer will churn (`Yes`) or stay (`No`).

## 🎯 Objectives

- Explore customer information and service-related features.
- Prepare numerical and categorical data for machine learning.
- Train a Logistic Regression classification model.
- Evaluate the model using accuracy and a confusion matrix.

## 📁 Dataset

**File:** `WA_Fn-UseC_-Telco-Customer-Churn - WA_Fn-UseC_-Telco-Customer-Churn.csv`

The dataset contains **7,043 customer records** and **21 columns**.

Some of the important features used in this project are:

| Feature | Description |
|---|---|
| `tenure` | Number of months the customer has stayed |
| `MonthlyCharges` | Monthly amount charged to the customer |
| `TotalCharges` | Total amount charged to the customer |
| `Contract` | Customer's contract type |
| `InternetService` | Type of internet service |
| `PaymentMethod` | Customer's payment method |
| `Churn` | Whether the customer left the service |

The target column is `Churn`, where `Yes` is encoded as `1` and `No` as `0`.

## 🛠️ Technologies Used

- **Python** — programming language
- **Pandas** — data loading and preparation
- **Scikit-learn** — preprocessing, model training and evaluation
- **Jupyter Notebook / Google Colab** — development environment

## 🔄 Project Workflow

### 1. Import Libraries
Imported Pandas and the required Scikit-learn tools for splitting data, scaling features, training the model and evaluating predictions.

### 2. Load the Dataset
Loaded the CSV file using `pandas.read_csv()` and inspected the first few records.

### 3. Select Features and Target
Selected six input features:

- `tenure`
- `MonthlyCharges`
- `TotalCharges`
- `Contract`
- `InternetService`
- `PaymentMethod`

Selected `Churn` as the target variable.

### 4. Data Preprocessing
- Converted `TotalCharges` into a numeric data type.
- Used `errors='coerce'` to convert invalid values into missing values.
- Filled missing numeric values using the median.
- Applied one-hot encoding to categorical features using `pd.get_dummies()` with `drop_first=True`.

### 5. Split the Dataset
Split the data into training and testing sets:

- **80%** training data
- **20%** testing data
- `random_state=42` for reproducibility

### 6. Feature Scaling
Used `StandardScaler` to standardize the features. The scaler was fitted on the training data and then applied to the test data.

### 7. Model Training
Trained a **Logistic Regression** classification model with `max_iter=1000`.

### 8. Prediction
Used the trained model to predict churn for the test dataset.

### 9. Model Evaluation
Evaluated the predictions using accuracy score and a confusion matrix.

## 📈 Model Performance

**Algorithm:** Logistic Regression

<details>
<summary><strong>Accuracy</strong></summary>

The model achieved an accuracy of:

### 80.98%

</details>

### Confusion Matrix

| | Predicted: No Churn | Predicted: Churn |
|---|---:|---:|
| **Actual: No Churn** | 937 | 99 |
| **Actual: Churn** | 169 | 204 |

The confusion matrix shows the number of correct and incorrect predictions for both classes.

## 📂 Project Structure

```text
Telco-Customer-Churn/
│
├── WA_Fn-UseC_-Telco-Customer-Churn - WA_Fn-UseC_-Telco-Customer-Churn.csv
├── ML_task2.ipynb
└── README.md
```

## ▶️ How to Run

1. Clone or download this project.
2. Keep the CSV dataset and notebook in the same folder.
3. Open `ML_task2.ipynb` using Jupyter Notebook or Google Colab.
4. Make sure the required libraries are installed:

   ```bash
   pip install pandas scikit-learn jupyter
   ```

5. Update the CSV file path in the notebook if required.
6. Run the notebook cells in order.

## 💡 Key Learnings

- Preparing numerical and categorical data for machine learning.
- Handling missing values and converting data types.
- Encoding categorical variables using one-hot encoding.
- Splitting data into training and testing sets.
- Scaling features with `StandardScaler`.
- Building a classification model using Logistic Regression.
- Evaluating predictions with accuracy and a confusion matrix.

## 🔮 Future Improvements

- Compare Logistic Regression with other classification algorithms.
- Evaluate precision, recall, F1-score and ROC-AUC.
- Use cross-validation and hyperparameter tuning.
- Investigate class imbalance and try suitable strategies if needed.
- Improve the model through feature selection and further data exploration.

---

<p align="center">

  **Thank you for visiting this project!** ⭐

  *Built as part of a Machine Learning task.*

</p>

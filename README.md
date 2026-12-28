# CreditWise – Loan Approval Prediction System

## 📌 Project Overview

CreditWise is a Machine Learning-based Loan Approval Prediction System that analyzes applicant information and predicts whether a loan application should be approved or rejected.

The project uses applicant details such as income, credit score, employment status, existing loans, savings, and loan amount to identify patterns influencing loan approval decisions.

The objective is to explore the dataset, perform data preprocessing and feature engineering, train multiple classification models, and compare their performance.

## 🎯 Objectives

- Analyze loan applicant data using Exploratory Data Analysis (EDA).
- Handle missing values and prepare data for machine learning.
- Convert categorical variables into numerical representations.
- Perform feature engineering to improve model performance.
- Train and evaluate multiple classification algorithms.
- Compare models using standard classification metrics.

## 📂 Dataset Information

- **Total Records:** 1,000
- **Total Features:** 20
- **Target Variable:** `Loan_Approved`

The dataset contains applicant-related information, including:

| Feature | Description |
|---|---|
| Applicant_Income | Applicant's income |
| Coapplicant_Income | Co-applicant's income |
| Employment_Status | Employment status |
| Age | Applicant's age |
| Marital_Status | Marital status |
| Dependents | Number of dependents |
| Credit_Score | Applicant's credit score |
| Existing_Loans | Number of existing loans |
| DTI_Ratio | Debt-to-income ratio |
| Savings | Applicant's savings |
| Collateral_Value | Value of collateral |
| Loan_Amount | Requested loan amount |
| Loan_Term | Loan repayment term |
| Loan_Purpose | Purpose of the loan |
| Property_Area | Property location |
| Education_Level | Education level |
| Gender | Applicant's gender |
| Employer_Category | Employer category |
| Loan_Approved | Loan approval status |

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Environment:** Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Loading
- Imported the dataset using Pandas.
- Inspected the dataset using `head()`, `info()`, and other functions.
- Examined the dataset structure and data types.

### 2. Data Preprocessing
- Identified missing values.
- Handled numerical missing values using Mean Imputation.
- Handled categorical missing values using Most Frequent Imputation.

### 3. Exploratory Data Analysis (EDA)

Performed visual analysis to understand the dataset and identify patterns.

Visualizations included:
- Pie Chart – Loan Approval Distribution
- Bar Plots – Gender, Education Level, and Employer Category
- Histograms – Applicant and Co-applicant Income
- Box Plots – Income, Credit Score, DTI Ratio, and Savings
- Histogram – Credit Score Distribution based on Loan Approval

### 4. Categorical Encoding

Converted categorical variables into numerical representations.

- **Label Encoding:** Applied to `Education_Level` and `Loan_Approved`.
- **One-Hot Encoding:** Applied to categorical features such as Employment Status, Marital Status, Loan Purpose, Property Area, Gender, and Employer Category.

### 5. Correlation Analysis

- Calculated the correlation matrix.
- Visualized feature relationships using a Seaborn heatmap.
- Examined the correlation of individual features with the target variable.

### 6. Feature Engineering

Created two additional features to capture potential nonlinear relationships:

- `DTI_Ratio_sq` = DTI Ratio²
- `Credit_Score_sq` = Credit Score²

The original `DTI_Ratio` and `Credit_Score` columns were excluded from the final model input after creating their squared features.

### 7. Train-Test Split and Feature Scaling

- Split the dataset into 80% training data and 20% testing data.
- Used `StandardScaler` to standardize numerical features.
- Fitted the scaler on training data and transformed the testing data.

### 8. Model Training

Implemented and evaluated three classification algorithms:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Gaussian Naive Bayes

## 📊 Model Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 87.50% | 79.03% | 80.33% | 79.67% |
| KNN | 74.00% | 59.57% | 45.90% | 51.85% |
| Gaussian Naive Bayes | 87.00% | 79.66% | 77.05% | 78.33% |

### 🏆 Best Performing Model

**Logistic Regression** achieved the highest accuracy of **87.50%** and the highest F1-score of **79.67%** among the three evaluated models.

Therefore, Logistic Regression performed best overall in this experiment.

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd <repository-folder>
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open `CreditWise Loan Aprroval System.ipynb` and execute the cells sequentially.

**Note:** Keep `loan_approval_data.csv` in the same directory as the notebook.

## 🔮 Future Improvements

- Experiment with Random Forest, Decision Tree, and ensemble learning algorithms.
- Perform hyperparameter tuning to optimize model performance.
- Apply cross-validation for more reliable model evaluation.
- Explore additional feature engineering techniques.
- Develop an interactive loan prediction web application using Flask or Streamlit.
- Deploy the trained model for real-world predictions.

## 👨‍💻 Author

**Sameer Kulkarni**

B.E. – Artificial Intelligence and Data Science

GitHub: [sameerkulkarni216](https://github.com/sameerkulkarni216)

---

⭐ If you find this project interesting, consider giving the repository a star!

# Credit Scoring & Underwriting Using Machine Learning

## 1. Project Overview

This project implements machine learning models to predict credit risk and demonstrate an illustrative loan underwriting framework.

The project uses the IBM German Credit dataset to analyze borrower characteristics and classify applicants into risk and no-risk categories.

Three supervised machine learning algorithms are developed and compared to evaluate their effectiveness in credit risk prediction.

## 2. Project Objectives

- Analyze borrower and loan characteristics.
- Perform exploratory data analysis.
- Identify credit risk patterns.
- Develop machine learning classification models.
- Compare multiple credit scoring algorithms.
- Evaluate model performance using classification metrics.
- Analyze feature importance.
- Demonstrate risk-based underwriting decisions.
- Generate managerial insights for financial institutions.

## 3. Dataset Information

- **Dataset:** IBM German Credit Dataset
- **Source:** IBM GitHub Repository
- **Dataset File:** `german_credit_data.csv`
- **Dataset Type:** Synthetic teaching dataset based on German Credit data
- **Target Variable:** `Risk`

### Dataset Features

| Feature | Description |
|---|---|
| LoanDuration | Duration of the loan |
| LoanAmount | Amount of the loan |
| InstallmentPercent | Installment percentage |
| Age | Applicant's age |
| ExistingCreditsCount | Number of existing credits |
| Dependents | Number of dependents |
| Risk | Credit risk classification |

### Target Variable Encoding

- `0` – No Risk
- `1` – Risk

## 4. Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Requests

## 5. Project Workflow

1. Import required Python libraries.
2. Automatically load the IBM German Credit dataset.
3. Perform exploratory data analysis.
4. Analyze missing values and risk distribution.
5. Encode the target variable.
6. Prepare numerical features.
7. Split data into training and testing sets.
8. Train Logistic Regression.
9. Train Decision Tree.
10. Train Random Forest.
11. Compare model performance.
12. Generate illustrative underwriting decisions.
13. Interpret managerial insights.

## 6. Machine Learning Algorithms

### Logistic Regression

Used to estimate the probability of an applicant belonging to the risk class.

### Decision Tree

Used to generate interpretable classification rules for credit risk assessment.

### Random Forest

An ensemble learning algorithm that combines multiple decision trees to predict credit risk.

## 7. Model Evaluation Metrics

| Metric | Purpose |
|---|---|
| Accuracy | Overall classification correctness |
| Precision | Proportion of predicted risky applicants correctly classified |
| Recall | Proportion of actual risky applicants identified |
| F1-Score | Balance between precision and recall |
| ROC-AUC | Ability to distinguish between risk classes |
| Confusion Matrix | Analysis of correct and incorrect predictions |

## 8. Underwriting Decision Framework

The project demonstrates illustrative underwriting decisions using Random Forest predicted risk probabilities.

| Predicted Risk Probability | Illustrative Decision |
|---|---|
| Below 30% | Approve – Standard Rate |
| 30% to below 50% | Approve – Higher Rate / Lower Limit |
| 50% and above | Reject or Manual Review |

These thresholds are classroom examples and are not approved lending policies. The loan amount is displayed for context but does not determine the example decision.

## 9. Visualizations

- Credit Risk Distribution
- Decision Tree Visualization
- Random Forest Feature Importance
- Confusion Matrices
- Model Performance Comparison
- Underwriting Decision Distribution

## 10. Business Applications

- Credit risk assessment
- Loan applicant screening
- Credit underwriting support
- Risk-based decision-making
- Credit officer workload allocation
- Lending portfolio risk management
- Model performance monitoring

## 11. Project Structure

```text
Credit-Scoring-and-Underwriting/
│
├── Credit_Scoring_and_Underwriting.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## 12. Installation and Execution

### Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Credit-Scoring-and-Underwriting.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook
```

Open the notebook and execute all cells in sequence.

The dataset is automatically downloaded from the IBM GitHub repository.

## 13. Expected Outputs

- Credit risk distribution analysis
- Trained classification models
- Model performance comparison
- Confusion matrices
- Feature importance visualization
- Predicted credit risk probabilities
- Illustrative underwriting decisions
- Managerial insights

## 14. Managerial Implications

- Support systematic credit risk assessment.
- Improve understanding of borrower risk characteristics.
- Assist credit officers in prioritizing manual reviews.
- Compare the effectiveness of different classification models.
- Support the development of risk-based underwriting frameworks.

## 15. Limitations

This project is intended for educational purposes. The dataset is synthetic, and the predicted scores are not validated real-world probabilities of default.

Before real lending use, model calibration, affordability, fairness, legal compliance, and policy validation must be assessed. Age is included to match the classroom example and requires appropriate legal and fairness review.

## 16. Conclusion

This project demonstrates the application of supervised machine learning in credit scoring and underwriting. By comparing Logistic Regression, Decision Tree, and Random Forest models, the project provides a practical framework for understanding credit risk prediction and illustrative lending decisions.


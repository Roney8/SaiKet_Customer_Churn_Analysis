# Customer Churn Analysis and Prediction

Analysis of customer churn for a telecom company, with a prediction model and retention recommendations. Done as part of the Data Analysis internship at SaiKet Systems.

## Dataset
Telco Customer Churn data: 7,043 customers and 21 columns (demographics, services, contract, charges and churn status).

## Tasks
| Notebook | What it does |
|---|---|
| `Task1_Data_Cleaning.ipynb` | Handles missing values and one-hot encodes categorical columns |
| `Task2_EDA.ipynb` | Churn rate, demographics, tenure, contract and payment analysis |
| `Task3_Segmentation.ipynb` | Segments by tenure, monthly charges and contract type |
| `Task4_Churn_Prediction.ipynb` | Logistic regression model and evaluation |
| `Task5_Retention_Strategies.ipynb` | Lifetime value, high-value customers at risk, recommendations |
| `Task6_Visualizations.ipynb` | Box, violin, pair, density and correlation plots |

## Key findings
- Overall churn rate is **26.5%**.
- Churn is **42.7%** on month-to-month contracts and **2.8%** on two-year contracts.
- Electronic check users churn at **45.3%**.
- Month-to-month, first-year customers paying 70-100 per month churn at **68.6%**.

## Model results (test set)
| Model | Accuracy | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|---|
| Logistic regression | 0.807 | 0.658 | 0.567 | 0.609 | 0.842 |
| Class-balanced | 0.740 | 0.507 | 0.786 | 0.616 | 0.841 |

The class-balanced model is preferred for retention work because it catches more of the customers who churn.

## Recommendations
1. Offer incentives to move month-to-month customers to yearly contracts.
2. Improve onboarding during the first 12 months.
3. Review fiber optic pricing and service quality.
4. Encourage automatic payments.
5. Bundle tech support and online security trials.

## How to run
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
jupyter notebook
```
Keep the raw CSV in the same folder as the notebooks. Run Task 1 first, since it creates `telco_cleaned.csv`.

# Exploratory Data Analysis (EDA) — Customer Delinquency Dataset

## Project Overview

This project performs Exploratory Data Analysis (EDA) on a customer delinquency dataset using Python. It examines the dataset's structure and quality, explores numerical and categorical distributions, investigates relationships between customer attributes and account delinquency, and summarizes patterns that may be useful for further analysis.

The workflow follows five stages:

1. Data understanding
2. Data preparation and text standardization
3. Univariate analysis
4. Bivariate and multivariate analysis
5. Business-question analysis and insight generation

## Dataset

- **Dataset:** Geldium customer delinquency dataset
- **Dimensions:** 500 rows × 19 columns
- **Target:** `Delinquent_Account` (`0` = non-delinquent; `1` = delinquent)
- **Original file in this repository:** `Geldium_Delinquency_Dataset.csv`

The dataset contains customer attributes including age, income, credit score, credit utilization, missed payments, loan balance, debt-to-income ratio, employment status, account tenure, credit card type, location, and six monthly payment-status fields (`Month_1` through `Month_6`).

**Dataset provenance:** The CSV used in this project is a public third-party copy from [Taranjeet022 / Delinquency-Prediction](https://github.com/Taranjeet022/Delinquency-Prediction), matching the dataset schema used in this project. It is not represented as a direct download from the Thiranex student portal.

## Tools and Libraries

- Python 3.14
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Repository Contents

All project files are stored directly in the repository root; there are no nested folders.

| File | Description |
|---|---|
| `EDA_Geldium_Dataset.ipynb` | Main notebook containing the executed EDA workflow |
| `Geldium_Delinquency_Dataset.csv` | Original dataset used for analysis |
| `eda_standardized_dataset.csv` | Working copy with standardized categorical text |
| `correlation_matrix.csv` | Pearson correlation matrix for selected numerical features |
| `payment_delinquency_rates.csv` | Delinquency percentages by monthly payment status |
| `segment_delinquency_summary.csv` | Delinquency counts and rates by employment, card type, and location |
| `Correlation_Heatmap_of_Customer_Financial_Features.png` | Numerical-feature correlation heatmap |
| `Credit_Score_Distribution_by_Delinquency_Status.png` | Credit-score comparison by delinquency status |
| `Credit_Utilization_vs_Debt-to-Income_Ratio.png` | Scatter plot of credit utilization and debt-to-income ratio |
| `Delinquency_Rate_by_Monthly_Payment_History.png` | Payment-history delinquency-rate heatmap |
| `Distribution_of_Customer_Delinquency.png` | Target-class distribution chart |
| `Distributions.png` | Numerical feature distribution charts |
| `Distributions_of_columns.png` | Categorical feature distribution charts |
| `segment_delinquency_analysis.png` | Delinquency rates across employment, card type, and location |

## Data Understanding and Preparation

### Initial inspection

The notebook inspects sample records, column names, data types, descriptive statistics, missing values, duplicate records, and target-class distribution.

### Data quality findings

Missing values were found in:

| Column | Missing values |
|---|---:|
| `Income` | 39 |
| `Credit_Score` | 2 |
| `Loan_Balance` | 29 |
| **Total** | **70** |

- No exact duplicate rows were found.
- No duplicate customer IDs were found.
- Target distribution: 420 non-delinquent customers (84%) and 80 delinquent customers (16%).

### Standardization

A separate working DataFrame was created so that the original input data remained unchanged. Text categories were stripped of extra whitespace and converted to lowercase. The inconsistent employment label `emp` was standardized to `employed`. `Customer_ID` was retained as an identifier but excluded from categorical distribution plots.

Missing values were deliberately retained rather than imputed without a documented reason. Therefore, the exported standardized dataset still contains 70 missing values.

## Key Exploratory Findings

### Numerical feature summary

Selected descriptive statistics:

| Feature | Mean (approximately) |
|---|---:|
| Age | 46.27 years |
| Income | 108,379.89 |
| Credit score | 577.72 |
| Credit utilization | 0.49 |
| Missed payments | 2.97 |
| Loan balance | 48,654.43 |
| Debt-to-income ratio | 0.30 |
| Account tenure | 9.74 years |

The maximum observed credit utilization is approximately 1.03 (103%), an unusual value worth checking in a future data-quality investigation.

### Correlation analysis

Pearson correlations between the selected numerical features and `Delinquent_Account` were all close to zero:

| Numerical feature | Correlation with delinquency |
|---|---:|
| Age | 0.02 |
| Income | 0.05 |
| Credit score | 0.03 |
| Credit utilization | 0.03 |
| Missed payments | -0.03 |
| Loan balance | -0.00 |
| Debt-to-income ratio | 0.03 |
| Account tenure | -0.04 |

These values indicate little linear association in this sample. Pearson correlation does not capture every possible relationship, and near-zero correlation does not prove that a feature is irrelevant.

### Numerical comparisons

- The scatter plot of credit utilization against debt-to-income ratio shows substantial overlap between delinquent and non-delinquent customers, with no clear visual separation.
- The credit-score box plots also overlap substantially. The delinquent group has a somewhat higher median in this sample, so the plot does not support the simplistic assumption that delinquent customers must have lower credit scores.

### Payment-history analysis

The following values are the percentage of customers with `Delinquent_Account = 1` within each payment-status category for each month.

| Month | Late | Missed | On-time |
|---|---:|---:|---:|
| Month 1 | 11.32% | 16.46% | 19.77% |
| Month 2 | 15.03% | 15.57% | 17.50% |
| Month 3 | 14.79% | 17.28% | 15.98% |
| Month 4 | 19.34% | 16.88% | 11.32% |
| Month 5 | 19.21% | 13.37% | 16.05% |
| Month 6 | 13.37% | 16.67% | 18.12% |

The results do not show a consistent pattern in which late or missed payment status always has the highest observed delinquency rate. These are descriptive group percentages, not evidence that payment status causes account delinquency.

### Delinquency by customer segment

**Employment status**

| Employment status | Customers | Delinquent customers | Delinquency rate |
|---|---:|---:|---:|
| Unemployed | 93 | 18 | 19.35% |
| Employed | 240 | 39 | 16.25% |
| Self-employed | 80 | 13 | 16.25% |
| Retired | 87 | 10 | 11.49% |

**Credit card type**

| Card type | Customers | Delinquent customers | Delinquency rate |
|---|---:|---:|---:|
| Business | 108 | 23 | 21.30% |
| Student | 112 | 20 | 17.86% |
| Gold | 118 | 17 | 14.41% |
| Standard | 86 | 11 | 12.79% |
| Platinum | 76 | 9 | 11.84% |

**Location**

| Location | Customers | Delinquent customers | Delinquency rate |
|---|---:|---:|---:|
| Los Angeles | 107 | 21 | 19.63% |
| Houston | 95 | 16 | 16.84% |
| Phoenix | 103 | 17 | 16.50% |
| Chicago | 103 | 15 | 14.56% |
| New York | 92 | 11 | 11.96% |

In this sample, the highest observed delinquency rates are among unemployed customers, business-card customers, and customers in Los Angeles. The lowest observed rates are among retired customers, platinum-card customers, and customers in New York. These group comparisons are exploratory; they do not establish causation or prove statistical significance.

## Limitations and Considerations

- The dataset contains 500 records, so group-level estimates may be unstable.
- The target is imbalanced: 16% of records are delinquent.
- Seventy values are missing across three numerical columns and have not been imputed in this EDA workflow.
- Numerical correlations are weak; relationships may be non-linear or involve combinations of variables.
- Segment-level differences are descriptive and should not be interpreted as causal.
- This project is for educational and exploratory purposes only. It should not be used to make lending, collections, or customer-treatment decisions.

## How to Run

1. Download or clone this repository.
2. Open the repository folder in VS Code.
3. Open `EDA_Geldium_Dataset.ipynb`.
4. Select a Python kernel with the required libraries installed.
5. Run the notebook cells in order.

Install the required libraries if necessary:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

The notebook reads the CSV using a relative filename, so keep the notebook and `Geldium_Delinquency_Dataset.csv` in the same folder.

## Conclusion

This EDA project examines customer financial attributes, payment history, and delinquency patterns through descriptive statistics and visualizations. The analysis identifies differences in observed delinquency rates across customer segments, while also showing that the selected numerical features have very weak linear correlations with the delinquency target. These findings provide a descriptive foundation for further investigation, but additional data validation and statistical analysis would be needed before drawing broader conclusions.

---

*Prepared as part of the Thiranex EduTech LLP Data Science internship project work.*

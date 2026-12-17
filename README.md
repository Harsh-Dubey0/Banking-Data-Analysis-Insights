
# Banking Data Analysis & Insights

An end-to-end banking data analysis project using Python and Power BI. This project explores customer demographics, income distribution, deposits, savings, loans, account balances, and other banking attributes through exploratory data analysis and dashboard reporting.

## Project Overview

The objective of this project is to explore retail banking customer data and understand how different customer characteristics and financial products are distributed.

The analysis was carried out using Python to inspect the data, explore individual variables, examine relationships between selected financial metrics, and identify patterns. A Power BI dashboard was also developed to present key banking metrics and make the analysis easier to explore.

## Business Objectives

- Understand the demographic profile of banking customers.
- Analyze customer distribution across different income groups.
- Explore deposits, savings, and checking account balances.
- Examine loan and credit card-related information.
- Compare financial metrics across customer categories and nationalities.
- Explore relationships between selected financial variables.
- Present important banking metrics through a Power BI dashboard.

## Dataset Overview

The main dataset contains 3,000 records and 25 columns.

| Dataset Attribute | Details |
|---|---|
| Total Records | 3,000 |
| Total Columns | 25 |
| Numerical Columns | 17 |
| Categorical Columns | 8 |
| Missing Values | None reported during initial inspection |
| Domain | Retail Banking |

### Data Categories

The dataset contains information related to:

- Customer demographics
- Age and gender
- Nationality and occupation
- Estimated income
- Bank deposits
- Savings accounts
- Checking accounts
- Foreign currency accounts
- Bank loans
- Business lending
- Credit cards and credit card balances
- Properties owned
- Loyalty classification
- Fee structure
- Risk weighting

Additional supporting datasets are included in the repository.

## Tools and Technologies

| Technology | Usage |
|---|---|
| Python | Data analysis and EDA |
| Pandas | Data loading, inspection, and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Power BI | Interactive dashboard development |
| Jupyter Notebook | Analysis environment |

## Python – Exploratory Data Analysis

The exploratory data analysis was performed using Python in Jupyter Notebook.

### 1. Data Inspection

- Loaded the banking dataset using Pandas.
- Reviewed the first few records.
- Checked dataset dimensions.
- Examined column names and data types.
- Generated descriptive statistics.
- Checked missing values.

### 2. Feature Engineering

Created an `Income Band` column to categorize customers based on estimated income.

| Income Band | Income Range |
|---|---|
| Low | Below 100,000 |
| Medium | 100,000 to below 300,000 |
| High | 300,000 and above |

This grouping was used to explore customer distribution across different income categories.

### 3. Univariate Analysis

Individual variables were explored to understand their distributions and frequency patterns.

The analysis included:

- Customer age distribution.
- Estimated income distribution.
- Number of credit cards.
- Nationality distribution.
- Occupation distribution.
- Fee structure.
- Loyalty classification.
- Properties owned.
- Risk weighting.
- Income band distribution.

Visualizations included histograms and count plots.

### 4. Bivariate Analysis

Selected pairs of variables were examined to explore possible relationships between customer characteristics and financial metrics.

The combinations included:

- Bank Deposits vs Saving Accounts
- Checking Accounts vs Saving Accounts
- Checking Accounts vs Foreign Currency
- Age vs Superannuation Savings
- Estimated Income vs Checking Accounts
- Bank Loans vs Credit Card Balance
- Business Lending vs Bank Loans

Pair plots and regression plots were used for selected comparisons.

### 5. Correlation Analysis

A correlation heatmap was created to examine relationships between numerical variables.

This helped explore how selected financial attributes move in relation to one another.

Correlation indicates association and does not establish causation.

## Power BI – Dashboard Development

An interactive Power BI dashboard was developed alongside the Python analysis to present important banking metrics and financial information.

### Dashboard Coverage

- Banking overview and key metrics.
- Deposit analysis.
- Checking and savings account analysis.
- Loan distribution.
- Loan analysis across income bands.
- Nationality-based loan comparisons.
- Financial account comparisons.

The dashboard provides a visual way to explore banking information and compare metrics across different categories.

**Dashboard File:** `Banking/Banking Dashboard.pbix`

## Key Findings

The initial exploratory analysis highlighted the following observations:

- The main dataset contains 3,000 customer records and 25 attributes.
- No missing values were reported during initial data inspection.
- Average customer age is approximately 51 years.
- Average estimated income is approximately 171,305.
- Median estimated income is approximately 142,313.
- Occupation contains 195 distinct categories.
- Several financial variables show right-skewed distributions.
- Income grouping provides another way to compare customers across financial categories.

These are descriptive observations from the available dataset.

## Project Workflow

1. Dataset loading and inspection.
2. Data structure and data type examination.
3. Initial data quality checks.
4. Descriptive statistical analysis.
5. Income band creation.
6. Univariate analysis.
7. Bivariate analysis.
8. Correlation analysis.
9. Visualization using Matplotlib and Seaborn.
10. Power BI dashboard development.
11. Documentation and organization of project files.

## Repository Structure

```text
Banking-Data-Analysis-Insights/
│
├── Banking.csv
├── README.md
│
├── Banking/
│   ├── Banking Dashboard.pbix
│   ├── Banking Report.docx
│   ├── Banking.xlsx
│   ├── clients.csv
│   │
│   ├── BG/
│   │   ├── Designs.pptx
│   │   ├── Demo Design/
│   │   ├── New Design/
│   │   └── Old Design/
│   │
│   └── datasets/
│       ├── banking-clients.csv
│       ├── banking-realtionships.csv
│       ├── gender.csv
│       └── investment-advisiors.csv
│
├── notebooks/
│   └── BankEDA (Version 1).ipynb
│
└── presentation/
    └──Banking.pptx
```

## How to Run the Python Analysis

### Prerequisites

- Python 3.x
- Jupyter Notebook
- POWER BI

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Run the Notebook

1. Clone or download this repository.
2. Open the project directory.
3. Navigate to the `notebooks` folder.
4. Open `BankEDA (Version 1).ipynb`.
5. Update the dataset path according to your local directory.
6. Execute the notebook cells in sequence.

## Limitations and Further Improvements

- Validate customer ID uniqueness and duplicate records.
- Review the definitions and units of financial variables.
- Investigate outliers in income and account-related metrics.
- Explore additional customer segments.
- Extend the analysis using SQL queries.
- Improve dashboard navigation and add further drill-through analysis.

## Project Outcome

This project provided practical experience in analyzing banking data, exploring customer and financial patterns, creating data visualizations, and presenting findings through a Power BI dashboard.

It combines Python-based exploratory analysis with business-focused dashboard reporting in a single banking analytics project.

## Author

**Harsh Dubey**

- GitHub: [Harsh-Dubey0](https://github.com/Harsh-Dubey0)
- LinkedIn: [harshdubey01](https://linkedin.com/in/harshdubey01/)

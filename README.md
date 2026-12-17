# Banking Customer Portfolio & Risk Analytics

**Exploratory analysis and Power BI reporting of a banking customer
portfolio**

## Project Overview

This project examines banking customer and financial-product data to
understand portfolio composition, income distribution, deposits, loans,
account balances, and customer attributes. It combines Python-based
exploratory data analysis (EDA) with a Power BI report and supporting
Excel and presentation files.

The business objective is to turn customer-level banking data into clear
portfolio insights that can support customer profiling and further
analysis by banking, product, and risk teams.

## Business Problem

A bank may hold customer information across demographic, income,
account, lending, and relationship attributes. Looking at raw records
alone makes it difficult to understand how the customer portfolio is
distributed, which banking products customers hold, and how deposits and
lending exposure vary across customer groups.

This project explores those patterns through data profiling, statistical
summaries, visual analysis, and dashboard reporting.

## Project Objectives

-   Understand the composition of the banking customer portfolio.
-   Examine customer income and create income-based groups.
-   Explore deposits, loans, credit card balances, and account balances.
-   Review customer attributes such as nationality, occupation, loyalty
    classification, fee structure, and risk weighting.
-   Explore relationships among selected financial variables.
-   Present portfolio metrics and findings in a BI report.

## Dataset

The project folder contains the following data files:

-   `Banking.csv`
-   `Banking/clients.csv`
-   `Banking/datasets/banking-clients.csv`
-   `Banking/datasets/banking-realtionships.csv`
-   `Banking/datasets/gender.csv`
-   `Banking/datasets/investment-advisiors.csv`

The available Python EDA documentation identifies a customer dataset
with 3,000 records and 25 attributes. Initial notebook output reported
zero missing values. The notebook also created an `Income Band` feature
using `Estimated Income`:

-   Low: below 100,000
-   Medium: 100,000 to below 300,000
-   High: 300,000 and above

Confirm the exact role and relationship of each CSV before publishing.
In particular, preserve the original filenames until any spelling
corrections have been verified against the files and notebook.

**Data privacy:** Before making this repository public, check whether
the datasets are permitted to be redistributed and whether they contain
personal or confidential information. Do not publish
customer-identifiable or restricted data. If public redistribution is
not permitted, exclude the raw files and provide instructions for
obtaining an authorized sample or use a clearly labelled synthetic
dataset.

## Tools & Technologies

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Jupyter Notebook
-   Power BI
-   Microsoft Excel

These tools correspond to the files and analysis materials present in
the project folder. Do not interpret the presence of a file alone as
proof of every possible feature or technique.

## Analysis & Reporting Workflow

1.  **Data loading and inspection:** Load the banking CSV data and
    inspect records, dimensions, data types, and missing values.
2.  **Descriptive analysis:** Review summary statistics for demographic
    and financial variables.
3.  **Feature engineering:** Create income bands from estimated income.
4.  **Exploratory analysis:** Examine categorical distributions and
    selected relationships among customer and financial attributes.
5.  **Visualization:** Use Python charts to explore distributions and
    relationships.
6.  **BI reporting:** Use the Power BI dashboard and supporting
    Excel/report/presentation materials to communicate banking portfolio
    metrics and observations.

## Available Project Files

The current local project structure is:

``` text
D:/
├── Banking.csv
├── Banking/
│   ├── Banking Dashboard.pbix
│   ├── Banking Report.docx
│   ├── Banking.xlsx
│   ├── clients.csv
│   ├── BG/
│   │   ├── Designs.pptx
│   │   ├── Demo Design/
│   │   ├── New Design/
│   │   └── Old Design/
│   └── datasets/
│       ├── banking-clients.csv
│       ├── banking-realtionships.csv
│       ├── gender.csv
│       └── investment-advisiors.csv
└── notebooks/
|    └── BankEDA (Version 1).ipynb
│
└── presentation
    └──Banking.pptx

```

The Version 2 notebook and the updated dashboard design are planned
additions and are not included in the current structure. Update this
section when those files are added and reviewed.

The `BG/Demo Design` and `BG/Old Design` folders contain design
iterations. For a clean public repository, consider publishing only the
final dashboard screenshots rather than every draft design.

## Key Findings Available from the EDA

-   The documented customer dataset contains 3,000 records and 25
    attributes.
-   Initial notebook inspection reported no missing values.
-   Mean customer age: 51.04 years.
-   Mean estimated income: approximately 171,305; median: approximately
    142,313.
-   Occupation contains 195 distinct categories.
-   The available analysis noted right-skewed distributions in several
    financial variables.

The currency/unit for estimated income should be confirmed from the
source data dictionary. These are descriptive findings and should not be
interpreted as causal effects.

## Dashboard & Presentation

The project folder includes:

-   `Banking Dashboard.pbix` --- Power BI dashboard file.
-   `Banking.pptx` --- presentation.
-   `Banking Report.docx` --- written report.
-   `Banking.xlsx` --- supporting Excel workbook.

Add selected screenshots of the final dashboard to a repository folder
such as `Banking/dashboard-screenshots/` and embed them here after
exporting them:

``` markdown
![Dashboard overview](Banking/dashboard-screenshots/overview.png)
```

Only describe specific dashboard pages, filters, measures, or
interactions after checking the final `.pbix` file.

## How to Run the Python Analysis

1.  Install Python and Jupyter Notebook, or use Google Colab.
2.  Install the required Python libraries:

``` bash
pip install pandas numpy matplotlib seaborn jupyter
```

3.  Open the notebook in `notebooks/`.
4.  Update the CSV path in the notebook to match the location of the
    dataset.
5.  Run the notebook cells in order.

## Limitations & Further Work

-   Verify the data dictionary, currency, units, and meaning of coded
    fields.
-   Check duplicate rows and customer identifier uniqueness.
-   Convert `Joined Bank` into a datetime field before performing tenure
    or cohort analysis.
-   Improve readability for high-cardinality fields such as occupation
    using top-N categories or grouped categories.
-   Validate the interpretation of correlations and other relationships;
    correlation does not establish causation.
-   Add further customer-segment comparisons and document the business
    implications.
-   Update this README after the Version 2 notebook and final dashboard
    are added and reviewed.

## Learning Reference & Attribution

If this project was developed by following a tutorial or another public
learning resource, acknowledge the original creator and link the source
here. Clearly distinguish the original learning material from your own
analysis, corrections, extensions, and dashboard changes.

## Author

**Harsh Dubey**

-   GitHub: [Harsh-Dubey0](https://github.com/Harsh-Dubey0)
-   LinkedIn: [harshdubey01](https://linkedin.com/in/harshdubey01/)

------------------------------------------------------------------------

*This README reflects the files and project details currently
identified. Review the final notebook, Power BI dashboard, and data
permissions before publishing the repository publicly.*

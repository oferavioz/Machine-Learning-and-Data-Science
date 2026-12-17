# Hotel Bookings – Exploratory Data Analysis

An end-to-end exploratory data analysis project investigating
119,390 hotel booking records to identify booking characteristics
associated with cancellation risk and derive data-driven
business insights.

## Research Question

Which booking characteristics are associated with a higher
risk of cancellation?

## Data Analysis Workflow

### 1. Data Quality and Preprocessing
- Descriptive statistics and initial data exploration
- Missing value analysis and treatment
- Identification of invalid and extreme values
- Duplicate record analysis and evaluation of their impact
- Data cleaning and validation

### 2. Exploratory Data Analysis
- Univariate, bivariate, and multivariate analysis
- Numerical and categorical feature distributions
- Pearson correlation analysis
- Cancellation rate analysis across booking characteristics
- Joint analysis of market segment and deposit type
- Data visualization using histograms, box plots, scatter plots,
  and bar charts

### 3. Feature Engineering

| Feature | Description |
|---|---|
| Customer History Profile | Combines previous canceled and non-canceled bookings into customer history categories. |
| Relative Lead Time | Measures booking lead time relative to the median of its market segment. |
| Family Composition | Categorizes bookings according to the number and composition of guests. |
| Estimated Stay Cost | Calculates estimated accommodation cost using ADR and total nights. |

### 4. Categorical Encoding
- One-hot encoding of market segment and deposit type
- Conversion of categorical variables into binary features
  without introducing artificial ordinal relationships

## Key Findings

| Booking Characteristic | Without | With |
|---|---:|---:|
| Previous cancellations | 33.94% | 91.68% |
| Booking changes | 40.86% | 15.74% |
| Special requests | 47.77% | 21.75% |

The percentages represent observed cancellation rates.

Additional findings:

- 26.8% of the original records were identical to other records
  beyond their first occurrence.
- Removing these records reduced the observed cancellation rate
  from 37.04% to 27.49%. They were intentionally retained because
  identical records may represent distinct bookings.
- Lead time and average daily rate (ADR) showed a weak negative
  Pearson correlation of -0.0651.
- Joint analysis of market segment and deposit type provided
  additional context for differences in cancellation rates.

These findings represent statistical associations rather than
causal relationships.

## Dataset Transformation

| Processing Stage | Records | Columns |
|---|---:|---:|
| Original Dataset | 119,390 | 32 |
| Cleaned Dataset | 119,205 | 32 |
| Feature Engineering | 119,205 | 36 |
| One-Hot Encoding | 119,205 | 44 |

The cleaned dataset contains no missing values.

## Project Presentation

[View Project Presentation (PDF)](./Exploratory_Data_Analysis_Presentation.pdf)

## Technologies

Python | Pandas | Matplotlib | Jupyter Notebook

## Getting Started

Install the required dependencies:

```bash
pip install pandas "matplotlib>=3.10" notebook
```

Keep the `hotels.csv` dataset in the same directory as
`Hotel_Bookings_EDA.ipynb` and run the notebook sequentially.

## Author

Ofer Avioz | Computer Engineering Student  
Ruppin Academic Center

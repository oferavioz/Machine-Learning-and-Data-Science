# Hotel Bookings – Exploratory Data Analysis

An academic data science project analyzing 119,390 hotel booking
records to identify booking characteristics associated with
cancellation risk.

## Key Topics

- Exploratory Data Analysis (EDA)
- Descriptive statistics
- Missing values and data cleaning
- Duplicate records and outlier analysis
- Univariate, bivariate, and multivariate analysis
- Data visualization and correlation analysis
- Feature engineering
- One-hot encoding
- Business insights

## Feature Engineering

- Customer History Profile
- Relative Lead Time
- Family Composition
- Estimated Stay Cost

## Key Findings

- Bookings with previous cancellations had a cancellation rate
  of 91.68%, compared to 33.94% without previous cancellations.
- Bookings with special requests had a lower cancellation rate
  of 21.75%, compared to 47.77% without special requests.
- Removing duplicate records would reduce the overall cancellation
  rate from 37.04% to 27.49%. Duplicate records were therefore
  intentionally retained in the cleaned dataset.
- Market segment and deposit type were jointly analyzed to
  investigate differences in cancellation rates.

These findings represent observed associations rather than
causal relationships.

## Dataset Summary

| Stage | Records | Columns |
|---|---:|---:|
| Original dataset | 119,390 | 32 |
| Cleaned dataset | 119,205 | 32 |
| Feature engineering | 119,205 | 36 |
| One-hot encoding | 119,205 | 44 |

## Project Presentation

[View Project Presentation](./Hotel_Bookings_EDA_Presentation.pdf)

## Technologies

Python, Pandas, Matplotlib, Jupyter Notebook.

## Getting Started

Install the required libraries:

```bash
pip install pandas "matplotlib>=3.10" notebook
```

Place `hotels.csv` alongside `Hotel_Bookings_EDA.ipynb`,
open the notebook, and run the cells sequentially.

## Author

Ofer Avioz | Computer Engineering Student

Ruppin Academic Center

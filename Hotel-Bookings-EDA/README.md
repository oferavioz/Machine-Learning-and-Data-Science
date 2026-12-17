# Hotel Bookings – Exploratory Data Analysis

An academic data science project exploring 119,390 hotel booking
records through data quality assessment, hypothesis-driven
exploratory analysis, feature engineering, and business insights.

## Research Question

Which booking characteristics are associated with a higher
risk of cancellation?

## Analytical Approach

### Data Quality and Cleaning

- Initial data exploration and descriptive statistics
- Missing value assessment and treatment
- Investigation of invalid, unusual, and extreme values
- Analysis of repeated records and their potential impact
- Evidence-based data cleaning decisions

### Exploratory Data Analysis

- Univariate analysis of numerical and categorical variables
- Bivariate analysis of booking characteristics and cancellation
- Pearson correlation analysis
- Multivariate exploration of market segment, deposit type,
  and cancellation rates
- Data visualization and interpretation of observed patterns
- Formulation and exploration of data-driven hypotheses

### Feature Engineering

Four new features were constructed from existing variables
and examined in relation to booking cancellation:

| Feature | Description |
|---|---|
| Customer History Profile | Categorizes bookings based on recorded cancellation and booking history. |
| Relative Lead Time | Measures booking lead time relative to the market segment median. |
| Family Composition | Represents the composition of guests rather than their total number alone. |
| Estimated Stay Cost | Estimates accommodation cost using average daily rate and total nights. |

### Categorical Encoding

An exploratory demonstration of one-hot encoding was performed
on market segment and deposit type.

The analysis examined dimensionality, cardinality, categorical
representation, linear dependence, and considerations for
future model selection.

## Key Findings

### Duplicate Records and Data Quality

31,994 excess identical records were identified, representing
26.8% of the original dataset.

Removing these records would change the observed cancellation
rate from 37.04% to 27.49%.

Because the dataset does not contain a unique booking identifier,
identical records could not be confirmed as erroneous duplicates.
They were intentionally retained, acknowledging the trade-off
between potential information loss and duplicate-related bias.

### Multivariate Analysis

Cancellation rates differed across market segments and deposit types.

| Market Segment | All Bookings | No Deposit Only |
|---|---:|---:|
| Groups | 61.11% | 28.33% |
| Online TA | 36.76% | 36.68% |
| Offline TA/TO | 34.33% | 17.20% |

Restricting the comparison to bookings without a deposit
changed the cancellation-rate ranking across these segments,
highlighting the limitations of single-variable analysis.

### Booking Characteristics

| Comparison | Observed Cancellation Rates |
|---|---|
| Without vs. with special requests | 47.77% vs. 21.75% |
| No deposit vs. non-refundable deposit | 28.40% vs. 99.36% |
| Relative lead time at/below median vs. more than 90 days above | 28.47% vs. 54.42% |
| Previous cancellations only vs. non-canceled bookings only | 99.57% vs. 2.36% |

Customer history provides potentially useful behavioral insights,
but 92.07% of bookings have no recorded history.

The findings represent observed statistical associations,
not causal relationships or validated predictive performance.

## Dataset Summary

| Stage | Records | Columns |
|---|---:|---:|
| Original dataset | 119,390 | 32 |
| After data cleaning | 119,205 | 32 |
| After feature engineering | 119,205 | 36 |
| One-hot encoding demonstration | 119,205 | 44 |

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

Keep the `hotels.csv` dataset alongside the Jupyter Notebook
and run the cells sequentially.

## Project Scope

This project focuses on exploratory data analysis, data quality,
feature engineering, and interpretation of observed relationships.
Predictive model training and validation are outside its scope.

## Author

Ofer Avioz | Computer Engineering Student  
Ruppin Academic Center

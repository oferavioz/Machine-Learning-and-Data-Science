# Hotel Bookings – Exploratory Data Analysis

## Project Overview

An exploratory data analysis project investigating
hotel booking behavior and the factors associated
with booking cancellations.

The objective was to explore relationships between
booking characteristics, customer behavior, and
cancellation patterns, while evaluating data quality
and identifying potential features for future
predictive modeling.

## Dataset Overview

| Metric | Value |
|---|---:|
| Original booking records | 119,390 |
| Original features | 32 |
| Overall cancellation rate | 37.04% |
| Records after data cleaning | 119,205 |
| Engineered features | 4 |

## 1. Data Quality & Cleaning

The dataset was examined for missing values,
inconsistent records, outliers, and duplicates.

One important analytical decision involved
31,994 identical records.

| Metric | Before Removing Duplicates | After Removing Duplicates |
|---|---:|---:|
| Booking records | 119,390 | 87,396 |
| Cancellation rate | 37.04% | 27.49% |

Since the dataset does not contain a unique booking
identifier, identical records were not necessarily
erroneous duplicates. They were retained to avoid
potentially removing valid booking information.

Following data cleaning, 119,205 records remained,
with no missing values.

## 2. Research Questions & Findings

### Does deposit policy help explain differences
### in cancellation rates across market segments?

| Market Segment | All Bookings | No Deposit |
|---|---:|---:|
| Groups | 61.11% | 28.33% |
| Offline TA/TO | 34.33% | 17.20% |
| Online TA | 36.76% | 36.68% |

The differences suggest that deposit policy may
partly explain cancellation patterns across
market segments.

### Are special requests associated with
### booking cancellations?

| Special Requests | Cancellation Rate |
|---|---:|
| No special requests | 47.77% |
| At least one special request | 21.75% |

Bookings with special requests were associated
with substantially lower cancellation rates,
potentially reflecting stronger customer commitment.

### Is previous cancellation history associated
### with current booking cancellations?

| Previous Cancellations | Cancellation Rate |
|---|---:|
| None | 33.94% |
| At least one | 91.68% |

Previous cancellation history revealed a strong
association with current booking cancellations.

### Is booking lead time correlated with room price?

Pearson correlation between lead time and
Average Daily Rate (ADR):

| Analysis | Correlation |
|---|---:|
| Original data | -0.0651 |
| After excluding the extreme ADR value | -0.0677 |

Both results indicate a very weak negative
linear relationship.

## 3. Feature Engineering

Four new features were created and explored
to better represent booking characteristics.

| Feature | Description |
|---|---|
| Customer History Profile | Combines previous canceled and non-canceled bookings |
| Relative Lead Time | Compares lead time with the market segment's median |
| Family Composition | Categorizes bookings by guest composition |
| Estimated Stay Cost | Estimates booking cost using ADR and number of nights |

### Example: Relative Lead Time

| Booking Lead Time | Cancellation Rate |
|---|---:|
| At or below segment median | 28.47% |
| More than 90 days above segment median | 54.42% |

This feature provides additional context by
accounting for differences in typical booking
behavior across market segments.

One-hot encoding was also demonstrated on selected
categorical variables, with consideration of
its advantages and limitations.

## 4. Conclusions

The analysis highlighted several factors associated
with hotel booking cancellations:

- Deposit policies and market segments
- Customer booking history
- Special requests
- Relative booking lead time

These findings may support future feature
selection and predictive modeling.

The project focuses on exploratory analysis
rather than model training or causal inference.

## Technologies

Python | Pandas | Matplotlib | Jupyter Notebook

## Download Complete Project

The complete project includes the Jupyter Notebook,
dataset, and project presentation.

[Download Project (ZIP)](https://github.com/oferavioz/Machine-Learning-and-Data-Science/releases/download/hotel-bookings-eda-v1.0/Hotel_Bookings_EDA.zip)

## Author

Ofer Avioz
B.Sc. Computer Engineering | Ruppin Academic Center

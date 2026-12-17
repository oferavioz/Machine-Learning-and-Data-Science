# Hotel Bookings – Exploratory Data Analysis

## Project Overview

An academic Exploratory Data Analysis (EDA) project
focused on understanding hotel booking cancellation
patterns using a dataset of 119,390 records and
32 variables.

The project explores potential factors associated with
booking cancellations through data-driven questions,
hypothesis exploration, statistical analysis,
visualization, and feature engineering.

## Main Topics

- Dataset exploration and descriptive statistics
- Data quality assessment and missing value handling
- Outlier and duplicate record analysis
- Univariate, bivariate, and multivariate analysis
- Correlation analysis
- Exploration of hypotheses and relationships
- Feature engineering
- Categorical variable encoding considerations
- Business insights and analytical conclusions

## Feature Engineering

Four new features were created and explored:

- Customer History Profile
- Relative Lead Time by Market Segment
- Family Composition
- Estimated Stay Cost

One-hot encoding was demonstrated on selected
categorical variables, alongside a discussion of
its advantages, limitations, and suitability for
different machine learning models.

## Key Findings

- Removing identical records reduced the observed
  cancellation rate from 37.04% to 27.49%.
  These records were retained due to the absence
  of a unique booking identifier.

- Cancellation rates varied across market segments
  and deposit types.

- Bookings without special requests had a higher
  cancellation rate than bookings with requests
  (47.77% vs. 21.75%).

- Bookings made more than 90 days above their
  market segment's median lead time were associated
  with higher cancellation rates.

- Previous booking and cancellation history
  revealed distinct customer behavior patterns.

## Technologies

Python | Pandas | Matplotlib | Jupyter Notebook

## Project Scope

This project focuses on exploratory data analysis,
data preparation, and identifying potential
predictors of booking cancellations.

No predictive machine learning model was trained.

## Author

Ofer Avioz | Computer Engineering Student
Ruppin Academic Center

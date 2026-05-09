# Diamond Price Predictor

**Predicting diamond prices using regression analysis**  
*PSTAT 126 Final Project — UC Santa Barbara, December 2025*

---

## Overview

What drives the price of a diamond? This project analyzes a random sample of 1,500 diamonds
from a population of 53,000+ to identify the key predictors of diamond price using multiple
regression techniques, log transformations, and model selection criteria.

## Dataset

**Diamonds Prices 2022**  
1,500 observations sampled from 53,940 diamonds | 10 variables

Key variables:
- `carat` — weight of the diamond
- `cut` — quality of the cut (Fair, Good, Very Good, Premium, Ideal)
- `clarity` — clarity grade (I1 through IF)
- `depth` — total depth percentage
- `table` — width of top of diamond relative to widest point
- `price` — price in USD ($344 - $18,781)
- `x`, `y`, `z` — physical dimensions (mm)

## Models Compared

| Model | Adjusted R² | AIC | BIC |
|---|---|---|---|
| Simple Linear Regression (carat only) | 0.832 | 1629 | 1645 |
| Multiple Linear Regression (all variables) | ~0.90 | 1480 | 1565 |
| **Final Model: log(price) ~ carat + cut + clarity** | **0.849** | **1483** | **1557** |

The final model was selected based on lowest BIC and best balance of fit vs. complexity.

## Key Findings

- **Carat** is by far the strongest predictor — alone it explains 83% of variability in log(price)
- **Clarity** adds meaningful explanatory power as a categorical variable
- **Depth** and **table** were dropped — near-zero correlation with price once carat is included
- A **log transformation** on price was necessary to satisfy linearity and constant variance assumptions
- No multicollinearity concerns (all GVIF values close to 1)

## Sample Prediction

For a 1-carat diamond with Ideal cut and VS2 clarity:
- **Predicted price:** $3,817
- **95% Confidence Interval:** $3,628 - $4,016
- **95% Prediction Interval:** $1,757 - $8,293

The wide prediction interval reflects how much individual diamond prices can vary beyond the average.

## Tech Stack

**Language:** R  
**Libraries:** base R, ggplot2, car (VIF)  
**Environment:** RStudio / R Markdown

## Files

| File | Description |
|---|---|
| `Final_Project_126.Rmd` | Full analysis code |
| `Final-Project-126.pdf` | Rendered report with all outputs |
| `Diamonds_Prices2022.csv` | Dataset |

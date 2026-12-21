# CU Hockey Shot Quality Prediction

## Project Overview
This project investigates whether puck-management events leading up to a shot can predict the likelihood of a high-danger scoring opportunity for the University of Colorado Men's Division 2 Hockey team.

Using play-by-play game data, I developed and evaluated logistic regression models to identify patterns in offensive performance.

## Tools and Technologies
- R and R Markdown
- tidyverse and ggplot2
- Logistic Regression
- Feature Engineering
- Cross-Validation
- Model Diagnostics

## Methodology
- Cleaned and processed 3,981 recorded game events.
- Constructed a dataset containing 561 usable shot observations.
- Engineered predictors measuring takeaways, giveaways, zone entries, and zone exits in the preceding 30 seconds.
- Compared multiple logistic regression models using AIC, BIC, and cross-validation.
- Evaluated predictive performance using ROC AUC and Brier scores.

## Key Findings
The models showed limited ability to predict high-danger shots using recent puck-management activity alone.

The initial model achieved a cross-validated ROC AUC of 0.475, suggesting that additional contextual information is necessary to improve predictions.

## Future Improvements
Future analysis could incorporate shot location, passing sequences, forward-line combinations, and more detailed player-tracking data.

## Data Availability
The original team tracking dataset is not publicly distributed. This repository documents the analysis methodology and results.

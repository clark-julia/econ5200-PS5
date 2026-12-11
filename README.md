# econ5200-PS5
# ECON 5200 – Problem Set 5: Customer Churn and Retention

## Overview
This project develops and evaluates machine learning models to predict customer churn and improve discount targeting. Using simulated customer data, it explores the difference between predicting who is likely to leave and identifying who is most likely to respond to a discount.

## Methods
- Built a data preprocessing and modeling pipeline using scikit-learn.
- Compared logistic regression and random forest models using cross-validation.
- Evaluated model performance, calibration, and customer targeting value.
- Examined causal effects and the limitations of using churn risk for discount decisions.
- Implemented and compared S-learner and T-learner uplift models.
- Created a reusable churn modeling module in `src/churn_pipeline.py`.

## Files
- `ps5_starter.ipynb` – Main notebook containing the analysis, results, and recommendations.
- `src/churn_pipeline.py` – Reusable modeling and evaluation functions.
- `ai-appendix.md` – AI prompts, responses, and documentation.

## Running the Project
Install the required Python packages:

```bash
pip install numpy pandas matplotlib scipy scikit-learn jupyter

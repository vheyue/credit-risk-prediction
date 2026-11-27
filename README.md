# Credit Risk Prediction

## Project Overview

This project explores the application of machine learning to credit risk classification, focusing on identifying high-risk applicants while minimizing the hypothetical economic cost of classification errors.

Rather than relying exclusively on traditional classification metrics, the project incorporates cost-sensitive decision-making and classification threshold optimization.

## Dataset

- Source: UCI Machine Learning Repository — Statlog (German Credit Data).
- Observations: 1,000.
- Original predictive features: 20.
- Target: Good credit risk (70%) and bad credit risk (30%).

Dataset: https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## Methodology

1. Data exploration and descriptive statistics.
2. Data preprocessing and feature encoding.
3. Stratified train-test splitting.
4. Machine learning pipelines.
5. Logistic Regression and Random Forest.
6. Class imbalance analysis and class weighting.
7. Stratified five-fold cross-validation.
8. Hyperparameter optimization using GridSearchCV.
9. Cost-sensitive threshold optimization.
10. Model evaluation and feature importance analysis.

## Model Comparison

Four model configurations and 18 classification thresholds per configuration were evaluated using out-of-fold predictions.

| Model | Selected Threshold | Hypothetical CV Cost |
|---|---:|---:|
| Random Forest | 0.15 | €237,000 |
| Random Forest Balanced | 0.10 | €243,000 |
| Logistic Regression Balanced | 0.15 | €248,500 |
| Logistic Regression | 0.10 | €260,500 |

Random Forest with a threshold of 0.15 was selected based on the lowest estimated economic cost.

## Final Model Performance

Results on the previously examined test set:

| Metric | Default Threshold (0.50) | Optimized Threshold (0.15) |
|---|---:|---:|
| Accuracy | 76.00% | 49.00% |
| Precision | 65.00% | 36.36% |
| Recall | 43.33% | 93.33% |
| F1-score | 52.00% | 52.34% |
| False Positives | 14 | 98 |
| False Negatives | 34 | 4 |
| Hypothetical Cost | €177,000 | €69,000 |

## Business Impact

Under the assumed misclassification costs, threshold optimization achieved:

- **61.02% reduction in hypothetical economic cost.**
- **88.24% reduction in false negatives.**
- **50 percentage point increase in recall.**

The cost function assumes a cost of €5,000 per false negative and €500 per false positive.

These improvements involve a trade-off: lower accuracy and a higher number of false positives.

## Model Interpretability

The three most important features according to impurity-based Random Forest feature importance were:

1. Credit amount.
2. Credit duration.
3. Applicant age.

Feature importance does not establish causality or indicate the direction of a feature's effect.

## Project Structure

- `notebooks/credit_risk_analysis.ipynb`: Complete data analysis, modelling, evaluation and conclusions.
- `src/data_check.py`: Initial data validation script.
- `requirements.txt`: Project dependencies.
- `README.md`: Project documentation.

## How to Run

1. Clone or download this repository.
2. Install the required dependencies using `pip install -r requirements.txt`.
3. Open `notebooks/credit_risk_analysis.ipynb` in Google Colab or Jupyter Notebook.
4. Execute all cells in order.

## Limitations and Future Work

- Small and historical dataset.
- Hypothetical misclassification costs.
- High false positive rate.
- Previously examined test set, limiting evaluation independence.
- Limited model configurations and threshold candidates.
- Further probability calibration and fairness assessments are required.
- Independent validation using more recent data is necessary.

## Conclusion

This project demonstrates the importance of aligning machine learning evaluation with business objectives.

It provides an educational proof of concept for cost-sensitive credit risk classification rather than a production-ready credit decision system.

## Project Status

Completed — Portfolio Project.

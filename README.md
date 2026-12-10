# Machine Learning Examples

Two coursework examples from UC Berkeley Principles and Techniques of Data Science, Fall 2026, selected to show model training and held-out evaluation.

## Spam classifier

`spam-classifier/projB.ipynb`

- Logistic regression with 40 engineered word-indicator features
- Trained on 7,513 labeled emails: 1,918 spam and 5,595 ham
- Training accuracy: 90.1%
- Public held-out test accuracy: 88.5%

The notebook includes exploratory analysis, feature engineering, model fitting, and prediction generation. Course data files are not included in this repository.

## Breast cancer logistic regression

`breast-cancer-logistic-regression/hw07.ipynb`

- L2-regularized logistic regression using scikit-learn
- Wisconsin Diagnostic Breast Cancer dataset, 569 tumors
- Single feature: mean radius
- 75/25 train-test split: 426 training tumors, 143 held-out tumors
- Held-out accuracy: 90.9%
- Held-out precision: 91.8%
- Held-out recall: 83.3%

This is a deliberately simple single-feature model, included to show train-test separation and precision-recall evaluation rather than state-of-the-art performance.

## Notes

These are coursework examples, not independent research. They show the workflow I would bring to applied machine learning work: inspect the data, engineer understandable features, separate training from evaluation, and report held-out metrics with their limitations.

# Breast Cancer Biopsy Classification

*A statistical learning project in R*

This project builds and compares multiple machine learning models to classify breast tumors as **benign** or **malignant** using the **Breast Cancer Wisconsin (Diagnostic)** dataset. The work emphasizes performance tradeoffs in medical screening, especially **minimizing false negatives**, and demonstrates practical model evaluation, interpretation, and supervised vs. unsupervised techniques.

Full analysis, R code, and detailed results are provided in the project report  and presentation slides .

---

## Project Goals

* Clean and prepare real clinical imaging data
* Train multiple supervised learning models
* Compare performance using accuracy, F1 score, ROC AUC, and false negative rate
* Use PCA and clustering to explore structure in the data
* Identify the safest screening model without overfitting

---

## Methods and Tools

**Languages & Libraries:** R, tidyverse, rsample, pROC, e1071, MASS, class, tree
**Supervised Models:** Logistic Regression, Naïve Bayes, LDA, QDA, KNN, Decision Tree
**Unsupervised Methods:** PCA, K-Means, Hierarchical Clustering
**Evaluation Metrics:** Accuracy, FPR, FNR, F1, ROC AUC

---

## Key Results

* **Naïve Bayes** achieved **0 false negatives** on the validation set with a strong F1 score, making it the safest option for medical screening.
* **KNN** produced the highest overall **F1 score** and near-perfect AUC when predictors were scaled.
* **Logistic Regression** performed consistently well but retained non-zero false negatives.
* **Decision Trees** highlighted *radius_worst* and *concave.points_worst* as influential predictors.
* **Unsupervised models** revealed structure but were not reliable classifiers.

All models delivered strong accuracy, but **sensitivity-driven cutoff tuning** determined the best clinical-aligned choice.

---

## Ethical Note

Results should not be generalized to real clinical decisions. The dataset is small and region-specific. Models can support, not replace, professional medical judgment.

---

## Future Work

* Add ensemble models (Random Forest, Gradient Boosting, XGBoost)
* Apply cross-validated hyperparameter tuning

---

## Skills Demonstrated

* Statistical modeling in R
* Model comparison and diagnostic evaluation
* Interpretable machine learning
* Validation-based cutoff tuning
* Exploratory and unsupervised learning
* Communication of technical results to non-technical audiences

---

If you'd like, I can format this with a tighter GitHub-ready layout, add badges, or tailor it to target **data scientist**, **analytics**, or **ML engineer** roles specifically.

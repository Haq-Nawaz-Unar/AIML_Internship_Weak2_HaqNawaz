# Week 2 — Supervised Machine Learning
AI & ML Internship | Intermediate Track | Tasks 05–08

## Files
- `notebooks/Task05_Regression_Regularization.ipynb`
- `notebooks/Task06_Imbalanced_Classification.ipynb`
- `notebooks/Task07_KNN_SVM.ipynb`
- `notebooks/Task08_Tree_Ensembles.ipynb`
- `data/` — place Week 1 `student_clean.csv` here for Task 08. Original `student-mat.csv` also works as a fallback.

## Setup
Install Python 3.10+ and run `pip install -r requirements.txt`. Open each notebook and run all cells from top to bottom.

## Task summary
| Task | Focus | Dataset |
|---|---|---|
| 05 | Regression, Ridge/Lasso/ElasticNet, residual diagnostics | California Housing |
| 06 | Imbalanced classification, ROC/PR, threshold tuning, SMOTE | Breast Cancer Wisconsin |
| 07 | KNN, SVM, scaling, GridSearch, PCA | Wine |
| 08 | Decision Tree, Random Forest, Gradient Boosting, feature importance | Student Performance |

## Important
Task 08 requires `student_clean.csv` from Week 1, or the original `student-mat.csv`, in `data/`. The notebook expects the UCI file to be semicolon-separated.

Notebooks calculate metrics when executed. Fill the interpretation sections and this table with your actual results. Do not invent scores.

| Task | Best model | Actual score |
|---|---|---|
| 05 | Fill after run | RMSE / R² |
| 06 | Fill after run | Precision / Recall / F1 / ROC-AUC / AP |
| 07 | Fill after run | Accuracy / Macro-F1 |
| 08 | Fill after run | CV and test metrics |

Random seed is 42. Test sets are reserved for final evaluation. Preprocessing and SMOTE are kept inside pipelines to reduce data leakage.

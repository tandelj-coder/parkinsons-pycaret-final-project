# Final Project, Project 9: Parkinsons Telemonitoring (PyCaret Regression)

Student: Jigar Tandel (991701879)

## Abstract
This project predicts the total UPDRS score, a clinical measure of Parkinson's disease symptom severity, from biomedical voice measurements using the UCI Parkinsons Telemonitoring dataset (5,875 recordings from 42 patients). All attributes were used except `subject#` (patient ID) and `motor_UPDRS` (excluded by the project rules). Using PyCaret, 18 regression models were compared with 10-fold cross validation. The Extra Trees Regressor performed best, reaching R2 = 0.967 in cross validation, R2 = 0.972 (MAE 1.07) on a 30% hold-out test set, and R2 = 0.973 (MAE 0.80) on 5% unseen data. Age was the most important feature. Because recordings of the same patient appear in both training and test data, these results are optimistic for completely new patients.

## Video Presentation
YouTube / Loom link: PASTE_VIDEO_LINK_HERE

## Task
Predict `total_UPDRS` from all attributes of the UCI Parkinsons Telemonitoring dataset, following the PyCaret `02_regression` tutorial.
- Removed `subject#` (patient ID, not a useful attribute)
- Removed `motor_UPDRS` (not allowed by the project instructions)

## Files in this package
| File | What it is |
|---|---|
| `Parkinsons_PyCaret.ipynb` | The deliverable. Full notebook with all steps and outputs. |
| `Parkinsons_PyCaret.pdf` | Same notebook printed to PDF. |
| `Parkinsons_PyCaret.html` | Same notebook as a web page. |
| `parkinsons_final_model.pkl` | Not stored in this repo (41 MB, over GitHub's upload limit). Running the notebook creates it with `save_model`; load it with `load_model('parkinsons_final_model')`. |
| `parkinsons_updrs.data` / `.names` | Dataset and its description. |

## Steps in the notebook
1. Install PyCaret
2. Load data (downloads from UCI automatically if the file is not present) and drop `subject#`, `motor_UPDRS`
3. EDA: shape, info, describe, missing values, target histogram, correlations, age vs target
4. Keep 5% unseen data aside
5. `setup()` with `normalize=True`, 70/30 split, `sex` as categorical
6. `compare_models(sort='R2')`
7. `create_model()` and `tune_model()`
8. `plot_model()`: residuals, prediction error, feature importance; `evaluate_model()`
9. `predict_model()` on the hold-out set
10. `finalize_model()` and prediction on unseen data (with actual vs predicted plot)
11. `save_model()` / `load_model()`
12. Conclusion

## Results
Best model: Extra Trees Regressor (tuning did not improve it, so PyCaret kept the original)

| Data | MAE | RMSE | R2 |
|---|---|---|---|
| Cross validation (10 folds) | 1.078 | 1.887 | 0.967 |
| Hold-out test set (30%) | 1.068 | 1.831 | 0.972 |
| Unseen data (5%) | 0.803 | 1.703 | 0.973 |

Top features: `age`, `sex`, `DFA`, `test_time`, `HNR`, `RPDE`.

Limitation: only 42 patients with about 140 recordings each. A random split puts the same patient in train and test, so the score is optimistic for brand-new patients.

## How to run in Google Colab
1. Open https://colab.research.google.com and upload `Parkinsons_PyCaret.ipynb` (File > Upload notebook).
2. Runtime > Run all.
3. If Colab asks to restart after `pip install pycaret`, restart and run from the second cell onward.
4. Full run takes about 5 minutes.

## Submission checklist
- [ ] Upload `Parkinsons_PyCaret.ipynb` to the assignment dropbox
- [ ] Submit the Google Form separately before the deadline

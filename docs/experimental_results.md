# Experimental Results

Results transcribed from saved notebook outputs; experiments were not rerun.

| Configuration | Accuracy (%) |
|---|---:|
| Decision Tree | 73.42 |
| Random undersampling | 30.92 |
| SMOTE | 72.56 |
| SMOTE-ENN | 39.50 |
| Random Forest + class weights | 46.43 |
| Random Forest + SMOTE | 73.82 |
| TF-IDF features | 73.10 |
| AdaBoost | 73.97 |
| Gradient Boosting | 73.80 |
| AdaBoost + SMOTE | 71.92 |
| CatBoost | 73.97 |
| XGBoost | 73.71 |
| LightGBM | 73.61 |
| MLP | 73.94 |
| MLP + SMOTE | 55.38 |
| MLP + custom SMOTE | 59.19 |

The baseline test report gives macro F1 of 0.29 and weighted F1 of 0.63. Test support: Collocation 6,581; Grammar 1,834; Preposition 482. The majority-class accuracy is 6,581 / 8,897 = 73.97%.

The n-gram module reported exact replacement accuracy of 7.67%, distinct from binary detection F1 of 0.494. The subject-verb agreement checker reported precision 0.919 and recall 0.226 on 500 error and 500 clean examples. These are specialist evaluations, not end-to-end correction metrics. Corpus overlap and differing evaluation protocols limit direct comparisons.

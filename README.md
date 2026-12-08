# Adaptive Writing Error Classification and Correction System

**An experimental NLP-based writing assistance system for English learners.**

![Python](https://img.shields.io/badge/Python-NLP-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white) ![spaCy](https://img.shields.io/badge/spaCy-NLP-09A3D5) ![Gradio](https://img.shields.io/badge/Gradio-Prototype-orange)

## Project Overview

The project explores automated classification of English learner writing errors and the generation of targeted correction hints. It combines linguistic feature engineering, supervised classification, corpus-frequency methods and rule-based checks with an interactive Gradio prototype.

## Project Highlights

| Metric | Value |
|---|---:|
| Annotated error samples after filtering | 44,482 |
| Structural and linguistic features | 40 |
| Error categories | 3 |
| Training samples | 35,585 |
| Test samples | 8,897 |
| Decision Tree test accuracy | 73.42% |

## Methodology

1. Clean text and extract part-of-speech and structural features.
2. Map annotated errors to Grammar, Preposition and Collocation (a broad residual category in this implementation).
3. Train an entropy-based scikit-learn Decision Tree and compare alternative models and balancing techniques.
4. Generate targeted hints using dependency parsing, a collocation dictionary and n-gram frequency voting.
5. Present the category, hint, prediction score and recommended action in Gradio.

```mermaid
flowchart TD
 A[English sentence] --> B[Preprocessing and feature extraction]
 B --> C[Decision Tree prediction and score]
 C --> D{Subject-verb agreement check}
 D -->|Error found| G[Grammar hint]
 D -->|Otherwise| E{Dictionary match}
 E -->|Match| H[Collocation hint]
 E -->|Otherwise| F[Classifier-based fallback]
 F --> I[Preposition n-gram or generic hint]
 G --> J[Adaptive feedback in Gradio]
 H --> J
 I --> J
```

## Adaptive Feedback

| Prediction score | Tier | Recommended action |
|---|---|---|
| At least 0.75 | High | Direct feedback |
| 0.50 to below 0.75 | Medium | Verify before applying |
| Below 0.50 | Low | Recommend teacher review |

Scores are model probabilities, not calibrated measures of correction reliability. Teacher review is a displayed recommendation, not an implemented review service.

## Experimental Results

The notebook compares decision trees, random forests, boosting models, an MLP and resampling strategies. See [experimental results](docs/experimental_results.md) for selected metrics and limitations.

| Approach | Accuracy |
|---|---:|
| Majority-class reference (calculated from test support) | 73.97% |
| Decision Tree | 73.42% |
| AdaBoost | 73.97% |
| CatBoost | 73.97% |
| Random Forest + SMOTE | 73.82% |
| Decision Tree + SMOTE | 72.56% |
| Decision Tree + SMOTE-ENN | 39.50% |

The results illustrate why accuracy alone is insufficient for imbalanced classification.

### Classification evaluation

![Confusion matrix comparison](images/classification_confusion_matrix.png)

![Precision-recall curves](images/precision_recall_curve.png)

![ROC curves](images/roc_curve.png)

### Specialist modules

| Module | Precision | Recall | F1 |
|---|---:|---:|---:|
| N-gram preposition detection | 0.510 | 0.479 | 0.494 |
| N-gram + Decision Tree detection | 0.523 | 0.522 | 0.523 |
| Subject-verb agreement checker | 0.919 | 0.226 | 0.363 |

![N-gram confusion matrix](images/ngram_confusion_matrix.png)

![Dependency parser confusion matrix](images/dependency_parser_confusion_matrix.png)

## Interactive Prototype

The final notebook cell provides a Gradio interface for entering a sentence and viewing classification and correction hints. The original notebook uses a temporary Gradio sharing link; no permanent hosted demo is claimed.

## Technology Stack

Python, pandas, NumPy, NLTK, scikit-learn, imbalanced-learn, spaCy, Matplotlib, Seaborn, Gradio, XGBoost, LightGBM and CatBoost.

## Dataset

This project uses the NUS Corpus of Learner English (NUCLE), developed by the National University of Singapore for grammatical error detection and correction research.

### Dataset Overview

| Attribute | Details |
|---|---|
| Dataset | NUS Corpus of Learner English (NUCLE) |
| Total records | 79,797 |
| Annotated error records | 44,482 |
| Records without annotated errors | 35,315 |
| Original error categories | 28 |
| Target classification categories | Grammar, Preposition, Collocation |
| Data format | CSV |

The dataset contains four attributes: `sentence`, `span`, `error_type`, and `correction`.

### Dataset Availability

The dataset is not included in this repository due to the NUS licensing and redistribution restrictions. Researchers can obtain the original corpus through the official sources, subject to the applicable licensing agreement.

- [Official NUCLE Dataset](https://www.comp.nus.edu.sg/~nlp/corpora.html)
- [NUCLE on Hugging Face](https://huggingface.co/datasets/nusnlp/NUCLE)

The original corpus must be preprocessed into the CSV format expected by the project notebook.

### Dataset Reference

Dahlmeier, D., Ng, H. T., & Wu, S. M. (2013). *Building a Large Annotated Corpus of Learner English: The NUS Corpus of Learner English.* Proceedings of the Eighth Workshop on Innovative Use of NLP for Building Educational Applications, pp. 22–31.

## Limitations and Future Work

- The classifier is trained on error-containing samples and does not establish whether arbitrary input is error-free.
- Minority-class recall is low; accuracy is close to the majority-class baseline.
- N-gram tables are built using the full filtered corpus, so specialist evaluation may overlap with corpus construction data.
- The entropy-based Decision Tree is not a full implementation of C4.5.
- Future work includes independent evaluation, improved minority-class detection, calibrated confidence and more reliable correction suggestions.

## Repository Structure

- `notebooks/` — original implementation and saved outputs
- `images/` — supplied evaluation visualizations
- `docs/` — experimental results and interpretation
- `requirements.txt` — notebook dependencies

## Acknowledgements

NUCLE corpus creators and the open-source NLP and machine learning libraries used in the project.

# Mental Health Text Classifier

An R-based text mining project that classifies written statements into one of seven mental health categories using TF-IDF features and an XGBoost classifier.

> **Disclaimer:** This is an academic project, not a diagnostic tool. It must not be used to diagnose, treat, or make decisions about any individual's mental health. If you or someone you know is struggling, please contact a qualified professional or a local crisis helpline.


## Overview

University counselling services face long waiting times and limited staff. This project explores whether text mining can support preliminary review of written intake responses, as a first step toward a triage-support tool that helps counsellors prioritise cases.

The goal was to train a supervised document classifier that predicts the mental state behind a piece of text, with a minimum target of **60% overall accuracy** on unseen data.

Built for my university text mining assignment, following the CRISP-DM framework.

The parameters defined here may not be the absolute best so feel free to experiment, especially on the learning rate. I was unable to exhaustively test all combinations of max depth and learning rates due to hardware limitations. If you want to run this on Google Colab you might need to use the High-RAM option.


## Final mode test results summary

| Metric | Result |
| --- | --- |
| Overall test accuracy | **73.21%** (target: 60%) |
| "Normal" class precision / recall | 88.7% / 90.9% |
| "Suicidal" class recall | 66.2% |
| Best parameters (3-fold CV) | max depth 11, learning rate 0.3 (mlogloss 0.772) |

### Training confusion matrix (normalised)
![cm 1](assets/image-1.png)

Each row in the matrix sums up to 100%

### Testing confusion matrix (normalised)
![cm 2](assets/image-2.png)

Each row in the matrix sums up to 100%

**Key takeaways**
- The model separates "Normal" statements from statements showing mental health concerns reasonably well.
- Recall on the "Suicidal" class is the main weakness. About 5% of statements predicted as "Normal" were actually labelled "Suicidal", and "Depression" and "Suicidal" are frequently confused.
- Because the model reads vocabulary only, it can't see the wider context behind a statement.


## Dataset

[Sentiment Analysis for Mental Health](https://www.kaggle.com/datasets/suchintikasarkar/sentiment-analysis-for-mental-health) by Suchintika Sarkar (Kaggle). It combines statements from several public sources, each tagged with one of seven statuses:

`Normal` · `Depression` · `Suicidal` · `Anxiety` · `Stress` · `Bipolar` · `Personality disorder`

- **Size:** 53,044 rows (52,681 after removing 362 rows with missing text)
- **Columns:** `unique_id`, `statement`, `status`
- **Class imbalance:** Normal, Depression and Suicidal make up about 80% of rows

### Files in `data/`

| File | Description |
| --- | --- |
| `Combined Data.csv` | The original Kaggle dataset, included in this repo for convenience. |
| `myAbbreviations.csv` | A custom abbreviation and contraction dictionary I built for text cleaning (for example, expanding slang and short forms, feel free to add more as you see fit). |

The dataset belongs to its original author and is subject to the license and terms on its Kaggle page. It is included here for reproducibility only.


## Methodology
![flowchart](assets/image.png)

1. **Data cleaning:** Removed rows with missing text.
2. **Partitioning:** Used an 80/20 train-test split, stratified by class (42,148 train / 10,533 test).
3. **Text preprocessing:** Lowercasing, then removal of URLs, markdown, `@` handles and non-ASCII characters. Contractions and slang were expanded using the custom dictionary in `data/myAbbreviations.csv`, followed by lemmatisation. Stop words were deliberately kept, because words like "not" change the meaning of a sentence.
4. **Feature engineering:** Unigrams and bigrams, pruned to the 50,000 most frequent terms, then weighted with TF-IDF. The vocabulary and weights were fitted on the training set only and reused on the test set to avoid data leakage.
5. **Class imbalance:** Random oversampling of the training set, so every class has 13,075 samples.
6. **Modelling:** XGBoost multiclass classifier. Grid search over learning rate (0.1, 0.2, 0.3) and max depth (7, 9, 11) with 3-fold stratified cross-validation, scored by multiclass log loss.
7. **Evaluation:** Accuracy, per-class precision and recall, and confusion matrices on the held-out test set.


## Limitations and caveats

- **Label quality:** Labels come from aggregated online sources, not clinical diagnoses.
- **Overlapping vocabulary:** Classes such as Depression and Suicidal share much of their language, which hurts per-class performance.
- **Oversampling risk:** Duplicating minority-class rows can cause overfitting.
- **Limited tuning:** The best parameters sat at the edge of the search grid, so a wider search might do better. Hardware limits prevented this.
- **Text only:** The model has no access to context such as history, tone or other responses.


## Future Work

- Retrain on professionally labelled, localised data (for example, from a university counselling clinic).
- Improve recall for high-risk classes, for example with class-weighted loss or threshold tuning.
- Compare against other approaches, such as logistic regression baselines or transformer embeddings.
- Deploy as a human-in-the-loop triage dashboard, with regular audits of statements predicted as "Normal" and monitoring for model drift.


## Tech Stack

- **Language:** R
- **Methods:** TF-IDF, n-grams, XGBoost, stratified sampling, cross-validation, randomised oversampling
- **Packages:** tm, textstem, xgboost, caret, quanteda, tidyverse, text2vec, ggplot2


## Acknowledgements

- Dataset by [Suchintika Sarkar](https://www.kaggle.com/datasets/suchintikasarkar/sentiment-analysis-for-mental-health) on Kaggle.
- Initial approach referenced from [Mental Health Sentiment Analysis | NLP | ML](https://www.kaggle.com/code/annastasy/mental-health-sentiment-analysis-nlp-ml) by annastasy on Kaggle.


## License

Released under the [MIT License](LICENSE). The dataset has its own license and terms on Kaggle, so please check them before reuse.


## Author

Tan Wei Chin: [GitHub](https://github.com/hippocampusb) | [LinkedIn](https://www.linkedin.com/in/tan-wei-chin-5951341bb)
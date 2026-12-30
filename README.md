# Human activity recognition in older adults (HAR70+)

**Author:** Dang Phi Hung
**ID:** 26195270

This project classifies seven daily activities of 18 older adults (aged 70-95) from two body-worn accelerometers. It compares six machine learning models and studies two questions:

- **RQ1:** How much does a random split of windows overestimate performance, compared with a split by participant?
- **RQ2:** Which way of handling class imbalance best improves the rare activities (shuffling, stairs)?

Individual report for the module CMP6202, Birmingham City University.

## Main results

| Test set | Accuracy | Macro-F1 |
|---|---|---|
| Set A: 4 participants the model has never seen (main result) | 0.961 | 0.652 |
| Set B: random split, participants also appear in training | 0.988 | 0.900 |

Set B looks better because of data leakage: the same people are in the training and test data. Set A is the realistic result. The model recognises walking, standing, sitting and lying well, but not shuffling and stairs.

## Data

HAR70+ (Logacjov and Ustad, 2023), UCI Machine Learning Repository, licence CC BY 4.0: [Link dataset](https://archive.ics.uci.edu/dataset/780/har70)

The data are not stored in this repository. Download them from the link above; there is one CSV file per participant (501 to 518).

## Notebooks

Run them in this order. Each notebook uses files created by the one before it.

| Notebook | What it does |
|---|---|
| `notebooks/01_EDA_raw_data.ipynb` | Checks the raw data and chooses the 4 test participants |
| `notebooks/02_Preprocessing.ipynb` | Makes 2-second windows, 33 features, Set A and Set B |
| `notebooks/03_EDA_features.ipynb` | Explores the training windows of Set A |
| `notebooks/04_Modelling.ipynb` | Baselines, imbalance handling, tuning, final test |

## How to run

1. Put the 18 CSV files in a Google Drive folder.
2. Open a notebook in Google Colab.
3. In the Setup cell, change `RAW_DIR` and `PROJECT_DIR` to your own folders. Use the same `PROJECT_DIR` in all notebooks.
4. Choose Runtime > Run all. Tables are saved in `results/` and figures in `figures/`.

Use a standard Python 3 runtime without GPU. Notebook 4 takes about 2 to 4 hours. It first installs the library versions of the report and stops if a version is wrong. Its first cell explains how to continue if Colab disconnects.

## Where each result of the report comes from

| Report                                                      | Notebook | Section       |
| ----------------------------------------------------------- | -------- | ------------- |
| Section 1.1 (rows, missing values, gaps, class percentages) | 01       | 1.2 to 1.5    |
| Section 2.2 (choice of the 4 test participants)             | 01       | 1.7           |
| Section 2.3 (median shuffling duration)                     | 01       | 1.6           |
| Section 3.3 (segments, windows, purity filter)              | 02       | 2.3 to 2.5    |
| Table 2.1 (windows per class), Set B leakage                | 02       | 2.8, 2.9      |
| Table 3.1 (33 features)                                     | 02       | 2.4           |
| Section 2.3, Figures 2.1, 2.2, 2.3                          | 03       | 3.2, 3.3, 3.4 |
| Figure 4.1 (code), Table 4.1 (model settings)               | 04       | 4.3, 4.4      |
| Figure 4.2 (code), Table 4.2 (seen data)                    | 04       | 4.5           |
| Table 5.1, Figure 5.1                                       | 04       | 4.4           |
| Figure 5.2                                                  | 04       | 4.6           |
| Table 5.2                                                   | 04       | 4.4, 4.8, 4.9 |
| Section 5.3 (tuning)                                        | 04       | 4.9           |
| Section 5.4 (final test)                                    | 04       | 4.10          |

## Reproducibility

- The random seed is 42 everywhere. Five seeds (1, 2, 3, 4, 42) are used for the main comparisons.
- Library versions matter. XGBoost gives clearly different scores with other versions (for example 3.5.0), so notebook 4 installs 3.4.1. All versions are in `requirements.txt`.
- Logistic Regression can change by less than 0.01 between computers, because its solver depends on the matrix routines of the processor. Notebook 4 fixes these routines when Colab allows it, and prints a note when it does not.
- HistGradientBoosting without imbalance handling can change with the number of CPU threads, so notebook 4 uses one thread.

## Use of generative AI

- Claude was used to add notes and to write this README. 
- Gemini was used to check errors/code, suggest code, rewrite code.
- All scores in the report come from my own runs in Google Colab. The full declaration is in Section 1.3 of the report.
# Pulsar Classification CT4101 Machine learning project

## Project overview

This project is intended to investigate if machine learning can differentiate pulsars from non pulsar candidates using eight numerical features from the HTRU2 dataset.

The target variable is 'class'
- 1 represents a pulsar
- 0 represents a non pulsar

The project covers data inspection, preprocessing, model training and evaluation of results. Accuracy, recall and F1 will be used to assess the performance.
  # The Dataset

  Source: UCI Machine learning repository.
  Dataset: https://archive.ics.uci.edu/dataset/372/htru2

  The dataset contains 17,898 observations and eight numerical input features. These describe the mean, standard deviation, skewness and kurtosis of the pulse profile and the DM-SNR curve.

  Class Distribution:
  - Non Pulsar (0): 16,259 observations
  - Pulsar (1): 1,639 observations

    License: Creative commons attribution 4.0 international (CC BY 4.0).

    Citation:
Lyon, R. (2015). HTRU2 [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C5DK6R


## Setup

The verified environment uses **CPython 3.12.14 on Linux**, with the versions in `requirements.txt`. Open a terminal in the project root, which should contain `requirements.txt`, `Pulsar(1).ipynb` and `data/HTRU_2.csv`.

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Linux or macOS:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

## Dataset file

The notebook expects `data/HTRU_2.csv` relative to the project root. Use the supplied CSV or extract `HTRU_2.csv` from the [UCI ZIP](https://archive.ics.uci.edu/static/public/372/htru2.zip) into that folder.

## Project repository

https://github.com/conorlong2002/MLPROJECT

## Running the notebook

Start Jupyter from the project root using the virtual environment's Python.

```powershell
.\.venv\Scripts\python.exe -m notebook "Pulsar(1).ipynb"
```

```bash
.venv/bin/python -m notebook "Pulsar(1).ipynb"
```

Select the Python 3 (ipykernel) kernel from `.venv`, then choose **Kernel → Restart Kernel and Run All Cells**. The notebook also writes `results/nested_cv_defaults.zip` with the fold assignments, predictions and default model metrics.

To verify a clean run from the terminal, execute the command below from the project root. On Windows, replace `.venv/bin/python` with `.\.venv\Scripts\python.exe`. The command writes a separate notebook with the regenerated outputs.

```bash
.venv/bin/python -m nbconvert --to notebook --execute "Pulsar(1).ipynb" --output "Pulsar-verified.ipynb" --ExecutePreprocessor.kernel_name=python3 --ExecutePreprocessor.timeout=600
```

## Evaluation

The notebook preserves the original stratified 80/20 split with seed 42. Earlier versions evaluated the dummy baseline and logistic regression on the 20% partition. The 20% partition had therefore already been inspected. The current experiments and error analysis use the other 14,318 candidates.

The majority-class dummy, logistic regression and random forest share five stratified outer folds. Three inner folds within each outer training split select the learned model, a decision cutoff or a hyperparameter, depending on the experiment. Logistic regression fits its scaler inside the pipeline. The threshold comparison uses the default model settings. The hyperparameter comparison uses the fixed probability cutoff of greater than 0.50. The inner-CV comparison between the two default learned models also uses that fixed cutoff. The feature-group comparison uses default logistic regression and reports both fixed-cutoff F1 and average precision from held-out scores.

### Reproduction check

All 19 code cells ran from a fresh in-process Jupyter kernel on CPython 3.12.14 (Linux) in a newly installed virtual environment. Dependencies passed `pip check`. The verification used an in-process kernel, so the terminal command above is provided as a local run option.

| Model | Default mean outer-fold pulsar F1 | F1 with inner-selected cutoff | F1 with tuned hyperparameter at fixed cutoff |
| --- | ---: | ---: | ---: |
| Majority-class dummy | 0.0000 | — | — |
| Logistic regression | 0.8735 | 0.8845 | 0.8764 |
| Random forest | 0.8816 | 0.8830 | 0.8820 |

The threshold and tuning tables also show precision, recall and error counts. At their inner-selected cutoffs, both models detected 1,091 pulsars and both missed 170. Logistic regression flagged 1,208 candidates with 94 false alarms. Random forest flagged 1,221 with 103 false alarms.

## Assistance declaration
I used ChatGPT to help edit the README and requirements, implement and check the notebook experiments, and revise the results and limitations. See the portfolio assistance declaration for details.

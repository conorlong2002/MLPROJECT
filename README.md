# Pulsar Classification CT4101 Machine learning project

## Project overiew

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
  - Non Pulsar (0): 16,5259 observations
  - Pulsar (1): 1,639 observations

    License: Creative commons attribution 4.0 international (CC BY 4.0).

    Citation:
Lyon, R. (2015). HTRU2 [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C5DK6R


## Setup
Python version: Python 3.12.0

Download the repository and open a terminal in its main folder, create an activate a virtual environment using powershell.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the required packages:

```powershell
python -m pip install -r requirements.txt
```

## Dataset file
The notebook expects `data/HTRU_2.csv`. If the file is missing, download the [UCI ZIP](https://archive.ics.uci.edu/static/public/372/htru2.zip) and extract `HTRU_2.csv` into a folder named `data` beside `Pulsar.ipynb`. Use the CSV from the ZIP as provided.

## Project Repository
https://github.com/conorlong2002/MLPROJECT

## Running the notebook

Start Jupyter from the main project folder


```powershell
jupyter notebook
```
Open 'Pulsar.ipynb', select the project environment as the kernel and run all cells top down.

## Evaluation

The notebook uses a stratified 80/20 train/test split with random_state=42. The majority class dummy baseline, logistic regression and random forest are compared using the same five stratified folds from the training partition. Logistic Regression scales features inside its training pipeline. The table reports mean and standard deviation across the folds for accuracy, precision, recall and F1. Pulsar class F1 is the main comparison metric because the classes are imbalanced. Neither learned model was tuned. The held out test set was used for a seperate logistic regression analysis.

## Assistance declaration
I used ChatGPT to format and clean up my README and requirements file.

    

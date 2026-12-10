# 8245final

## Project

This project implements binary text classification on the released and sanitized Hillary Clinton Email SQLite dataset. The notebook compares:

1. TF-IDF with a Naive Bayes baseline
2. TF-IDF with Truncated SVD and Logistic Regression
3. Standardized TF-IDF with PCA and Logistic Regression

The binary target combines `secret` and `confidential` into `classified`, while `unclassified` remains the negative class.

## Project files

- `final.ipynb` - complete notebook with code, visualizations, metrics, and analysis
- `database.sqlite` - source SQLite dataset
- `instructions.txt` - assignment requirements
- `README.md` - setup and run instructions

## Team participants

- JasperCLim (@JasperCLim)
- Add remaining team member names and student IDs here

## Setup

From the project directory, activate the included virtual environment:

```powershell
.venv\Scripts\Activate.ps1
```

Install or verify dependencies:

```powershell
python -m pip install pandas numpy matplotlib seaborn scikit-learn nbformat jupyter
```

## Run the notebook

Start Jupyter from the project directory:

```powershell
jupyter notebook
```

Open `final.ipynb`, select the Python environment associated with `.venv`, and choose **Run All**.

The notebook automatically uses `database.sqlite` relative to the notebook directory, with a fallback to the project location if needed.

## Label derivation

The SQLite release does not contain a dedicated column with exactly `unclassified`, `secret`, and `confidential`. Classification markings are available in `RawText`, so the notebook derives `classified` when the raw text contains a `SECRET` or `CONFIDENTIAL` marking and `unclassified` otherwise. `RawText` is used only for label derivation; model features come from the subject and extracted body text, preventing the source label text from being used as a training feature.


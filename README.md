# Freight Rate Prediction Challenge

Regression models for freight-rate prediction. The modeling notebook compares ElasticNet, CatBoost, LightGBM, and HistGradientBoosting with five shuffled cross-validation folds, then fits the selected validation blend and a model for the December chart inputs.

## Project files

- `freight-feature-engineering-modeling.ipynb` — model comparison and prediction generation.
- `EDA-freight-rate-prediction.ipynb` — exploratory analysis and generation of the combined cleaned dataset.
- `data/train-test.csv` — labeled training rows.
- `data/validation.csv` — unlabeled validation rows.
- `data/clean-data.csv` — combined cleaned data consumed by the modeling notebook.
- `data/validation-predictions-template.csv` — validation ID template.
- `data/december-chart-inputs.csv` — fixed December inputs; the modeling notebook fills `predicted_rate`.
- `score.py` — validates both prediction files and creates the December chart.
- `validation_predictions.csv` — generated validation predictions.
- `scorer_results/candidate_december.png` — generated December chart.
- `freight-rate-ml-assessment-1-.pdf` — assessment instructions.

## Setup

From the repository root, create and activate a virtual environment, then install the pinned dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Open `freight-feature-engineering-modeling.ipynb` in VS Code, select the `.venv` Python kernel, and run all cells. It reads `data/clean-data.csv`, writes `validation_predictions.csv`, and fills `data/december-chart-inputs.csv`.

To regenerate the cleaned dataset first, run all cells in `EDA-freight-rate-prediction.ipynb`. It combines the training and validation files and writes `data/clean-data.csv`.

## Validate the outputs

Run the scorer from the repository root:

```powershell
python score.py --predictions validation_predictions.csv --december-predictions data/december-chart-inputs.csv
```

The scorer checks the 12,000 validation IDs and the 31 December rows, then creates `scorer_results/candidate_december.png`. Spotter calculates final validation metrics after submission.

## Submission checklist

- GitHub repository with the code, data, dependencies, and run instructions.
- `validation_predictions.csv`.
- A PDF or DOCX report with the validation approach and `scorer_results/candidate_december.png`.
- A 2–3 minute Loom link.

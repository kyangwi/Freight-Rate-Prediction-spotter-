# Freight Rate Prediction Challenge

Candidate: **BWENGE KYANGWI JOSUE**

Regression models for freight-rate prediction. The modeling notebook compares ElasticNet, CatBoost, LightGBM, and HistGradientBoosting with five shuffled cross-validation folds, then generates the required prediction files.

## Project files

- `freight-feature-engineering-modeling.ipynb` ? model comparison and prediction generation.
- `EDA-freight-rate-prediction.ipynb` ? exploratory analysis and generation of the cleaned dataset.
- `data/train_test.csv` ? labeled development data.
- `data/validation.csv` ? unlabeled final validation data.
- `data/clean_data.csv` ? combined cleaned data used by the modeling notebook.
- `data/validation_predictions_template.csv` ? validation ID template from the assessment.
- `data/december_chart_inputs.csv` ? fixed December inputs, filled with `predicted_rate` by the modeling notebook.
- `score.py` ? validates both prediction files and creates the December chart.
- `validation_predictions.csv` ? generated validation predictions.
- `validation-report.docx` ? EDA, split design, model comparison, limitations, and the December chart.
- `loom-script.md` ? 2?3 minute walkthrough script for the required camera-on Loom.
- `scorer_results/candidate_december.png` ? generated December chart.
- `freight-rate-ml-assessment-1-.pdf` ? supplied assessment instructions.

## Setup

From the repository root, create and activate a virtual environment, then install the pinned dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Open `freight-feature-engineering-modeling.ipynb` in VS Code, select the `.venv` Python kernel, and run all cells. It reads `data/clean_data.csv`, writes `validation_predictions.csv`, and fills `data/december_chart_inputs.csv`.

To regenerate the cleaned dataset, run all cells in `EDA-freight-rate-prediction.ipynb`. It combines the training and validation files and writes `data/clean_data.csv`.

## Validate the outputs

Run the scorer from the repository root:

```powershell
python score.py --predictions validation_predictions.csv --december-predictions data/december_chart_inputs.csv
```

The scorer checks the 12,000 validation IDs and the 31 December rows, then creates `scorer_results/candidate_december.png`. Spotter calculates final validation metrics after submission.

## Submission checklist

- Accessible GitHub repository with code, dependencies, and run instructions.
- `validation_predictions.csv` with exactly `load_id,predicted_rate`.
- PDF or DOCX report with the validation approach and the fixed December chart.
- A 2?3 minute Loom recording with camera on, using `loom-script.md` as a guide.

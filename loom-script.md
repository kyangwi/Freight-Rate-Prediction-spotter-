# Loom walkthrough script

Record this as a 2?3 minute video with the camera on. The bracketed cues are visual prompts, not spoken text.

## 0:00?0:20 ? Task and data

[Show the project README and data folder.]

This project predicts freight rates. The labeled development set has 48,000 loads, and the separate final validation set has 12,000 loads with no posted rates. I kept those validation targets out of training and used their load IDs to check the final prediction file.

## 0:20?0:55 ? EDA and cleaning

[Show the EDA notebook's missing-value and weight checks.]

The data covers all of 2025, with 72 pickup cities, 72 delivery cities, and three equipment types. I found no duplicate load IDs or duplicate rows. Some weights were negative: 292 training and 145 validation values. Their magnitudes and rate distributions looked similar to positive weights, so I treated the signs as collection errors and used absolute values. Weight and market index also had missing values, which EDA filled with their combined-data medians. Posted rate had a long upper tail; I kept the large values because they were plausible freight loads.

## 0:55?1:45 ? Validation and model choice

[Show the model comparison table in the modeling notebook.]

I used five-fold shuffled KFold with random state 42 on the 48,000 labeled rows. ElasticNet was the baseline at MAE 139.79. CPU CatBoost reached 79.94, and CPU LightGBM reached 81.79. A 60/40 CatBoost-LightGBM blend gave the lowest observed MAE, 78.32. I used CPU CatBoost because the GPU run produced nearly constant predictions and MAE around 1,058, while the same settings on CPU scored about 81.

## 1:45?2:25 ? Outputs and limits

[Show validation_predictions.csv, then scorer_results/candidate_december.png.]

The selected blend was refit on all labeled loads and generated one positive prediction for each of the 12,000 validation IDs. For the December chart, the input has fewer features, so I trained a separate CatBoost model using only pickup, delivery, distance, equipment, weight, and date. The provided scorer validates both outputs and creates this chart. We cannot measure final validation error because those posted rates are not supplied. The blend score is cross-validation, and its weight was selected from those same out-of-fold predictions.

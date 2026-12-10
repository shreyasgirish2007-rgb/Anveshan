# Team Anveshan

This repository contains the Team Anveshan prediction pipeline, methodology note, and the generated submission and run summary.

## Run

Use Python 3 and install the pinned packages in `requirements.txt`. Place the challenge's `training_data.csv` and `test_data.csv` beside `pipeline.py`, then run:

```powershell
python pipeline.py
```

The script writes `Anveshan.csv` and `summary.json`.

## Data handling

The training and test datasets are intentionally excluded. `.gitignore` excludes `Data_sets`, `datasets`, `training_data.csv`, and `test_data.csv`.

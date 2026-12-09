# Water Potability Prediction

This educational project estimates the recorded **Potability** label from nine
physicochemical measurements in the uploaded `dataset/water_potability.csv`.
Class 0 means non-potable and class 1 means potable.

The training command validates the CSV, profiles missing data and IQR outliers,
compares original and derived features, and tunes five classifiers. The
stratified 80/20 split and five-fold training CV use seed 42. Each training fold
learns its own median imputation and standardization and can use SMOTE. A
majority-class dummy classifier provides a baseline. Macro F1 and ROC-AUC on
training CV select the model. The SVC search evaluates C values 0.1 and 1 for
the linear kernel and 0.1, 1, 10, and 100 for RBF. SVC probability calibration
runs after selecting its search configuration.

## Run locally

Use Python 3.12 with the pinned dependencies below. The saved model and results
are included. Retrain when changing scikit-learn or XGBoost versions.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q
python -m streamlit run app.py
```

In VS Code on Windows, open a PowerShell terminal in the project directory.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m streamlit run app.py
```

## Reproduce the analysis

Run `python -m src.train_model` from the project root. Use `--iterations` to
adjust the randomized search budget and `--jobs` to control parallelism.
Open `notebooks/water_potability_analysis.ipynb` in Jupyter or VS Code with
the project environment selected and run all cells to reproduce the analysis.

The pipeline and its metadata are in `models/`. The training run writes
comparison tables, detailed evaluation metrics, feature rankings, a summary,
and figures to `results/`. The dashboard reads these local files and serves
single predictions and downloadable batch predictions. Batch files need the
nine case-sensitive column names listed on the upload page.

If the CSV or model is missing, restore the original CSV into `dataset/` and
run the training command. If dependency installation fails, verify the Python
version and use a clean virtual environment. If a CSV upload fails, check the
header and ensure that all nine measurements are finite numeric values.

## Limitations

The model is for educational use. Drinking water safety requires certified
laboratory testing and applicable standards. The dataset can omit pathogens,
heavy metals and other hazards. Assessing transfer to other sources would
require independent samples representing their geography and collection dates.

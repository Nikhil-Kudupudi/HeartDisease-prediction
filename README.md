# Heart Disease Prediction

A collection of machine-learning experiments that classify the presence of heart disease from clinical attributes (age, sex, chest pain type, resting blood pressure, cholesterol, max heart rate, etc.). Most of the work lives in Jupyter notebooks; the repo also contains an unfinished MySQL CSV loader and a placeholder Flask app.

This is a personal learning project. There is no designated "final" model and no scores are recorded in the repo; open the notebooks to see each experiment's output.

## Datasets

| File | Rows | Label column | Used by |
|------|------|--------------|---------|
| `datasets/heart.csv` | 303 | `target` | `ipynbfiles/Heart Disease Prediction.ipynb` |
| `datasets/cleve.csv` (Cleveland) | 305 | `num` | all other notebooks |

## Notebooks (`ipynbfiles/`)

| Notebook | Content |
|----------|---------|
| `Heart Disease Prediction.ipynb` | Main walkthrough: EDA with Plotly/Seaborn, then Decision Tree and KNN (also exported as `Heart Disease Prediction.py`) |
| `Allmodels.ipynb` | Side-by-side comparison: Decision Tree, Naive Bayes, Gradient Boosting, KNN, Logistic Regression, Random Forest, XGBoost |
| `Decision_tree`, `Knn`, `Logistic regression`, `Naive Bayes`, `SvM` | One model per notebook |
| `HRFLM` | Hybrid Random Forest + Logistic Regression |
| `GBDT+LR`, `XGBOOST+LR` | Boosted-tree + Logistic Regression hybrids |

## Tech stack

| Area | Tools |
|------|-------|
| Modelling | scikit-learn, XGBoost |
| Data / plotting | pandas, NumPy, Matplotlib, Seaborn, Plotly, Cufflinks |
| Notebooks | Jupyter |
| Data loader (WIP) | `mysql-connector-python`, `python-dotenv` |
| Web (stub) | Flask |

## Project structure

```
datasets/            heart.csv, cleve.csv
ipynbfiles/          experiment notebooks
Heart Disease Prediction.py   script export of the main notebook
src/                 database.py, loadData.py, exception.py, logger.py (MySQL loader, WIP)
app.py               bare Flask app, no routes
pyproject.toml       package metadata
```

## Setup and run

`pyproject.toml` only declares the loader/Flask dependencies, so install the notebook libraries yourself:

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install jupyter pandas numpy scikit-learn xgboost matplotlib seaborn plotly cufflinks
pip install -e .          # optional: flask, mysql-connector-python, python-dotenv
jupyter notebook ipynbfiles/
```

Run notebooks from a location where the relative dataset paths resolve; check the `read_csv` cell at the top of each notebook. The exported `Heart Disease Prediction.py` has a hard-coded local Windows path and needs editing before it will run.

## Configuration

Copy `.env.example` to `.env` and set:

- `DB_NAME`
- `DATASET_FOLDER`

These are used only by the MySQL loader in `src/`.

## Known limitations / next steps

- No tests, CI, or `requirements.txt`; ML dependencies are not declared in `pyproject.toml`.
- Notebooks overlap heavily and there is no summary of results or a chosen best model.
- `src/loadData.py` is incomplete (its `__main__` calls an undefined `createTabletoDB`), and `src/database.py` hard-codes local MySQL credentials; move them to environment variables.
- `app.py` defines no routes, so there is no model serving yet.
- Checkpoint notebook copies are committed alongside the originals.

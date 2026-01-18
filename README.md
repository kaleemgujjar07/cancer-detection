# Breast Cancer Classification Notebook

This repository contains a Jupyter notebook that performs a simple breast cancer classification workflow (data loading, preprocessing, exploratory plots, scaling, train/test split, and a Logistic Regression model).

## Notebook
- The notebook: `cancer.ipynb`.
- It was authored to run in Google Colab (uses `drive.mount`) but can also run locally if `data.csv` is present in the notebook folder.

## Dependencies
Install required Python packages (created from the notebook imports):

- pandas
- numpy
- seaborn
- scikit-learn

To install the dependencies:

```bash
python -m venv venv
venv\Scripts\activate    # Windows
# or: source venv/bin/activate  # macOS / Linux
pip install -r requirements.txt
```

## Data
Place `data.csv` in the same folder as the notebook, or mount your Google Drive in Colab and update the path accordingly.

## Run
Open `cancer.ipynb` with Jupyter or upload it to Colab and run the cells.

## Notes
- The notebook uses `StandardScaler` and `LogisticRegression` from scikit-learn.
- Some columns may have zero variance; the notebook warns if that occurs.


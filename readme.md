# Breast Cancer Dashboard

An interactive Streamlit dashboard for exploring a breast cancer patient dataset. It provides cohort summaries, clinical filters, descriptive charts, and downloadable filtered data.

The repository also includes a Jupyter notebook with exploratory data analysis (EDA), including data cleaning, feature engineering, univariate analysis, bivariate analysis, and survival-duration analysis.

## Project files

- `app.py` - Interactive Streamlit dashboard.
- `Breast_Cancer .csv` - Bundled dataset used by the dashboard by default.
- `breastcancer .ipynb` - Jupyter notebook containing the original exploratory analysis.
- `requirements.txt` - Python dependencies.
- `.streamlit/config.toml` - Streamlit configuration.

## Dashboard features

- Load the bundled CSV or upload another CSV from the sidebar.
- Filter records by status, age group, tumor-size category, and additional clinical fields.
- View cohort metrics such as:
  - Total records
  - Alive and dead counts
  - Mean and median survival months
  - Average positive-node ratio
- Explore status, survival-month, age-group, tumor-size, and node-involvement distributions.
- Compare survival months across status, stage, grade, race, hormone receptor status, and other fields.
- Inspect the filtered records in a table and download them as CSV.

## Dataset

The bundled dataset contains 4,024 rows and 16 columns. It has one exact duplicate row, which the dashboard removes during loading.

The source columns include:

- Age
- Race
- Marital Status
- T Stage
- N Stage
- 6th Stage
- Differentiation
- Grade
- A Stage
- Tumor Size
- Estrogen Status
- Progesterone Status
- Regional Node Examined
- Regional Node Positive (spelled `Reginol Node Positive` in the bundled CSV)
- Survival Months
- Status

Column names are normalized to lowercase with underscores for use by the dashboard. For example, `Tumor Size` becomes `tumor_size`.

## Data processing

The dashboard applies the following processing steps:

1. Loads the bundled CSV or an uploaded replacement.
2. Removes exact duplicate rows.
3. Normalizes column names.
4. Creates age groups:
   - `<=40`
   - `41-50`
   - `51-60`
   - `61-69`
5. Creates tumor-size categories:
   - `Small`: 0-20
   - `Medium`: over 20 through 50
   - `Large`: over 50
6. Calculates `positive_node_ratio` from positive nodes divided by examined nodes.
7. Combines estrogen and progesterone status into `hormone_receptor_status`.

The positive-node ratio is bounded to 0-1. Undefined ratios, including division by zero, are set to `0.0`.

## Setup

### 1. Create and activate a virtual environment

From the project folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The app requires Streamlit, pandas, NumPy, and Plotly.

## Run the dashboard

```bash
streamlit run app.py
```

Streamlit will print a local URL, usually `http://localhost:8501`, which can be opened in a browser.

## Run the notebook

Install Jupyter or JupyterLab in the virtual environment:

```bash
python -m pip install jupyter
jupyter notebook "breastcancer .ipynb"
```

The notebook uses matplotlib and seaborn in addition to the dependencies listed in `requirements.txt`, so install those packages before running it:

```bash
python -m pip install matplotlib seaborn
```

## Using another CSV

The dashboard accepts an uploaded CSV from the sidebar. Uploaded files should contain compatible column names and values. The dashboard recognizes:

- `reginol_node_positive`
- `regional_node_positive`
- `regional_nodes_positive`

for the positive-node count column.

## Important notes

- The dashboard is intended for exploratory analysis of the supplied dataset.
- It does not provide diagnosis, prognosis, treatment recommendations, or other clinical guidance.
- Summary statistics and charts describe the current filtered cohort and should not be interpreted as causal results.
- The bundled CSV has a misspelled positive-node column (`Reginol Node Positive`). The dashboard handles this spelling and also accepts corrected variants.



https://github.com/user-attachments/assets/a35be3cb-c395-4e3c-b141-747536f58996



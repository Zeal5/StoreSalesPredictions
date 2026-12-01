# Store Sales -- Time Series Forecasting

In this project I explore and forecast daily sales for
Corporación Favorita grocery stores in Ecuador. The project uses the
**Store Sales -- Time Series Forecasting** dataset from Kaggle.

The project covers data inspection and cleaning, exploratory data
analysis, time-series feature engineering, model development, recursive
forecasting, and model benchmarking.

## Project objective

The objective is to investigate historical retail sales patterns and use
historical sales and related information to predict future daily sales.

The target variable is `sales`. This is a regression and time-series
forecasting.

## Dataset

The data comes from the Kaggle competition:

[Store Sales -- Time Series
Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data)

The notebook expects the following CSV files:

-   `train.csv`
-   `test.csv`
-   `stores.csv`
-   `oil.csv`
-   `holidays_events.csv`
-   `transactions.csv`

### Expected directory structure

Run the notebook with the repository root as the working directory.
Place the extracted CSV files in `store_sales/data/`:

``` text
repository/
├── StoreSales-Copy1.ipynb
├── README.md
└── store_sales/
    └── data/
        ├── train.csv
        ├── test.csv
        ├── stores.csv
        ├── oil.csv
        ├── holidays_events.csv
        └── transactions.csv
```

**Important:** Extract the downloaded ZIP archives and place the CSV
files in this directory before running the notebook. The notebook reads
the CSV files directly from `store_sales/data/`. only train.csv and transactions.csv are accepted as train.csv.zip and transactions.csv.zip

## Requirements

-   Python 3.10 or newer
-   Jupyter Notebook or JupyterLab
-   Sufficient memory and disk space for the full training dataset and
    tree-based models. These were run on 32Gb.

The notebook uses the following Python libraries:

-   NumPy
-   pandas
-   Matplotlib
-   Seaborn
-   scikit-learn
-   LightGBM
-   statsmodels
-   PyArrow (for Parquet files)
-   Jupyter

## Setup and installation

### 1. Clone the repository

``` bash
git clone <https://github.com/Zeal5/StoreSalesPredictions>
cd <https://github.com/Zeal5/StoreSalesPredictions>
```


### 2. Create and activate a virtual environment

Linux:

``` bash
python -m venv .venv
source .venv/bin/activate
```


### 3. Install dependencies

``` bash
uv pip install --upgrade pip
uv pip install -r requirements.txt
OR
uv pip install numpy pandas matplotlib seaborn scikit-learn lightgbm statsmodels pyarrow jupyter
```

### 4. Download and prepare the dataset For this repo the datasets are already uploaded (Optional)

1.  Open the [Kaggle competition data
    page](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data).
2.  Download the competition dataset.
3.  Extract the ZIP archives.
4.  Create the directory `store_sales/data/` in the repository root if
    it does not already exist.
5.  Place all six required CSV files inside `store_sales/data/`.

Check that the directory and filenames match the structure shown above.

### 5. Launch Jupyter

From the repository root, run:

``` bash
jupyter notebook
```

Open `store_sales_notebook.ipynb`.

### 6. Run the notebook

Run the notebook cells **from top to bottom**, in their existing order.

The notebook:

1.  Loads the competition CSV files.
2.  Inspects the data and performs exploratory analysis.
3.  Prepares and merges the supporting datasets.
4.  Saves prepared training and test data as Parquet files in
    `store_sales/data/clean_data/`.
5.  Creates historical lag, rolling-average, calendar, and
    payday-related features.
6.  Trains and evaluates Decision Tree, Random Forest, and LightGBM
    models for Kaggle submissions.
7.  Generates recursive forecasts for the competition test period.
8.  Runs a final chronological recursive benchmark comparing five model
    configurations: Decision Tree, Random Forest RF1, RF3, RF5, and
    LightGBM.

**Do not skip the earlier cells when running the final benchmark.** The
benchmark depends on data preparation and feature-engineering variables
created earlier in the notebook.

## Modelling and evaluation

The notebook develops and compares the following tree-based models:

-   Decision Tree Regressor
-   Random Forest Regressor (three configurations: RF1, RF3, RF5)
-   LightGBM Regressor

The final benchmark reserves the last 16 days of the labelled training
period for chronological validation. Models are trained using data
before the validation period. Validation predictions are generated
recursively: predictions for one day are added to the sales history used
to construct lag and rolling features for subsequent days.

The benchmark reports:

-   **MAE** -- mean absolute error
-   **RMSE** -- root mean squared error
-   **RMSLE** -- root mean squared logarithmic error
-   **R²** -- coefficient of determination

For the Kaggle competition, RMSLE is the primary competition metric.
Lower MAE, RMSE, and RMSLE values indicate smaller errors; higher R²
indicates that the model explains more of the variation in the target.

The local validation results are calculated on the notebook's held-out
dates. They should not be expected to match Kaggle's public or private
leaderboard scores, which are calculated on Kaggle's separate test
labels.

## Generated files

When the relevant notebook cells are executed, the project writes
generated files under `store_sales/data/`, including:

-   `clean_data/train_clean.paraquet` -- prepared training data used by
    later notebook cells.
-   `clean_data/test_clean.parquet` -- prepared test data used by later
    notebook cells.
-   `submission_decision_tree.csv` -- Decision Tree Kaggle submission.
-   Random Forest and LightGBM submission CSV files generated by their
    respective experiment cells.
-   `model_experiment_summary.csv` -- summary of model submission
    experiments.
-   `benchmark_results.csv` -- final local benchmark metrics.


## Reproducibility notes

-   Run the notebook from the repository root so that the relative data
    path `store_sales/data/` resolves correctly.
-   Use the exact competition dataset files listed above.
-   Execute cells in order, preferably using **Kernel → Restart & Run
    All**, to ensure variables are created consistently.
-   The notebook creates a `clean_data` directory and writes
    intermediate Parquet files there.
-   Model training and recursive forecasting can take time, particularly
    for Random Forest configurations with many trees and large samples.
-   The results depend on the dataset version, library versions,
    hardware, and model settings.

## Repository contents

  -----------------------------------------------------------------------
  File / directory                    Description
  ----------------------------------- -----------------------------------
  `StoreSales-Copy1.ipynb`            Main notebook containing data
                                      analysis, feature engineering,
                                      modelling, forecasting, and
                                      benchmarking

  `store_sales/data/`                 Required Kaggle CSV files and
                                      generated intermediate/output files

  `README.md`                         Project overview and instructions
                                      for setup and execution (This File)
  -----------------------------------------------------------------------

## Total time takes
The notebook takes aound 20-25min.

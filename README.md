# Advertising Sales Prediction Using Machine Learning

## Project Overview
This project predicts product sales from advertising expenditure across three channels: TV, Radio, and Newspaper. It demonstrates an end-to-end regression workflow using Python and common data science libraries.

## Dataset
- **File:** `Advertising.csv`
- **Rows:** 200
- **Columns:** `TV`, `Radio`, `Newspaper`, and `Sales`, plus an exported index column that is removed during preprocessing.
- **Target variable:** `Sales`
- **Features:** Advertising expenditure on TV, Radio, and Newspaper.

## Workflow
1. Import Python libraries and load the dataset.
2. Inspect the data, summary statistics, missing values, and duplicates.
3. Clean the dataset and remove the exported index column.
4. Perform exploratory data analysis and visualize distributions, correlations, and feature relationships.
5. Split the data into training and test sets.
6. Train and compare Linear Regression, Ridge Regression, and Random Forest regression models.
7. Evaluate models using MAE, RMSE, R-squared, and cross-validation.
8. Examine prediction errors, model coefficients, and feature importance.
9. Run an illustrative advertising-spend scenario and predict sales for a sample campaign.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Repository Structure
```text
Advertising-Sales-Prediction/
├── Advertising_Sales_Prediction.ipynb
├── Advertising.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run
1. Clone or download this repository.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open `Advertising_Sales_Prediction.ipynb` and run the cells in order.

Keep `Advertising.csv` in the same folder as the notebook.

## Evaluation Metrics
- **MAE:** Mean Absolute Error
- **RMSE:** Root Mean Squared Error
- **R-squared:** Coefficient of determination

The notebook calculates the metrics from the supplied dataset when executed. Results may depend on the train/test split and model settings.

## Disclaimer
The advertising-spend scenario is an illustrative model-based estimate, not a guarantee of business outcomes. Feature importance and regression coefficients describe relationships in this dataset and should not automatically be interpreted as causal effects.

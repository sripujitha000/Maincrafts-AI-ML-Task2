# Maincrafts Technology — AI & Machine Learning Task 2

## Feature Engineering, Model Optimization & Performance Comparison

This project uses the California Housing dataset to compare three regression models for house-value prediction:

- Linear Regression
- Ridge Regression
- Decision Tree Regressor

## Deliverables

- `AI_ML_Task2_Model_Comparison.ipynb` — notebook for data inspection, preprocessing, model training, RMSE/R² comparison, and visualizations.
- `AI_ML_Task2_Methodology_Report.pdf` — methodology and evaluation report.

## Run the notebook

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

Start Jupyter:

```bash
jupyter notebook
```

Open `AI_ML_Task2_Model_Comparison.ipynb` and run all cells from top to bottom. The California Housing dataset may need to be downloaded on first use.

## Evaluation notes

The notebook uses an 80/20 train-test split and fits StandardScaler within each model pipeline, so scaling statistics are learned from the training data only. It compares models using test-set RMSE (lower is better) and R² (higher is generally better).

**Before final submission:** execute the notebook, verify the displayed metrics and plots, and complete the report's results/conclusion section using the actual run output. The submitted notebook file is a prepared implementation and does not contain execution outputs yet.

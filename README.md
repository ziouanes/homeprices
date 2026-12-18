# Home Prices - Multiple Linear Regression

Lab work (TP) on multiple linear regression: a small housing dataset is cleaned, explored with scatter plots and used to train a scikit-learn model that predicts a house price from its area, number of bedrooms and age.

## Contents

| File | Description |
| --- | --- |
| `homeprices.csv` | Dataset of 6 houses |
| `TP_Regression.ipynb` | Jupyter notebook with the full exercise |

### Dataset columns

| Column | Description |
| --- | --- |
| `area` | Living area in square feet |
| `bedrooms` | Number of bedrooms (one value is missing) |
| `age` | Age of the house in years |
| `price` | Sale price in US dollars (target) |

## What the Notebook Does

The notebook is organized in three parts:

1. **Data exploration and preprocessing**: loads `homeprices.csv` with pandas and fills the missing `bedrooms` value with the (floored) median.
2. **Model building and training**: uses `area`, `bedrooms` and `age` as features and `price` as the target, and fits a `LinearRegression` model of the form `price = m1 * area + m2 * bedrooms + m3 * age + b`.
3. **Evaluation and prediction**:
   - prints the coefficients (`m1`, `m2`, `m3`) and the intercept (`b`);
   - predicts the price of two new houses (3000 sq ft, 3 bedrooms, 40 years old; 2500 sq ft, 4 bedrooms, 5 years old);
   - plots *Area vs Price* and *Age vs Price* with matplotlib.

The analysis notes that price has a clear positive linear relationship with area, and a negative but more scattered relationship with age.

## Tech Stack

- Python 3
- Jupyter Notebook
- pandas
- scikit-learn
- matplotlib

## Getting Started

```bash
pip install pandas scikit-learn matplotlib notebook
jupyter notebook TP_Regression.ipynb
```

Keep `homeprices.csv` in the same folder as the notebook, then run the cells in order.

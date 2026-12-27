# House Price Prediction

Predicts the sale price of houses in Ames, Iowa from their features, and shows which features are related to price.

**Result:** the tuned Gradient Boosting model reached a test R² of 0.918 (cross-validation 0.881).

![Test R² by model](images/model_comparison.png)

## Key findings
- Overall quality has a particularly strong relationship with sale price.
- Larger living area, basement and garage are also linked to higher prices.
- Average price varies substantially between neighborhoods.
- Gradient Boosting scored well above Linear Regression (0.918 vs 0.687).

## Dataset
1,460 houses and 81 columns. The target is `SalePrice`.
The data file is not included. Place it in this folder as `data.csv`.

## Approach
- Exploratory data analysis (univariate, bivariate and correlation)
- Missing value and outlier handling
- One-hot, ordinal and label encoding; scaling of selected features
- 80/20 train-test split and comparison of 7 regression models
- Hyperparameter tuning with GridSearchCV

## Results (test set)
| Model | R² |
|---|---|
| Gradient Boosting | 0.918 |
| Gradient Boosting (tuned, final model) | 0.918 |
| Bagging | 0.873 |
| Random Forest (tuned) | 0.855 |
| Random Forest | 0.859 |
| XGBoost | 0.825 |
| Decision Tree | 0.781 |
| Linear Regression | 0.687 |
| SVR | -0.060 |

The final model's parameters were chosen by cross-validation on the training data. Its mean 5-fold cross-validation R² is 0.881.

## Limitations
- Training R² (0.989) is higher than test R² (0.918), which indicates some overfitting.
- Some preprocessing was fitted before the train-test split.
- Results come from a single train-test split.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook House_price_prediction.ipynb
```

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost

## Project structure
```
house-price-prediction/
├── images/model_comparison.png
├── House_price_prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

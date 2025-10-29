# Product Price Prediction

## Project Overview
This project aims to predict **product prices** based on **product cost** using a linear regression model.  
The goal is to provide an accurate, data-driven estimate of product prices for better pricing strategies and business decisions.

---

## Dataset
The dataset contains the following columns:

| Column Name        | Description |
|-------------------|-------------|
| Product_ID         | Unique identifier for each product |
| Product_Name       | Name of the product |
| Product_Category   | Category to which the product belongs |
| Product_Cost       | Cost of the product (used as feature) |
| Product_Price      | Selling price of the product (target) |

---

## Data Analysis
- Correlation between **Product_Cost** and **Product_Price**: **0.91**  
  - Indicates a strong positive relationship; as cost increases, price generally increases.
- Scatter plots suggest a generally linear relationship between cost and price.

---

## Model
- **Algorithm:** Linear Regression
- **Feature:** Product_Cost
- **Target:** Product_Price
- **Training:** Model trained on 80% of the dataset and tested on 20%.

---

## Model Performance

### Test Set Metrics
| Metric | Value |
|--------|-------|
| MSE    | 9.684 |
| RMSE   | 3.112 |
| MAE    | 2.275 |
| R²     | 0.822 |

- Predictions are accurate with small errors (~2–3 price units).  
- The model explains 82% of the variance in product prices.

### Cross-Validation
- R² scores per fold: [0.708, 0.713, 0.797, 0.920, 0.711] 
- **Average R²:** 0.77  
- Confirms the model generalizes well to unseen data.

---

## Visualizations
- **Actual vs Predicted Prices:** Points closely follow the diagonal line, indicating accurate predictions.  
- **Residuals Plot:** Residuals are randomly scattered, supporting the linear regression assumption.

---

## Conclusion
- **Linear regression** using product cost is a strong predictor of price.  
- The model performs well, but around 18–23% of variation is unexplained, likely due to factors like category, brand, or market demand.  
- Future improvements could include:
  - Adding additional features (Product_Category, brand, demand metrics).  
  - Exploring polynomial or non-linear models for better accuracy.  

---

## Key Insights
- Product cost is highly predictive of price; businesses can use this model to estimate prices quickly.  
- The model can serve as a baseline for more complex pricing strategies.

---

## Requirements
- Python 3.x  
- Libraries: pandas, numpy, scikit-learn, matplotlib

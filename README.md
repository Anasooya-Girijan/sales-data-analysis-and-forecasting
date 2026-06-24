# Sales Data Analysis and Forecasting

## Project Overview

This project analyzes the Sample Superstore sales dataset to identify sales trends, regional performance, category performance, profitability drivers, and future sales forecasts using machine learning techniques.

The project follows the complete data science workflow:

- Data Cleaning
- Data Preparation
- Exploratory Data Analysis (EDA)
- Data Visualization
- Predictive Modeling
- Business Insights & Reporting


## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook
- Git & GitHub


## Dataset

Dataset Used: Sample Superstore Dataset

The dataset contains information about:

- Orders
- Customers
- Products
- Sales
- Profit
- Discounts
- Regions
- Categories


## Data Cleaning

The following cleaning steps were performed:

- Loaded the raw dataset
- Checked data types
- Converted date columns to datetime format
- Checked for missing values
- Checked for duplicate records
- Created Year and Month features for time-based analysis


## Exploratory Data Analysis

Several visualizations were created to understand sales patterns and business performance.

### Visualizations

1. Monthly Sales Trend
2. Sales by Region
3. Sales by Category
4. Profit by Category
5. Top 10 Products by Sales
6. Correlation Matrix of Sales Metrics
7. Actual vs Predicted Sales
8. Sales Forecast for Next 12 Months


## Key Business Insights

- November recorded the highest sales.
- February recorded the lowest sales.
- The Technology category generated the highest sales revenue.
- The West region generated the highest overall sales.
- Canon imageCLASS 2200 Advanced Copier was the top-selling product.
- Higher discounts negatively impacted profitability.
- Sales and Profit showed a moderate positive correlation.


## Machine Learning Model

A Linear Regression model was developed to forecast future sales trends.

### Model Workflow

- Monthly sales aggregation
- Feature engineering
- Train-test split
- Linear Regression training
- Model evaluation
- Future sales forecasting

### Model Performance

- Mean Absolute Error (MAE): 20460.74244429802
- R² Score: -1.630512243911368

The model identified an overall upward sales trend. However, sales fluctuations reduced prediction accuracy, indicating that more advanced forecasting techniques could improve performance.


## Future Forecast

The model predicts a gradual increase in sales over the next 12 months.

Forecasted sales increase from approximately:

- Month 49: $76385.373308
- Month 60: $87279.579069

These forecasts represent general trends rather than exact future values.


## Project Structure

```text
SALES_ANALYSIS_PROJECT

├── dataset
│   ├── Sample-Superstore.csv
│   └── cleaned_superstore.csv

├── notebook
│   └── Sales_Data_Analysis.ipynb

├── images
│   ├── monthly_sales_trend.png
│   ├── sales_by_region.png
│   ├── sales_by_category.png
│   ├── profit_by_category.png
│   ├── top_products.png
│   ├── correlation_heatmap.png
│   ├── actual_vs_predicted_sales.png
│   └── sales_forecast_next_12_months.png

├── report
│   └── Sales_Analysis_Report.pdf

└── README.md
```


## Conclusion

This project successfully analyzed historical sales data and identified important business trends through data visualization and statistical analysis.

A Linear Regression model was developed to forecast future sales trends. While the model captured an overall increase in sales, future improvements may include:

- ARIMA Forecasting
- Facebook Prophet
- Seasonal Analysis
- Advanced Machine Learning Models


## Author

Anasooya A G

Data Science Internship Project
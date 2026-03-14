# 🏡 Real Estate Price Prediction and Market Analysis

## Project Overview

This project analyzes a real estate dataset containing over **6,000 property listings** to understand the factors that influence housing prices and to build machine learning models capable of predicting property closing prices.

Using techniques from **data cleaning, exploratory data analysis (EDA), feature engineering, and machine learning**, this project identifies key variables that drive property values and evaluates predictive models for real estate price estimation.

The final outcome includes:

- Insights into housing market trends
- Predictive models for estimating house prices
- Visualization of key market indicators
- An interactive dashboard for exploring housing data

---

# 📊 Dataset

The dataset contains **6,019 real estate listings** with **46 variables**, including:

### Property Characteristics
- Bedrooms
- Bathrooms
- Square footage
- Lot size
- Year built
- Garage capacity
- Basement information

### Location Information
- City
- County
- State

### Market Variables
- Listing price
- Closing price
- Days on market
- Listing date
- Closing date

### Financial Information
- Tax amount
- Assessment value

The target variable used for prediction is:

```
Price - Closed
```

which represents the **final sale price of the property**.

---

# 🎯 Project Objectives

The main objectives of this project are:

1. Identify the key factors that influence house prices.
2. Explore patterns and trends in the housing market.
3. Build machine learning models to predict property closing prices.
4. Compare multiple models to determine the most accurate approach.
5. Present insights through visualizations and dashboards.

---

# 🧹 Data Cleaning

The raw dataset required extensive preprocessing before analysis.

Key cleaning steps included:

- Removing unnecessary or redundant columns
- Handling missing values
- Converting incorrect data types
- Cleaning financial columns stored as text
- Removing invalid values such as infinite values
- Standardizing column names

After cleaning, the dataset retained only the most relevant features for analysis and modeling.

---

# ⚙️ Feature Engineering

Several new features were created to improve model performance and extract deeper insights.

### Price Difference
Difference between listing price and closing price.

```
Price_Diff = Price - Closed - Price - List
```

### Price per Square Foot

```
Price_per_SqFt = Price - Closed / SqFtTotFn
```

### House Age

```
House_Age = Sale_Year - Year Built
```

### Time to Sell

```
Time_to_Sell = Date - Closed - Date - MLS List
```

These engineered features help capture important aspects of property value and market behavior.

---

# 📈 Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to understand relationships between features and house prices.

Key visualizations include:

- Distribution of closing prices
- Price vs square footage
- Average price by city
- Average price by property type
- Days on market distribution
- Garage availability vs price
- House age vs price
- Correlation heatmap

These visualizations helped identify strong relationships between property characteristics and price.

---

# 🤖 Machine Learning Models

Three regression models were trained and evaluated:

### Linear Regression
Used as a baseline model to understand linear relationships between features and house prices.

### Random Forest Regressor
A tree-based ensemble model capable of capturing nonlinear relationships and interactions between features.

### Gradient Boosting Regressor
A boosting-based model that builds trees sequentially to improve prediction accuracy.

---

# 📊 Model Evaluation

Models were evaluated using the following metrics:

### Mean Absolute Error (MAE)
Average difference between predicted and actual house prices.

### Root Mean Squared Error (RMSE)
Penalizes large prediction errors more heavily.

### R² Score
Measures how well the model explains variation in house prices.

Example model comparison:

| Model | MAE | RMSE | R² |
|------|------|------|------|
| Linear Regression | Baseline | Baseline | Baseline |
| Random Forest | Improved | Improved | Strong |
| Gradient Boosting | Best | Best | Highest |

Tree-based models significantly outperformed linear regression.

---

# 🔍 Feature Importance

Feature importance analysis revealed the most influential predictors of house prices.

Top features included:

1. Square Footage (SqFtTotFn)
2. Location (City)
3. Number of Bedrooms
4. Lot Size
5. Garage Capacity
6. House Age

These results align with well-known real estate principles that **property size and location are the primary drivers of housing prices**.

---

# 💡 Business Insights

Several important insights were derived from the analysis.

### Property Size Drives Price
Square footage is the strongest predictor of house prices.

### Location Matters
Certain cities consistently show higher property values due to local demand.

### Structural Features Increase Value
Bedrooms, bathrooms, and garage capacity positively influence house prices.

### Market Dynamics Affect Sales
Homes with longer days on market often require price adjustments.

### Predictive Models Can Support Pricing Decisions
Machine learning models can help real estate professionals estimate property values more accurately.

---

# 📊 Visualization Dashboard

An interactive dashboard was developed to allow users to explore housing data and market trends.

Dashboard features include:

- Key market indicators
- Price distribution visualization
- Price vs square footage analysis
- Average price by city
- Average price by property type
- Model performance comparison
- Feature importance visualization

The dashboard enables interactive exploration of the dataset and machine learning results.

---

# 🛠️ Technologies Used

Python libraries used in this project:

- Pandas – data manipulation
- NumPy – numerical operations
- Matplotlib – data visualization
- Seaborn – statistical visualization
- Scikit-learn – machine learning models
- Streamlit – dashboard development

---

# 📂 Project Structure

```
real-estate-price-prediction/
│
├── data/
│   └── cleaned_real_estate.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── dashboard/
│   └── app.py
│
├── README.md
└── requirements.txt
```

---

# 🚀 Future Improvements

Potential extensions for this project include:

- Incorporating additional datasets such as neighborhood demographics
- Adding school district and crime data
- Implementing advanced models such as XGBoost or LightGBM
- Deploying the model as a web application
- Building a fully interactive real estate analytics dashboard

---

# 📌 Conclusion

This project demonstrates how **data science and machine learning can be applied to real estate data** to better understand housing markets and predict property prices.

By combining **data cleaning, feature engineering, machine learning modeling, and visualization**, the project provides both predictive capabilities and valuable insights into the factors that drive housing prices.

The results highlight the importance of **property size, location, and structural features** in determining house values.

---

# 👨‍💻 Author

Your Name  
Data Science / Machine Learning Project
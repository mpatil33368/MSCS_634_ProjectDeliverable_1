
# Project Deliverable 1: Data Collection, Cleaning, and Exploration

## Dataset Description
The dataset used is a synthetic Customer Churn dataset containing 20 sample records with attributes such as CustomerID, Gender, SeniorCitizen, Tenure, MonthlyCharges, TotalCharges, Contract, InternetService, PaymentMethod, and Churn. It is used to demonstrate data collection, cleaning, and exploratory data analysis (EDA) techniques for data mining projects.

## Data Cleaning Steps
- **Handling Missing Values**: No missing values in this dataset. In real datasets, methods like imputation or row removal may be applied.
- **Removing Duplicates**: Checked for duplicates and removed if any.
- **Addressing Noisy Data**: Ensured data types are consistent; converted numerical fields where necessary.

## Exploratory Data Analysis (EDA)
- Distribution of numerical attributes (e.g., Tenure, MonthlyCharges) visualized using histograms and boxplots.
- Relationships between features analyzed using correlation heatmaps and scatterplots.
- Outliers identified in numeric columns.
- Categorical features visualized using countplots.

## Key Insights
- Month-to-month contract customers have higher churn rates.
- Senior citizens have varying monthly charges, suggesting different service usage patterns.
- Internet service type influences churn patterns.

## Challenges
- Small sample size limits generalization; in real projects, large datasets with >500 records are recommended.
- Ensuring correct data types for numerical analysis.

Task 02 – Data Cleaning & Exploratory Data Analysis (EDA)
Objective
Perform data cleaning and exploratory data analysis (EDA) on the Titanic dataset (from Kaggle) to uncover patterns, insights, and relationships between variables.

Tools & Technologies
Python (Jupyter Notebook)

Libraries: Pandas, NumPy, Matplotlib, Seaborn

Dataset: Titanic dataset (Kaggle) – passenger demographics, fares, survival status, etc.

Workflow
Data Cleaning

Imputed missing values (e.g., filled Age with median or mean, Embarked with mode)

Handled absent Cabin entries by marking them as "Unknown" or dropping, as appropriate

Removed duplicate rows to ensure data integrity

Exploratory Data Analysis (EDA)

Generated summary statistics (df.describe()) and inspected data structure (df.info())

Visualized distributions and trends:

Age distribution (histogram)

Survival counts by gender and class (count plots)

Age vs. Fare correlation (scatter plot)

Heatmap for correlation between numerical features

Key Insights
Gender & Survival: Females generally had a higher survival rate than males.

Passenger Class & Survival: First-class passengers survived at a higher rate compared to lower classes.

Age Trends: Younger passengers—especially children—show higher survival probability.

Fare Impact: Higher fare often correlates with higher survival rates, indicating access to better amenities or priority in evacuation.

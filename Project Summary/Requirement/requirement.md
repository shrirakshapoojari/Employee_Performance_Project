DATA SOURCE:

The dataset used in this project is provided by INX Future Inc. as part of the project requirement. It contains comprehensive employee-related information required to analyze and predict employee performance.

The dataset consists of multiple features categorized as follows:

1. Employee Demographics:
- Age
- Gender
- Marital Status
- Education Background

These features help capture personal characteristics that may influence employee behavior and performance.

2. Job Information:
- Department
- Job Role
- Business Travel Frequency
- Total Work Experience
- Experience at Current Company

These variables provide insights into the employee’s role, responsibilities, and professional experience within the organization.

3. Performance Metrics:
- Performance Rating (Target Variable)
- Job Satisfaction
- Environment Satisfaction
- Relationship Satisfaction
- Work-Life Balance

These features directly reflect employee engagement, satisfaction, and overall performance levels.

4. Compensation and Career Growth:
- Salary Hike Percentage
- Hourly Rate
- Years Since Last Promotion
- Number of Companies Worked

These variables represent financial incentives and career progression, which are key drivers of employee motivation and performance.

5. Additional Factors:
- Distance from Home
- Training Times Last Year
- Overtime Status

These factors capture external and organizational influences that may impact employee productivity and well-being.

DATA PREPARATION:

The dataset was preprocessed before model training. This included:
- Handling the outlier with IQR method
- Encoding categorical variables
- Feature scaling and transformation
- Feature engineering to create additional meaningful variables

The dataset was then split into training and testing sets to ensure proper evaluation of model performance.

TOOLS AND TECHNOLOGIES USED:

The following tools and technologies were used in this project:

- Python (Core programming language)
- Pandas and NumPy for data manipulation and analysis
- Scikit-learn for machine learning modeling and evaluation
- XGBoost and LightGBM for advanced gradient boosting models
- Matplotlib and Seaborn for data visualization
- SHAP (SHapley Additive Explanations) for model interpretability
- Joblib for saving and loading trained models

This combination of tools enabled efficient data processing, model development, evaluation, and interpretation.
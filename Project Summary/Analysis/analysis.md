The project follows a structured and systematic approach to analyze employee performance and identify the key factors influencing it. The methodology includes data preprocessing, feature engineering, model development, and performance evaluation.

1. Data Preprocessing:

The dataset was carefully cleaned and prepared for analysis. This involved:
- The dataset was clean and did not contain any missing values. Therefore, no imputation techniques were required.
- Outliers were detected and handled using the Interquartile Range (IQR) method to reduce the impact of extreme values on model     performance
- Encoding categorical variables using appropriate techniques
- Applying feature scaling for algorithms sensitive to data distribution
- Splitting the dataset into training and testing sets to ensure unbiased model evaluation


These preprocessing steps ensured high data quality and improved model reliability.

2. Feature Engineering:

To enhance model performance and capture deeper relationships, several new features were created, including:
- Promotion Ratio (Years Since Last Promotion / Experience at Company)
- Average Satisfaction (mean of job, environment, and relationship satisfaction)
- Categorical groupings such as Age Group, Tenure Group, Experience Level, Work-Life Balance Category, and Distance Category

These engineered features helped uncover hidden patterns and significantly improved model accuracy.

3. Department-wise Performance Analysis:

Exploratory analysis revealed that:
- Development and Data Science departments show higher average performance ratings
- Sales and Finance departments exhibit comparatively lower performance levels
- Overall variation across departments is moderate but meaningful

This indicates the need for department-specific strategies to improve performance.

4. Model Selection:

Multiple machine learning models were implemented and evaluated, including:
- Logistic Regression (baseline model)
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- XGBoost
- LightGBM
- Artificial Neural Network (MLP)

These models were compared using evaluation metrics such as Accuracy, F1 Score, Precision, Recall, and ROC-AUC.

5. Hyperparameter Tuning:

To optimize model performance, hyperparameter tuning was performed using RandomizedSearchCV. This process improved model generalization and predictive accuracy.

6. Model Performance and Selection:

Among all models, LightGBM achieved the best performance due to its ability to handle complex feature interactions and large feature spaces efficiently.

Final Model Performance:
- Accuracy: 93.75%
- F1 Score: 0.9367
- ROC-AUC: 0.9820

Therefore, LightGBM was selected as the final model.

7. Key Factors Affecting Employee Performance:

Based on feature importance and SHAP (SHapley Additive Explanations) analysis, the top factors influencing employee performance are:

- Salary Hike Percentage (strongest impact)
- Work-Life Balance
- Environment Satisfaction

These factors highlight the importance of both financial and non-financial aspects in driving employee performance.

8. Additional Insights:

Further analysis revealed the following insights:
- Employees with recent promotions tend to perform better
- Higher satisfaction levels lead to improved performance
- Longer gaps since last promotion negatively impact performance
- The majority of employees fall under average performance (Rating = 3), indicating a performance concentration in the middle and class imbalance

These findings provide a deeper understanding of employee behavior and performance trends.

Overall, the analysis demonstrates that employee performance is influenced by a combination of compensation, work environment, satisfaction, and career growth factors. The structured approach ensures accurate predictions and meaningful business insights.
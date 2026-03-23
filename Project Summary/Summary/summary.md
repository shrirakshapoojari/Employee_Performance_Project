PROJECT TITLE:
Employee Performance Prediction System using Machine Learning

This project focuses on analyzing and predicting employee performance at INX Future Inc., a leading data analytics organization facing a decline in employee performance and client satisfaction. The objective of this project is to identify the key factors affecting employee performance and develop a robust machine learning model that can accurately predict performance ratings. The insights generated from this analysis aim to support management in making informed, data-driven decisions without negatively impacting employee morale.

To achieve this objective, multiple machine learning classification algorithms were implemented and compared. These include Logistic Regression, Random Forest, Support Vector Machine (SVM), K-Nearest Neighbors (KNN), Extreme Gradient Boosting (XGBoost), Light Gradient Boosting Machine (LightGBM), and Artificial Neural Networks (MLP). Each model was evaluated using standard performance metrics such as Accuracy, F1 Score, Precision, Recall, and ROC-AUC to ensure a comprehensive comparison.

In order to improve model performance and capture deeper relationships within the dataset, extensive feature engineering was performed. New features such as Promotion Ratio (ratio of years since last promotion to tenure), Average Satisfaction (combined measure of job, environment, and relationship satisfaction), and multiple categorical groupings such as Age Group, Tenure Group, Experience Level, Work-Life Balance Category, Distance Category, and Salary Hike Category were created. These transformations helped enhance the predictive capability of the models by incorporating domain-specific insights.

Additionally, hyperparameter tuning was conducted using RandomizedSearchCV to optimize each model's performance. This process significantly improved the predictive accuracy and robustness of the models. Among all the models evaluated, LightGBM emerged as the best-performing model due to its ability to efficiently handle large feature sets, capture complex non-linear relationships, and deliver superior performance metrics.

The final LightGBM model achieved the following results:
- Accuracy: 93.75%
- F1 Score: 0.9367
- ROC-AUC: 0.9820

These results indicate a highly reliable and well-generalized model capable of accurately predicting employee performance ratings.

Exploratory Data Analysis (EDA) revealed several important insights about the dataset. It was observed that the majority of employees fall under Performance Rating 3, indicating a strong class imbalance and suggesting that most employees are average performers. This highlights a performance plateau within the organization, with relatively fewer high-performing (Rating 4) and low-performing (Rating 2) employees.

Department-wise performance analysis showed that technical departments such as Development and Data Science consistently demonstrate higher performance levels. In contrast, departments like Sales and Finance exhibit comparatively lower performance, indicating potential challenges related to workload, pressure, or engagement levels. This suggests the need for department-specific performance improvement strategies.

Feature importance analysis and SHAP (SHapley Additive exPlanations) techniques were used to interpret the model and identify the most influential factors affecting employee performance. The top factors include:

1. Salary Hike Percentage – The most significant factor, indicating that financial incentives strongly influence employee motivation and performance.
2. Work-Life Balance – Employees with better work-life balance tend to perform better, highlighting the importance of employee well-being.
3. Environment Satisfaction – A positive work environment plays a crucial role in enhancing employee productivity and engagement.
4. Years Since Last Promotion – Longer gaps in promotions negatively impact performance, indicating reduced motivation.

The model not only predicts employee performance but also provides valuable insights into the underlying drivers of performance, enabling proactive decision-making.

RECOMMENDATIONS:

Based on the analysis and model insights, the following recommendations are proposed to improve employee performance:

- Implement performance-based salary increment policies to reward high performers and motivate employees.
- Improve work-life balance through flexible work arrangements, reduced overtime, and employee wellness programs.
- Enhance workplace environment and employee satisfaction through better management practices and engagement initiatives.
- Reduce delays in promotions by establishing clear and transparent career progression paths.
- Provide targeted training and development programs for low-performing employees to improve their skills and productivity.
- Focus on underperforming departments such as Sales and Finance with customized strategies to address their specific challenges.
- Introduce recognition and reward systems to encourage employees to move from average to high performance levels.

CONCLUSION:

This project successfully demonstrates the application of machine learning in solving a real-world business problem related to employee performance. The combination of data analysis, feature engineering, model optimization, and interpretability techniques provides a comprehensive understanding of the factors influencing employee performance.

The developed predictive model enables the organization to identify high and low performers, improve hiring decisions, and design effective HR strategies. By adopting a data-driven approach, INX Future Inc. can enhance employee performance, improve client satisfaction, and maintain its reputation as a top employer.

Overall, this project highlights that employee performance is influenced by a combination of financial, organizational, and personal factors, and addressing these factors holistically can lead to significant improvements in organizational productivity and growth.
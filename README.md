# Gym Members Exercise Data Analysis & Machine Learning Prediction

This project analyzes **973 gym member records** to understand how calories burned vary across workout type, age group, workout frequency, body composition (BMI & fat percentage), and experience level. 
In addition to exploratory data analysis (EDA), the project applies **machine learning** to build a predictive model for calorie expenditure.

# Dataset
- 973 observations, 15 features  
- Includes: age, gender, session duration, workout type, calories burned, fat percentage, BMI, water intake, workout frequency, and experience level  
- Source: Kaggle: https://www.kaggle.com/datasets/valakhorasani/gym-members-exercise-dataset/data

# Exploratory Analysis
- **Workout Type:** HIIT and Strength training burn slightly more calories on average.  
- **Workout Frequency:** Higher frequency → higher calorie expenditure.  
- **Age Group:** Calories burned tend to decrease with age.  
- **Body Composition:**  
  - BMI has weak correlation with calories burned.  
  - Fat percentage shows a strong negative correlation (lower fat % → higher calorie burn).  
- **Experience Level:** More experienced individuals burn more calories overall.

# Machine Learning Model
A **Gradient Boosting Regressor** was trained to predict calories burned.
Model Performance
- **R² Score:** 0.876  
- **MSE:** 0.139  

The model explains approximately 87% of the variance in calories burned, demonstrating strong predictive capability.

# Tools & Technologies
- Python (Pandas, NumPy)  
- Seaborn & Matplotlib (Visualization)  
- Scikit-learn (Preprocessing, Modeling, Evaluation)

## Conclusion
This project combines statistical analysis and machine learning to uncover fitness patterns and accurately predict calorie expenditure based on workout and personal attributes.

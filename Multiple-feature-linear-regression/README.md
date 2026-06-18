# Multi-Feature Linear Regression

A Multiple Linear Regression model built using Scikit-Learn to predict student total scores based on multiple input features.

## Features Used

- Weekly Self Study Hours
- Attendance Percentage
- Class Participation

## Target

- Total Score

## Libraries Used

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn

## Workflow

1. Data preprocessing
2. Feature selection
3. Train-test split
4. Model training
5. Prediction
6. Evaluation using MSE and R² score

## Example Prediction

```python
new_student = [[10, 90, 3]]
prediction = model.predict(new_student)
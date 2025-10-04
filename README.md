# Titanic Survival Prediction using Logistic Regression

This project uses **Logistic Regression** to predict whether a passenger survived the Titanic disaster based on features like age, gender, passenger class, and fare.

---

## Dataset
Dataset: [Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic)

File used: `train.csv`

---

## Objective
To build a **classification model** that predicts the probability of survival for Titanic passengers using Logistic Regression.

---

## Steps Involved
1. **Data Preprocessing**
   - Filled missing values (`Age`, `Fare`, `Embarked`)
   - Encoded categorical features (`Sex`, `Embarked`)
2. **Exploratory Data Analysis (EDA)**
   - Visualized feature distributions and correlations
3. **Model Training**
   - Applied `LogisticRegression()` from Scikit-learn
4. **Evaluation**
   - Measured accuracy, confusion matrix, precision, recall, and F1-score

---

## Results
- Achieved around **~78–82% accuracy** on the test split.
- **Top factors increasing survival probability**:
  - Being female (`Sex = 1`)
  - Higher passenger class (`Pclass = 1`)
  - Paying higher fare

---

## Libraries Used
- pandas  
- numpy  
- matplotlib  
- seaborn  
- scikit-learn  

---

## Conclusion
Logistic Regression effectively models binary outcomes and shows that **gender and class were strong predictors of survival** in the Titanic disaster.

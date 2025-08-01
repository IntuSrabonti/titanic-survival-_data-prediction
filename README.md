#  Titanic Survival Prediction - Machine Learning Project

This project aims to predict whether a passenger survived the Titanic disaster based on various features like age, sex, class, and more. The dataset used is the classic Titanic dataset from Kaggle.

---

##  Problem Statement

Predict whether a given passenger survived the Titanic shipwreck based on features such as:

- Passenger class (Pclass)
- Gender (Sex)
- Age
- Family members aboard (SibSp, Parch)
- Embarkation port (Embarked)

---

##  Dataset

- Source: [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)
- Filename: `titanic.csv`
- Size: ~60KB

---

##  Features Used

| Feature       | Type        | Description                                |
|---------------|-------------|--------------------------------------------|
| Pclass        | Categorical | Ticket class (1 = 1st, 2 = 2nd, 3 = 3rd)    |
| Sex           | Binary      | Gender (male/female)                        |
| Age           | Numeric     | Age in years (some missing values handled)  |
| SibSp         | Numeric     | Number of siblings/spouses aboard           |
| Parch         | Numeric     | Number of parents/children aboard           |
| Embarked      | Categorical | Port of Embarkation (C = Cherbourg, etc.)   |

Additional Feature Engineering:
- `FamilySize` = SibSp + Parch + 1
- `IsAlone` = True if FamilySize == 1
- `AgeBin` = Binned Age Groups

---

## ML Models Used

1. **Logistic Regression**
2. **Random Forest Classifier**

 Performance measured using Accuracy, Confusion Matrix, and Classification Report.

---

##  Results

| Model                | Accuracy |
|----------------------|----------|
| Logistic Regression  | 78.4%    |
| Random Forest        | 83.6%    |

---

##  Tools & Libraries

- Python
- Pandas
- Numpy
- Seaborn & Matplotlib
- Scikit-learn

---

##  How to Run

1. Clone this repository:
```bash
git clone https://github.com/IntuSrabonti/titanic-survival-prediction.git

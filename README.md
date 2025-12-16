# Internship-projects
# Titanic Survival Prediction

## 📌 Project Overview

This project predicts whether a passenger **survived or did not survive** the Titanic disaster using **Machine Learning models**. The dataset contains passenger details such as age, gender, ticket class, fare, and family information.

---

## 📊 Dataset

* Source: Titanic Dataset (Kaggle)
* Rows: 891 passengers
* Target column: **Survived**

  * `1` → Survived
  * `0` → Did not survive

### Common Features Used

* `Pclass` – Passenger class (1, 2, 3)
* `Sex` – Male / Female
* `Age` – Passenger age
* `Fare` – Ticket fare
* `SibSp` – Siblings / spouses aboard
* `Parch` – Parents / children aboard
* `Embarked` – Port of embarkation

---

## 🛠 Steps Followed in the Project

### 1️⃣ Data Loading

* Load the dataset using **Pandas**
* Check data shape and column names

### 2️⃣ Data Cleaning

* Handle missing values:

  * Fill missing `Age` with median
  * Fill missing `Embarked` with mode
* Remove unnecessary columns like PassengerId

### 3️⃣ Feature Engineering

* Create new features:

  * `FamilySize`
  * `IsAlone`
  * `Title` extracted from Name

### 4️⃣ Encoding & Scaling

* Convert categorical variables to numbers
* Scale numerical features using **StandardScaler**

### 5️⃣ Train-Test Split

* 80% training data
* 20% testing data

---

## 🤖 Machine Learning Models Used

### Logistic Regression

* Simple and fast classification model
* Works well for binary classification

### Random Forest Classifier

* Uses multiple decision trees
* Gives high accuracy and feature importance

### Support Vector Machine (SVM)

* Uses RBF kernel for non-linear separation
* Works well with scaled data

---

## 📈 Model Evaluation

* Accuracy score used for comparison
* Bar chart created to compare model performance

Example Output:

* Logistic Regression Accuracy: ~78%
* Random Forest Accuracy: ~82%
* SVM Accuracy: ~80%

---

## 🔍 Feature Importance

* Random Forest provides feature importance
* Helps understand which factors affect survival most
* Example important features:

  * Sex
  * Fare
  * Age
  * Pclass

---

## 🧮 Time & Space Complexity (Simple)

* Logistic Regression → Fast and memory efficient
* Random Forest → Higher accuracy but more memory
* SVM → Slower for large datasets

Titanic dataset is small, so all models perform efficiently.

---

## ✅ Final Conclusion

* Machine Learning can successfully predict Titanic survival
* Random Forest gives the best accuracy
* Feature engineering improves performance
* Project is suitable for beginners to learn classification

---

## 📌 Tools & Libraries Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

## 🎯 Future Improvements

* Hyperparameter tuning
* Cross-validation
* Try advanced models like XGBoost

---

### 👩‍💻 Author

Titanic Survival Prediction Project
(Simple Machine Learning Classification Example)

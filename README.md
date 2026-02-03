# Student Performance Prediction 🎓

This project analyzes and predicts a student's **Performance Index** based on academic and lifestyle factors. By comparing multiple regression models, the project identifies the most accurate way to quantify how different variables impact student success.

## 📊 Dataset Overview
The dataset includes several key features that influence academic outcomes:

* **Hours Studied:** Total time spent studying.
* **Previous Scores:** Grades from previous examinations.
* **Extracurricular Activities:** Participation in non-academic activities (Yes/No).
* **Sleep Hours:** Average daily sleep duration.
* **Sample Question Papers Practiced:** Number of practice exams completed.
* **Performance Index:** The target output variable.

### Data Statistics
* **Cleanliness:** 0 missing values across all columns.
* **Balance:** Extracurricular activities are evenly split (~50% Yes / ~50% No).
* **Range:** * Study Hours: 1 to 9 hours.
    * Sleep Hours: 4 to 9 hours.
    * Practice Papers: 0 to 9 papers.

---

## 🛠️ Data Preprocessing
To make the data compatible with machine learning algorithms, the following steps were performed:
1.  **Categorical Encoding:** Converted `Extracurricular Activities` (Yes/No) into binary numerical values ($1$ and $0$).
2.  **Feature Inspection:** Validated the distribution of study hours and sleep patterns to ensure no outliers would skew the results.

---

## 🚀 Model Evaluation & Results
We tested several regression models to determine which provides the most accurate prediction. Below are the results sorted by performance:

| Model | MAE | MSE | RMSE | R² Score |
| :--- | :--- | :--- | :--- | :--- |
| **Linear Regression** | **1.6111** | **4.0826** | **2.0205** | **0.9889** |
| **Ridge Regression** | 1.6111 | 4.0826 | 2.0205 | 0.9889 |
| **Lasso Regression** | 1.7527 | 4.8776 | 2.2085 | 0.9868 |
| **ElasticNet** | 1.7464 | 4.8781 | 2.2086 | 0.9868 |
| **Random Forest** | 1.8168 | 5.1637 | 2.2723 | 0.9860 |
| **K-Neighbors** | 1.9511 | 5.9403 | 2.4372 | 0.9839 |
| **Decision Tree** | 2.3424 | 8.8721 | 2.9786 | 0.9760 |

### Key Observations
* **Top Performer:** Linear Regression achieved an $R^2$ score of **0.9889**, indicating that the model explains nearly 99% of the variance in student performance.
* **Consistency:** Ridge Regression performed almost identically to Linear Regression, showing that the model is stable and not overfitting significantly.
* **Linearity:** The high success of linear models suggests a strong direct correlation between the inputs (like study hours) and the performance index.

---

## 🔧 Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/student-performance-prediction.git](https://github.com/yourusername/student-performance-prediction.git)
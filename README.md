📌 Project Overview

The Titanic Survival Prediction project focuses on building a machine learning classification model to predict whether a passenger survived the Titanic disaster based on their personal and travel-related features. This project demonstrates a complete end-to-end data science workflow, from data preprocessing to model evaluation and interpretation.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
📝 Problem Statement

Can we predict who survived the Titanic disaster based on passenger features such as age, gender, and ticket class?
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
📂 Dataset

Source: Kaggle Titanic Dataset

Type: Structured tabular data

Rows: 891 passengers

Target variable: Survived (0 = No, 1 = Yes)

Key Features Used

Pclass – Passenger class (1st, 2nd, 3rd)

Sex – Gender of passenger

Age – Age in years

SibSp – Number of siblings/spouses aboard

Parch – Number of parents/children aboard

Fare – Ticket fare

Embarked – Port of embarkation
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
⚙️ Methodology
1️⃣ Data Cleaning & Preprocessing

Removed non-informative columns (PassengerId, Name, Ticket, Cabin)

Handled missing values:

Age and Fare filled using median

Embarked filled using mode

Converted categorical features into numerical format using one-hot encoding
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
2️⃣ Feature Engineering

Encoded categorical variables (Sex, Embarked)

Prepared feature matrix (X) and target vector (y)

Performed train-test split (80% training, 20% testing)
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
3️⃣ Model Building

Two classification models were trained using scikit-learn:

Logistic Regression

Decision Tree Classifier
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
4️⃣ Model Evaluation

Models were evaluated using:

Confusion Matrix

Accuracy

Precision

Recall

F1-Score

The Logistic Regression model achieved strong performance on the test dataset, demonstrating correct implementation of the ML pipeline.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
5️⃣ Feature Importance

Feature importance was analyzed using a Decision Tree Classifier

Model constraints (max_depth, min_samples_leaf) were applied to ensure meaningful contributions from multiple features

Key Insights:

Gender (Sex) was the most influential feature

Passenger class (Pclass), age, and fare also contributed to survival prediction
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
📊 Visualizations

Survival distribution

Survival by gender

Survival by passenger class

Confusion matrix heatmap

Feature importance bar chart
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
🧠 Key Learnings

Importance of data preprocessing in machine learning

Handling missing and categorical data

Building and evaluating classification models

Interpreting model results using feature importance

Understanding real-world bias reflected in historical data
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
🎯 Conclusion

This project successfully demonstrates how machine learning can be used to predict survival outcomes using historical passenger data. The analysis highlights the strong impact of gender and socio-economic factors on survival, aligning with real-world historical context. Overall, this project serves as a solid foundation for understanding supervised classification problems in data science.

🛠️ Tools & Technologies

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Jupyter Notebook

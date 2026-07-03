# Predictive Health Analytics: Modeling Lifestyle Drivers of Sleep Disorders 💤📊

### 📌 Project Overview
Sleep disorders are often tied to daily habits, stress levels, and overall lifestyle. The aim of this machine learning project is to examine whether these factors can predict whether a person has no disorder, insomnia, or sleep apnea. Utilizing the `Sleep_health_and_lifestyle_dataset.csv`, the analysis covers data engineering, Exploratory Data Analysis (EDA), and the implementation and comparison of multiple classification algorithms to evaluate which modeling strategies offer the strongest predictions.

### 🎯 Key Objectives
*   **Identify** primary lifestyle drivers associated with sleep disorders.
*   **Predict** the presence of a sleep disorder (Binary Classification).
*   **Classify** the specific type of disorder: None, Insomnia, or Sleep Apnea (Multiclass Classification).
*   **Compare** the predictive power of Logistic Regression, Decision Trees, and Random Forests.

### 🛠️ Technologies & Tools
*   **Language:** R
*   **Libraries:** `ggplot2` (Data Visualization), `dplyr` (Data Manipulation), `pROC` (Model Evaluation), `rpart` & `randomForest` (Machine Learning).
*   **Techniques:** Data Cleaning, EDA, Logistic Regression, Decision Trees (Pruning), Random Forest (Cross-validation, Feature Importance), ROC/AUC evaluation.

### 📈 Key Findings
*   **Diastolic Blood Pressure** and **Sleep Quality** emerged as the most reliable indicators in the Logistic Regression model, achieving a **94.7% accuracy** (AUC: 0.950) for binary classification.
*   The **Classification Tree** highlighted **BMI Category** and **Physical Activity** as primary splitters, achieving an **87.23% accuracy** after pruning.
*   The **Random Forest** model confirmed the non-linear importance of **BMI** and **Age**, providing robust multiclass predictions.

### 📂 Repository Contents
*   `Predictive_Health_Analytics.Rmd`: Complete R Markdown script containing all code, analysis, and visualizations.
*   `Predictive_Health_Analytics.html`: Compiled HTML report for easy browser viewing.
*   `Sleep_health_and_lifestyle_dataset.csv`: Raw original dataset used for the analysis.

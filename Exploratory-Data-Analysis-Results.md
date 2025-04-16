This page summarizes the data insights when performing exploratory data analysis (EDA) on the heart disease data set.

***

### Dataset Overview
- **1025 Rows**: The dataset contains 1025 rows of patient data.
- **723 Duplicate Rows**: A significant number of duplicate rows were detected during the data cleaning process.
- **No Null Rows**: The dataset does not contain any missing values, which is ideal for modeling.
- **302 Unique Rows**: After removing duplicates, there are 302 unique rows. Removing duplicates encourages the model to remove bias and ultimately improve the model's performance.
* Key features in this dataset include: 
  - `age` – patient’s age in years  
  - `sex` – biological sex (1 = male; 0 = female)  
  - `cp` – chest pain type (0 = typical angina, 1 = atypical angina, 2 = non-anginal pain, 3 = asymptomatic)  
  - `trestbps` – resting blood pressure (in mm Hg)  
  - `chol` – serum cholesterol in mg/dl  
  - `fbs` – fasting blood sugar > 120 mg/dl (1 = true; 0 = false)  
  - `restecg` – resting electrocardiographic results (0 = normal, 1 = ST-T wave abnormality, 2 = probable/definite left ventricular hypertrophy)  
  - `thalach` – maximum heart rate achieved  
  - `exang` – exercise-induced angina (1 = yes; 0 = no)  
  - `oldpeak` – ST depression induced by exercise relative to rest  
  - `slope` – slope of the peak exercise ST segment (0 = upsloping, 1 = flat, 2 = downsloping)  
  - `ca` – number of major vessels (0–3) colored by fluoroscopy  
  - `thal` – thalassemia (1 = normal, 2 = fixed defect, 3 = reversible defect)  
  - `target` – diagnosis of heart disease (1 = presence; 0 = absence)

***

### Feature Distribution
* Age: Rightly skewed, majority patients roughly clustered between the ages of 40-60
* Sex: More males than females in the dataset (~68% of patients are males)  
  - Heart disease is more apparent in males
* Chest Pain Type (cp): cp=0 (typical angina) was the most common while cp=3 (asymptomatic) was the least
* Fasting Blood Sugar (fbs): Majority of patients had fbs=0 (normal)
* Resting ECG (restecg): Most patients had restecg=0 (normal ECG); restecg=2 was rare
* Thalassemia (thal): Most common type was thal=2 (fixed defect) while thal=0 (normal) was least represented
* Slope: slope=2 (downsloping) was the most frequent; slope=0 (upsloping) was less common
* Exercise-induced Angina (exang): Around 67% of patients did not experience any angina

***

### Feature Correlation with Target variable:
* Strongest positive correlation with heart disease: cp , thalach, slope
* Negative correlation with heart disease: exang, ca, oldpeak 
* Many features showed weak-to-moderate correlation with each other, suggesting multivariate patterns

*** 

### Tabulation Charts (Categorical)
* For each categorical variable, actual vs. predicted variables and error rates were analyzed 






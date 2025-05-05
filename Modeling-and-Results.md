### Train / Test Split Strategy
The dataset was split into an **80/20 training and testing set** using stratified sampling on the target variable to preserve class balance.

- **Training set**: 80% of the cleaned data (~241 observations)
- **Test set**: 20% (~61 observations)
- **Stratification**: Ensured the proportion of heart disease vs. non-disease was consistent across both sets

### Model performance metrics
- **Accuracy**: Overall proportion of correct predictions
- **Precision**: Proportion of positive predictions that are actually positive
- **Recall (Sensitivity)**: Proportion of actual positives correctly identified
- **F1-Score**: Mean of precision and recall
- **AUC (Area Under Curve)**: Ranking capability of classifier

Logistic Regression (Full Features)
- **Accuracy**: 0.852
- **Precision (0 / 1)**: 0.87 / 0.84  
- **Recall (0 / 1)**: 0.78 / 0.90  
- **F1-Score (0 / 1)**: 0.82 / 0.87  

Logistic Regression (Select Features)
- **Accuracy**: 0.868
- **Precision (0 / 1)**: 0.89 / 0.85
- **Recall (0 / 1)**: 0.78 / 0.93
- **F1-Score (0 / 1)**: 0.83 / 0.89
- **AUC**: 0.89  

Support Vector Machine (Full Features)
- **Accuracy**: 0.786
- **Precision (0 / 1)**: 0.83 / 0.73  
- **Recall (0 / 1)**: 0.68 / 0.89  
- **F1-Score (0 / 1)**: 0.75 / 0.80  

Support Vector Machine (Select Features)
- **Accuracy**: 0.852
- **Precision (0 / 1)**: 0.91 / 0.81
- **Recall (0 / 1)**: 0.75 / 0.89
- **F1-Score (0 / 1)**: 0.82 / 0.85
- **AUC**: 0.87  

Although, logistic regression ultimately outperformed the support vector machine model. The support vector machine significantly became a more competitive model after fine tuning features.


### Train vs Test Error Analysis via Tabulation Charts
**`cp`** 
 - `cp=3` acquired the highest error in both train and test sets 
 - Train and test error were very similar, meaning there is underfitting

**`sex`**
 - Higher error for males (`sex=1`) compared to females (`sex=0`), the model seems to be less effective for males
 - Train vs Test, the difference in error suggests overfitting 

**`fbs`**  
- `fbs=1` had a much higher error in the test set than in training.  
- This large discrepancy points to overfitting, likely due to class imbalance or insufficient examples in training.

**`thal`**  
- Performance was generally stable across most classes, but `thal=1` showed inconsistent behavior.  
- This suggests possible underfitting or noise in that class, perhaps due to poor representation.

**`slope`**  
- `slope=0` had significantly higher error in the test set compared to training.  
- This suggests overfitting, and the model may be memorizing noise from underrepresented slope values.

**`restecg`**  
- Low train and test error overall, with slightly elevated error for `restecg=0`.  
- Indicates the model is generalizing well, though there may be room for refinement.

**`exang`**  
- Higher test error for `exang=0` compared to `exang=1`.  
- This gap suggests overfitting to the negative class, which could be improved with feature interaction terms.

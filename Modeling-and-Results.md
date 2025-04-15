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

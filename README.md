# Fairlearn Demo: Demographic Parity with Logistic Regression

This project demonstrates how to use the **Fairlearn** library to measure and mitigate unfairness in machine learning models.  
We focus on **Demographic Parity**, which requires that members of different sensitive groups (e.g., gender) have similar probabilities of being assigned to the positive outcome.

---

## 📌 What is Demographic Parity?
Demographic parity checks whether all groups receive positive predictions at roughly the same rate.  
For example:
- If **7.9% of women** and **24.7% of men** are predicted to earn >50K, there is a fairness gap.  
- A perfectly fair model under this constraint would have **similar selection rates** for both groups.

---

## ⚙️ Methods Used
We compare two approaches to fairness:

### 1. In-Processing (Exponentiated Gradient)
- **How it works**: This method directly adjusts the training process to optimize both accuracy and fairness.  
- **Tool used**: `ExponentiatedGradient` with `DemographicParity` constraint.  
- **Logic**:  
  - The logistic regression model is trained under the fairness constraint.  
  - The optimizer balances between minimizing prediction error and reducing group disparity.  
- **Result**: A new model that is inherently fairer, as the fairness constraint is “baked into” the learning process.

---

### 2. Post-Processing (Threshold Optimizer)
- **How it works**: This method modifies the predictions *after* the model is trained.  
- **Tool used**: `ThresholdOptimizer` with demographic parity constraint.  
- **Logic**:  
  - The baseline logistic regression model is first trained normally.  
  - Then, different decision thresholds are applied per group to ensure fairness in outcomes.  
- **Result**: A fairer model without retraining, but at the cost of potentially reduced accuracy.
# FairLearn-Libaray
# FairLearn-Libaray
# FairLearn-Libaray

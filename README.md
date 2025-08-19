# Personal Loan Prediction Model

## Abstract
This project involves the design and development of a comprehensive machine learning framework aimed at predicting personal loan acceptance by banking customers. Leveraging a rich dataset comprising demographic, financial, and behavioral attributes of 5,000 customers, this study systematically applies data preprocessing, feature engineering, model training, and rigorous evaluation to produce an accurate and interpretable predictive model suitable for practical deployment in financial institutions.

## Dataset Description
The dataset consists of 14 variables representing customer demographics (age, family size, education level), financial standing (annual income, average credit card spending, mortgage), product usage metrics (securities account, certificate of deposit, online banking, credit card ownership), and the binary target variable indicating loan acceptance.

## Methodology

### Data Exploration and Visualization
- Statistical summary and visual analyses provided initial insights into feature distributions and relationships.
- Notable class imbalance addressed through appropriate techniques.

### Data Preprocessing
- Handled data cleanliness and conversions.
- Categorical variables were one-hot encoded.
- Numerical features were standardized.

### Feature Engineering
- Composite features formulated capturing ratios and financial profiles.
- Binning applied to capture feature non-linearities.

### Imbalance Mitigation
- Applied SMOTE for synthetic oversampling of minority class in training.

### Model Development and Validation
- Created and benchmarked multiple classifiers (Random Forest, Gradient Boosting, Logistic Regression, etc.).
- Employed cross-validation and robust metrics including ROC and Precision-Recall curves.
- Random Forest selected as the optimal predictor based on superior metrics.

## Results
- The final Random Forest model achieved an F1-score of 0.944 and ROC-AUC of 0.9992 on the test set.
- Confusion matrix analysis indicates low false positive and negatives, critical for minimizing credit risk.

## Recommendations
- Integrate the predictive model into CRM workflows for targeted loan marketing.
- Monitor model performance and update regularly with new data.
- Explore incorporating behavioral signals for further refinement.

## Technologies
- Python, Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Developed in Google Colab, version control via GitHub  

## Author
Sai Sadhasivam  
Date: August 19, 2025

---

*This work reflects rigorous data science practices aligned with academic and industrial standards for predictive analytics.*


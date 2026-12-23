# Machine learning case studies

Three projects whose notebooks live on Kaggle and Google Colab. [Back to profile](https://github.com/Liao993)

## Medical insurance costs

**Question:** What drives the price of medical insurance?

**Approach:** Regression in R, starting from age, sex, BMI, children, region and smoking status. I then tested new features, such as obesity and non-smoking households, and kept or dropped them based on adjusted R², F-statistics and significance tests.

**Findings**
- The model reached an R² of 0.87. It predicts high charges better than low ones.
- Smoking is the strongest driver of cost.
- BMI and smoking compound each other: the gap between smokers and non-smokers is widest above a BMI of 30.
- Sex and region were not significant, so I removed them.

[Notebook on Kaggle](https://www.kaggle.com/code/hungenliao/medical-insurance-regression-r-2-0-87) · [Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)

## Diabetes risk

**Question:** Which clinical measurements best identify patients with diabetes?

**Approach:** KNN imputation for missing values, Isolation Forest for outliers, a log transform for skewed insulin values and SMOTE for class imbalance. I tuned Decision Tree, Random Forest, SVM and Logistic Regression models with grid search, then tried a voting ensemble.

**Findings**
- Glucose was the most consistent predictor, followed by insulin and BMI.
- SVM and Logistic Regression separated the classes better than the tree-based models, based on AUC.
- Overall performance was moderate. Most of the value was in the data preparation.

[Notebook on Colab](https://colab.research.google.com/drive/1mM-oo4YoXVHM2xjdiDBpSEOyeF1jKp1K?usp=sharing) · [Dataset](https://www.kaggle.com/datasets/mathchi/diabetes-data-set)

## Wine quality

**Question:** Can physicochemical properties predict whether a wine is beginner, classical or premium?

**Approach:** Feature engineering, normalization and five models, with learning curves to check for overfitting. Most wines are "classical", so I used precision-recall curves and confusion matrices alongside AUC.

**Findings**
- The models did well on the majority class and struggled with beginner and premium wines.
- On data this imbalanced, one headline score hides the failures. Per-class metrics show them.

[Notebook on Colab](https://colab.research.google.com/drive/1cIBDG-QFIVyOnrkeh1nHxrTSu4jz0FnO?usp=sharing)

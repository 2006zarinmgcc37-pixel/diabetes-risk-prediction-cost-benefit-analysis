# Optimizing Healthcare Promotions via Logistic Regression
# Executive Summary
This project develops a Logistic Regression model to predict diabetes risk among female patients of Pima Indian heritage. The objective is to help Tucson ER & Hospital optimize a promotional strategy: offering free serum glucose tests to high-risk patients, followed by a discounted endocrinologist consultation for those diagnosed.
# The Business Problem
Healthcare promotions carry costs (false positives) and missed opportunities (false negatives). The goal was to find the exact probability threshold that maximizes hospital revenue while minimizing the cost of testing and the risk of causing unnecessary patient anxiety.
# Methodology & Feature Engineering
Data Transformation: Converted 8 continuous and discrete variables (Age, BMI, Insulin, etc.) into 24 categorical dummy variables based on established medical literature.
Model Building: Built a Logistic Regression model utilizing linear combination and Sigmoid functions to calculate patient risk probabilities.
Addressing Imbalance: Handled the imbalanced dataset via oversampling to create a 50/50 split for training.
# Key Clinical Insights
Highest Risk Factors: Being middle-aged (coefficient: 1.16) and being prediabetic (1.12) were the strongest positive indicators of diabetes risk.
Lowest Risk Factors: Hypoglycemia (-5.29) and being underweight (-4.60) were the strongest negative indicators.
# Cost-Benefit Strategy (The ROI)
A comprehensive financial matrix was developed assuming a $141 consultation fee discounted to $112.80. Assuming a pessimistic 50% conversion rate for the consultation, the model determined that setting the probability cut-off at 0.35 is the optimal business strategy.
True-Positive Rate: 91%.
False-Positive Rate: 43%.
Result: This threshold maximizes monetary gain for the hospital while maintaining a responsible approach to patient care.

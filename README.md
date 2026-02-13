## Reducing Customer Churn at SyriaTel

# Project Overview

Customer churn represents a significant financial risk in the telecommunications industry. Retaining existing customers is far more cost-effective than acquiring new ones. This project focuses on building a machine learning model to predict customer churn at SyriaTel. By identifying customers who are likely to leave, the company can take proactive steps to improve retention, protect revenue, and enhance customer satisfaction.

The primary objective of this analysis is to develop a reliable predictive model that can accurately identify at-risk customers before churn occurs.

## Business and Data Understanding
Stakeholder Audience

This project is designed for:

- Customer Retention Team

- Marketing Team

- Revenue Strategy Team

- Senior Management

These stakeholders need actionable insights to:

- Identify high-risk customers

- Allocate retention budgets efficiently

- Design targeted marketing campaigns

- Improve overall customer lifetime value

## Dataset Description

The dataset contains 3,333 customer records and includes behavioral, usage, and service-related features.

- Target Variable: Churn (Yes/No)

- Churn Rate: Approximately 14.5% (Imbalanced dataset)

Key feature categories:

- Call usage (day, evening, night, international minutes)

- Charges across usage categories

- Customer service call frequency

- Subscription plans (International plan, Voicemail plan)

- Account length

Data preparation steps included:

- Removing irrelevant features (e.g., phone numbers)

- Encoding categorical variables

- Feature scaling where necessary

- Evaluating model performance carefully due to class imbalance

Because churn is imbalanced, special attention was paid to Recall and ROC AUC, not just Accuracy.

## Modeling

Three classification models were developed and compared:

1. Logistic Regression (Baseline Model)

Used to establish a baseline and understand linear relationships between customer behavior and churn.

2. Decision Tree

Used to generate interpretable “if-then” rules and better understand churn drivers.

3. Random Forest (Best Performing Model)

An ensemble learning model combining multiple decision trees to improve predictive accuracy and reduce overfitting.

The Random Forest model was selected as the final model due to its superior overall performance.

## Evaluation
Random Forest Results

- Accuracy: 92.65%

- ROC AUC: 0.888

- Recall (Churners): 56%

- Strong balance between precision and recall

- Low false positive rate

Tuned Logistic Regression Results

- Accuracy: 76%

- ROC AUC: 0.815

- Recall (Churners): 74%

- Higher ability to detect churners

- More false positives

## Key Insights

- Logistic Regression captures more churners (higher recall) but at the cost of misclassifying many non-churners.

- Random Forest provides better overall performance and stronger discrimination power.

- High customer service call frequency and usage behavior are major churn indicators.

- The Random Forest model offers the best balance between business efficiency and predictive performance.

## Conclusion

This project successfully developed a machine learning solution to predict customer churn at SyriaTel. The Random Forest model demonstrated strong overall performance, achieving high accuracy and strong ROC AUC while maintaining a reasonable recall rate for churners.

From a business perspective, deploying this model allows SyriaTel to shift from reactive churn management to proactive retention strategies. By identifying high-risk customers early, the company can implement targeted interventions, optimize retention budgets, and reduce revenue loss. Continuous monitoring and threshold tuning will further enhance model effectiveness and long-term business impact.
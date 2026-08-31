# UNP_PROJECT_BANK-MARKETING-ANALYTICS_USING-ML-


I worked on this project with UNP. The main goal of this project was to look at bank marketing campaign data and to use machine learning to predict whether customers will subscribe to a term deposit. This project used the Bank Marketing dataset, a collection of customer and campaign information to understand response patterns and to make bank marketing campaigns more effective.

First I loaded the dataset. Explored it. The dataset had 45,211 records and 17 variables. I cleaned the data by checking for missing values and duplicate records. I removed outliers with the IQR method. I encoded the target variable so that Yes = 1. No = 0. I changed variables with One-Hot Encoding and I standardized numerical features before training models. I split the data using stratified train-test splitting so that the proportion of subscribed and non‑subscribed customers stayed the same in both parts.

Next I performed Exploratory Data Analysis (EDA) to learn about customer characteristics and how they responded to campaigns. I looked at the link between job categories and customer responses. I saw the distribution of the target variable. I studied age patterns among customers. The analysis showed a class imbalance: 88.30% of customers did not subscribe and 11.70% subscribed. I also checked correlation among variables. I found that **call duration had the correlation with customer response about 0.26.

Another important part of this project was looking at campaign‑related factors. I examined how customers responded to different contact methods and campaign months. These analyses helped me spot patterns, in customer responses. Gave me a better understanding of what makes a campaign successful.

For modelling I built and tested three classification models: Logistic Regression, Decision Tree and Random Forest. To see how stable the models were I tried four train-test split ratios: 70:30, 75:25, 80:20 and 85:15**. That gave me 12 model evaluations. I compared them with Accuracy, Precision, Recall, F1-Score and ROC-AUC.

The comparison showed that Random Forest was the model. Its top result used a 70:30 train-test split. It reached 93.36% accuracy, 70.02% precision, 34.15% recall, 45.96% F1-score and 0.9331 ROC-AUC. The confusion matrix showed that the model got non‑subscribers right and it also found many true subscribers.

Overall this project gave me hands‑on experience with data preprocessing, exploratory data analysis, classification modelling, model evaluation and train-test split experimentation using Python and machine learning. It showed how machine learning can help banks spot customers improve campaign targeting, cut waste on unlikely customers and back smarter data‑driven marketing decisions.

PROJECT FILE: https://drive.google.com/drive/folders/1U9gAvkmgoLSmT4b1Ikrk32foCvffiVsg

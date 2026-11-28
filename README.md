
# Customer Churn Prediction

## Problem Statement
Is project me maine pata lagaya hai ki kaunsa customer company ki service chhod sakta hai (churn). Agar company ko pehle se pata ho, to wo us customer ko rokne ke liye offer de sakti hai.

## Dataset
- Telco Customer Churn dataset (IBM)
- Total customers: 7043
- Target column: Churn (Yes/No)

## Steps Followed
1. Data load kiya aur clean kiya (missing values hataye, TotalCharges ko number me convert kiya)
2. EDA kiya (contract, tenure aur monthly charges ka churn par asar dekha)
3. Categorical columns ko numbers me convert kiya (get_dummies)
4. Data ko 80% train aur 20% test me baanta
5. 3 models train kiye: Logistic Regression, Random Forest, XGBoost
6. Accuracy, Recall aur ROC-AUC se models compare kiye

## Results

| Model | Accuracy | Recall | ROC-AUC |
|---|---|---|---|
| Logistic Regression | 0.804 | 0.575 | 0.836 |
| Random Forest | 0.787 | 0.508 | 0.818 |
| XGBoost | 0.779 | 0.524 | 0.830 |

Logistic Regression ne sabse achha result diya.

## Key Insights
- Month-to-month contract wale customers sabse zyada churn karte hain
- Kam tenure wale (naye) customers jaldi service chhod dete hain
- Zyada monthly charges wale customers me churn zyada hai

## Business Suggestion
Company ko month-to-month customers ko discount dekar 1 ya 2 saal ke contract ke liye convince karna chahiye. Naye customers ko achha support dena chahiye.

## Tools Used
Python, Pandas, Scikit-learn, XGBoost, Matplotlib, Seaborn, Google Colab

## Files
- `Customer_Churn_Prediction.ipynb` : poora code aur output

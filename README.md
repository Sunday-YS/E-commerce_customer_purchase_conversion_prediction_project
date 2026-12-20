# E-commerce Customer Purchase Conversion Prediction

## AnalystLab Africa Week 2 (Track 3: Machine Learning Engineering)

# 1. Project Overview

Maven Fuzzy Factory is an e-commerce company seeking to improve its revenue and customer conversion rates. In this project, a supervised **binary classification model (Logistic Regression)** is developed to predict whether an incoming website session will result in a completed order (converted = 1) or not (converted = 0), using only **pre-purchase session** attributes to strictly prevent data leakage.

# 2. Business Problem & Objective

**Business Problem:** Maven Fuzzy Factory drives traffic across multiple marketing channels, ad creatives, and devices, yet only **6.83%** of sessions convert into orders. Management needs a predictive approach to identify high-intent sessions and optimize marketing spend.

**Machine Learning Objective:** Predict the probability of session conversion (converted) using pre-purchase features and interpret which factors drive conversion odds up or down.

---
# 3. Dataset Summary

- website_sessions.csv: 472,871 rows × 9 columns (traffic sources, devices, repeat visits, timestamps)

- orders_mav.csv: 32,313 rows × 8 columns (completed purchases)

- **Target Variable (converted):**

    - 0 (No purchase): 93.17%

    - 1 (Converted): 6.83%

- **Selected Features (6 original → 18 one-hot encoded columns):**

    - is_repeat_session, device_type, utm_source, utm_campaign, utm_content, http_referer

    - Data Leakage Prevention: Post-purchase fields (order_id, price_usd, cogs_usd, items_purchased, primary_product_id, user_id) were strictly excluded from the feature matrix.

# 4. Methodology

1. **Data Preparation:** The two datasets where merged on website_session_id. Only the key(website_session_id) is taken from orders, so no order details leak in. Target Variable: Binary converted target (1 if the session has an order, 0 otherwise). Filled missing UTM/referer values with 'none' to retain direct/organic traffic, and applied one-hot encoding (drop_first=True).

2. **Time-Based Split:** Chronological 80/20 split sorted by created_at:

    - Training Set: 378,296 rows (2012-03-19 to 2014-11-28)

    - Testing Set: 94,575 rows (2014-11-28 to 2015-03-19)

3. **Modeling:** Compared a **standard** LogisticRegression baseline against a **balanced** model (class_weight='balanced') to address the severe class imbalance (Not Converted: 93% vs. Converted: 7%).

# 5. Key Results

| Model | Accuracy  | Precision | Recall | F1-Score | 
|-------|-----------|-----------|--------|----------|
| Standard Logistic Regression (Default) | 0.9177 | 0.0000 | 0.0000 | 0.0000 | 
| Balanced Logistic Regression (class_weight='balanced') | 0.3775 | 0.1039 | 0.8605 | 0.1853 |

- **Top Negative Driver:** device_type_mobile (Odds Ratio: **0.35**) — mobile sessions have ~**65%** lower odds of converting than desktop sessions.

- **Top Positive Drivers: utm_content_b_ad_2** (Odds Ratio: **1.20**), **utm_content_g_ad_2** (Odds Ratio: **1.14**), and **is_repeat_session** (Odds Ratio: **1.13**).

# 6. Repository Structure
``` text
E-commerce customer conversion prediction project/
├── data/                      
├── models/                 
├── notebook/                   
├── model_evaluation_report.md
├──README.md                    
└── requirements.txt                   
```


# 7. Dependencies:
```bash
pip install pandas numpy scikit-learn matplotlib joblib
```

# 8. Acknowledgement

Completed as part of the AnalystLab Africa Experience Lab Internship Programme (Week 2).

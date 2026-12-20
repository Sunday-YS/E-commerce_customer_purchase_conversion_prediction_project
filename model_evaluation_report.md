# Model Evaluation & Business Insights Report

## Project: E-commerce Customer Purchase Conversion Prediction (Maven Fuzzy Factory)

## Programme: AnalystLab Africa Experience Lab — Week 2 (Track 3: Machine Learning Engineering)

## 1. Executive Summary

This report presents the development, evaluation, and business interpretation of a binary classification model built to predict whether a Maven Fuzzy Factory website session will result in a purchase.

Using **472,871 historical website sessions** merged with **32,313 completed orders**, two Logistic Regression models were trained on a chronological 80/20 split using strictly pre-purchase features. Addressing the **93.2% vs. 6.8% class imbalance** via balanced class weighting increased buyer detection (**Recall**) from **0.00%** to **86.05%.**

Feature importance analysis identified **mobile device usage** as the single largest barrier to conversion (~**65%** lower odds than desktop) and **updated ad creatives** (b_ad_2, g_ad_2) and **repeat visits** as the strongest positive drivers.


## 2. Business Problem & Machine Learning Objective

- **Customer Conversion:** The percentage of website visits (sessions) that result in a completed order:


$$\text{Conversion Rate (\%\)} = \left(\frac{\text{Total Orders}}{\text{Total Website Sessions}}\right) \times 100$$

- **Business Problem:** Only 6.83% of Maven Fuzzy Factory's website sessions convert into orders. Management needs to understand which incoming traffic sources, devices, and campaigns indicate high purchase intent so marketing spend and UX improvements can be prioritized.

- **ML Objective:** Train a Logistic Regression classifier to predict converted (1 = order placed, 0 = no order placed) using only attributes observable before a purchase is made in a session (device_type, utm_source, utm_campaign, utm_content, http_referer, is_repeat_session). Post-purchase columns (order_id, items_purchased, price_usd, user_id, primary_product_id, cogs_usd) were excluded to prevent **data leakage**.


## 3. Data Preparation & Splitting Strategy

**Merging:** A binary target variable, converted, was created to distinguish between website sessions that resulted in a purchase and those that did not. First, unique website_session_id values were extracted from the orders dataset, and duplicate identifiers were removed to ensure that each session was represented only once. A conversion indicator of 1 was assigned to these sessions.

The resulting dataset was then left-joined with the website_sessions.csv (472,871 rows) using website_session_id as the common key. Only the key is taken from orders, so no order details leak in.

**Missing Values:** utm_source, utm_campaign, and utm_content each had **83,328 missing values**, and http_referer had **39,917 missing values** (representing direct/organic visits). These were imputed as 'none' to retain them as a meaningful category.

**Encoding:** One-hot encoding (drop_first=True) expanded the 6 selected features into **18 numeric modeling columns**.

**Time-Based Split (80% / 20%):** Sorted chronologically by created_at to simulate real-world future prediction:
    - **Training Set:** 378,296 sessions (2012-03-19 to 2014-11-28)
    - **Testing Set:** 94,575 sessions (2014-11-28 to 2015-03-19, containing 7,783 actual orders / ~8.2% conversion rate)

## 4. Model Evaluation & Metrics Interpretation
### Performance Comparison on Test Set (94,575 sessions)

| Metric | Standard Model (Default) | Balanced Model (class_weight='balanced') |
|--------|--------------------------|------------------------------------------|
| Accuracy | 0.9177 | 0.3775 |
| Precision | 0.0000 | 0.1039 |
| Recall | 0.0000 | 0.8605 |
| F1-Score | 0.0000 | 0.1853 |

### Confusion Matrix Results

- **Standard Logistic Regression:**

    True Negatives: 86,792 **|** False Positives: 0

    False Negatives: 7,783 **|** True Positives: 0

- **Balanced Logistic Regression:**

    True Negatives: 29,008 **|** False Positives: 57,784

    False Negatives: 1,086 **|** True Positives: 6,697

## Metrics Interpretation

**Accuracy:** Measures overall correct predictions. The default model(Standard Logistic Regression) achieved 91.77% accuracy solely by predicting 0 for every row, (because most sessions never convert, so predicting "no purchase" every session scores high) missing all 7, 783 buyers. Misleading due to imbalanced data.

**Precision (10.39%):** Of the 64,481 sessions flagged by the **balanced model** as likely buyers, 10.39% actually purchased. This reflects the wide net cast because, session metadata alone (device and UTM tags) cannot see what a user actually clicks on the site.

**Recall (86.05%):** Out of 7,783 actual buyers, the balanced model successfully caught 6,697 buyers (86.05%). This is valuable for low-cost marketing interventions (e.g. offering low-cost digital incentive (like a free-shipping banner or email retargeting) where catching every buyer matters more than occasional false alarms.) The Balanced Model (**86.1% recall**) is much more useful than the default model (**0% recall**).

**F1-Score (18.53%):** The harmonic mean of Precision and Recall, suggests that the model struggled to reliably identify positive conversion cases while controlling false positive predictions.

# 5. Feature Importance & Business Interpretation

**Using the coefficients and Odds Ratios ($e^{\beta}$) from the balanced Logistic Regression model:**

### Top Positive Drivers of Conversion (Odds Ratio > 1)

1. utm_content_b_ad_2 (**Coef:** +0.184, **Odds Ratio: 1.20) — +20% higher conversion odds**

2. utm_content_g_ad_2 (**Coef:** +0.131, **Odds Ratio: 1.14) — +14% higher conversion odds**

3. is_repeat_session (**Coef:** +0.120, **Odds Ratio: 1.13) — +13% higher conversion odds**

4. utm_source_gsearch (**Coef:** +0.097, **Odds Ratio: 1.10) — +10% higher conversion odds**

5. utm_source_missing / utm_campaign_missing / utm_content_missing (**Coef:** +0.059, **Odds Ratio: 1.06**) — direct/untagged traffic converts above baseline.

6. utm_content_social_ad_2 (**Coef:** +0.051, **Odds Ratio: 1.05**) — improved social ad creative.

### Strongest Negative Drivers of Conversion (Odds Ratio < 1)

1. device_type_mobile (**Coef:** -1.048, **Odds Ratio: 0.35) — ~65% lower conversion odds** compared to desktop.

2. utm_campaign_pilot / utm_content_social_ad_1 (**Coef:** -0.298, **Odds Ratio: 0.74) — ~26% lower conversion odds.**

3. utm_source_socialbook / http_referer_https://www.socialbook.com (**Coef:** -0.246, **Odds Ratio: 0.78) — ~22% lower conversion odds.**

4. utm_content_g_ad_1 (**Coef:** -0.034, **Odds Ratio: 0.97**) — slightly below baseline.

# 6. Business Recommendations

1. **Audit and Optimize Mobile Experience:** Mobile traffic converts at roughly one-third the odds of desktop traffic. Prioritize mobile page load speeds, responsive product pages, and streamlined checkout flows before increasing mobile ad spend.

2. **Scale High-Performing Ad Creatives (_ad_2):** Shift marketing budget away from underperforming social_ad_1 and pilot campaigns toward b_ad_2, g_ad_2, and social_ad_2, which consistently generate higher purchase intent.

3. **Invest in Retention & Retargeting:** Returning visitors (is_repeat_session) are ~13% more likely to purchase than first-time visitors. Implement email capture pop-ups and retargeting ads to bring first-time desktop browsers back.

# 7. Model Limitations & Future Improvements

- **Limitations:** 

    - **Session-Entry Data Only:** Relying solely on session-entry metadata excludes in-session browsing behavior (e.g., two visitors from Google Search look identical even if one bounced immediately and the other viewed five products).

    - **Class Imbalance & Linear Boundaries:** Logistic Regression assumes a linear relationship in log-odds and struggles with severe class imbalance (~93% vs. 7%) without threshold tuning.

    - **Temporal Drift:** E-commerce conversion rates shift over time as new products launch (from ~6.5% in training to ~8.2% in testing).

- **Future Work:**

    1. **Engineer In-Session Behavioral Features (website_pageviews.csv):** Add total_pageviews, session_duration, reached_cart_page, and reached_billing_page to boost precision and F1-score .

    2. **Experiment with non-linear ensemble models:** Compare Logistic Regression model against (Random Forest, XGBoost, LightGBM) to capture feature interactions (e.g., device × marketing channel).

    3. **Optimize the Probability Threshold:** Instead of relying solely on default 0.50 or class_weight='balanced', tune the classification threshold using a Precision-Recall curve to match the exact cost of marketing incentives versus order profit margins.

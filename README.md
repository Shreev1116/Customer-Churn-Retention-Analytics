Customer Churn & Retention Analytics


Project Overview

An end-to-end Data Analytics and Predictive Modeling project analyzing customer attrition across 7,043 telecom customer records to identify key churn drivers, quantify monthly revenue loss, and flag high-risk active subscribers for targeted retention campaigns.

Tools & Tech Stack

• Python (pandas, seaborn, matplotlib, scikit-learn): Data cleaning, exploratory data analysis (EDA), and Random Forest churn probability modeling.
• SQL (SQLite): Business KPI querying using aggregations, GROUP BY, and CASE WHEN statements.
• Power BI Desktop: Executive dashboard visualizing churn KPIs, contract breakdowns, and internet service trends.

Key Business Findings

1. Overall Churn & Revenue Impact: Out of 7,032 valid customer records, 1,869 customers churned (26.58%), resulting in $139,130.85 in lost monthly recurring revenue.
2. Contract Type Risk: Month-to-month subscribers churn at 42.71%, compared to just 2.85% for Two-year contracts.
3. Service & Billing Drivers: Fiber optic users experience a 41.89% churn rate (more than double DSL's 19.00%), driven by higher average monthly bills ($91.50/month) and early-tenure drop-offs within the first 1–6 months.
4. Predictive Watchlist: Trained a Random Forest Classifier (78.54% test accuracy) and generated an actionable watchlist of 36 active customers with ≥70% churn risk for proactive retention offers.

Business Recommendations

• Incentivize Annual Upgrades: Offer a 10–15% loyalty discount to migrate Month-to-month Fiber optic customers onto 1-year contracts during their first 3 months.
• Early Onboarding Check-ins: Introduce proactive customer support outreach in the first 90 days, where churn probability spikes highest.
• Targeted Retention Outreach: Prioritize the 36 flagged high-risk active accounts for immediate retention calls and bundled add-on offers.

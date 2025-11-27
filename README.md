# Tradexa-Technologies-data-science
Analyzed real mutual fund data to identify the best MarketCap–Type–Risk combination for maximum 3-year returns. Cleaned and transformed numeric fields, engineered features, and used linear regression to find the ideal Sharpe Ratio for maximizing 1-year returns. Visualized insights using bar charts and regression plots


  Mutual Fund Performance Analysis
A Real-World Data Science Project Using Indian Mutual Fund Dataset
📌 Project Overview

This project analyzes real mutual fund data to identify:

1️⃣ Best combination of:

MarketCap (Small / Mid / Large)

Fund Type (Equity / Debt / Hybrid / Other)

Risk Level (Low / Medium / High)

that yields the highest 3-Year Returns.

2️⃣ Ideal Sharpe Ratio

The project finds the Sharpe Ratio value that maximizes 1-Year Return using linear regression modeling.

This is a complete end-to-end data science project using real mutual fund data.

📊 Dataset Description

The dataset includes real mutual fund statistics such as:

Column	Description
Funds	Mutual fund scheme name
Category	Category of fund (Equity, Debt, Hybrid, Thematic, etc.)
Fund Type	Open-ended / Close-ended
AUM(in Rs. cr)	Total assets under management
Avg. Market Cap(in Rs. cr)	Average market cap invested
Sharpe	Sharpe Ratio
Standard Deviation	Risk measure
Return (%)1 yr	Actual 1-year return
Return (%)3 yrs	Actual 3-year return
Return (%)5 yrs, Return (%)10 yrs	Long-term returns
And 20+ additional columns…	NAV, maturity, beta, alpha, sector exposure, etc.

This makes it a robust real-world dataset for portfolio analysis.

🛠 Project Steps
Step 1 — Data Cleaning

Removed invalid values like "--", "---", "NA"

Cleaned numeric fields:

Avg. Market Cap(in Rs. cr)

Sharpe

Return (%)3 yrs

Standard Deviation

Converted all cleaned fields to float

Step 2 — Feature Engineering
MarketCap Classification
< 5000 Cr     → Small Cap  
5000–20000 Cr → Mid Cap  
> 20000 Cr    → Large Cap

Fund Type Classification

Based on the values inside the Category column:

"Equity" → Equity

"Debt" → Debt

"Hybrid" → Hybrid

"Index" → Equity

Otherwise → Other

Risk Level Classification

Using Standard Deviation:

SD < 8    → Low Risk  
8 ≤ SD < 15 → Medium Risk  
SD ≥ 15  → High Risk

🎯 Problem 1: Best MarketCap–Type–Risk Combination

We grouped the cleaned dataset by:

MarketCap
Type
Risk


For each group, we calculated:

Average 3-Year Return

Number of funds in the group

The group with the highest Avg 3-Year Return (%) is the best performing profile.

A bar chart shows the Top 10 profiles.

🎯 Problem 2: Ideal Sharpe Ratio

We used:

Input  → Sharpe Ratio  
Target → 1-Year Return (%)


Using Linear Regression, we:

Trained the model

Generated a range of Sharpe values

Predicted expected 1-Year Returns

Identified the Sharpe value that maximizes returns

The result gives:

Ideal Sharpe Ratio value

Predicted 1-Year Return at this Sharpe

A scatter plot + regression line visualizes this relationship.

📈 Visualizations Included

MarketCap–Type–Risk vs Avg 3-Year Return (Bar Plot)

Sharpe Ratio vs 1-Year Return (Regression Plot)

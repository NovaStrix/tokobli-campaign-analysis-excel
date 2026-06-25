# Tokobli E-commerce Campaign Analysis

## Business Context & Problem
Tokobli, a fictional e-commerce platform, ran three concurrent promotional campaigns — 10/10, 11/11, and 12/12. Leadership needed to identify which campaign delivered the best results across revenue, customer retention, and spending behavior. Additionally, the product team wanted to A/B test a new product page design to determine if it drove higher transaction values.

## Techniques & Approach
- **Platform:** Microsoft Excel (with XLMiner add-in)
- **Methods:** Cleaned **10,000+ rows** of transaction data by imputing missing values (mean/median imputation) and removing statistical outliers using Excel formulas and filters. Conducted **descriptive statistics** (mean, median, standard deviation) for each campaign's revenue, order count, and customer spend. Calculated **Discount Retention Rates** — the proportion of customers who returned after a discount campaign. Performed an **independent t-test** (A/B test) using XLMiner to compare transaction values between the old and new product page designs, testing at the p < 0.05 significance level.

## Impact & Results
- **Campaign 11/11** emerged as the winner: highest total revenue (**~16B IDR**) and best price retention (**91%**), meaning customers returned even without discounts.
- The A/B test on the new product page design yielded a **statistically significant result (p < 0.05)** — the "Buy Now" button variant increased transaction value, validating the product team's redesign.

## Key Learnings
Advanced analytics doesn't always require Python or R. Leveraging Excel and XLMiner produced powerful hypothesis testing results — descriptive statistics for campaign comparison, retention rate analysis for loyalty insights, and formal t-tests for design decisions. This project reinforced that tool selection should match the problem, not the resume. Quick, statistically rigorous analysis in Excel can drive business pivots just as effectively as a Python pipeline.

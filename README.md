# PayPulse 2025: Checkout Failure Exposure & Early-User Retention Analysis

![Executive Dashboard](dashboard_overview.png.png)

## 1. Executive Summary & Business Context
PayPulse experienced steady transaction growth throughout 2025, processing 11,949 attempted transactions worth ₦523.68M across 1,524 active users and generating ₦2.25M in fee revenue. However, leadership flagged two urgent operational concerns:
1. **Rising checkout failure rates as monthly volume scaled.
2. **Suspected early-user abandonment, based on the assumption that new users who experience a failed first transaction permanently stop using the platform.
 
This end-to-end investigation audits PayPulse's 2025 transaction ledger using Excel (Power Query, Data Modeling, Pivot Tables, and Dynamic Dashboards) to isolate where and why checkouts fail, quantify revenue exposure, and test leadership's retention assumption against empirical user behavior.

## 2. Core Analytical Questions & Objectives
* **Scale & Exposure:** What is PayPulse's true checkout failure rate, and how much Naira volume is exposed to failed payments?
* **Channel & Partner Bank Diagnostics:** Which payment channels and partner banks drive disproportionate failure rates (normalized by transaction volume rather than raw failure counts)?
* **Temporal Patterns:** When do failure spikes occur across months and hours of the day—during peak traffic or off-peak processing windows?
* **Root-Cause Breakdown:** Which specific failure reasons account for the majority of lost checkouts?
* **New-User Retention Hypothesis Test:** Do users whose very first transaction fails actually churn immediately, or does early friction impact long-term engagement differently?
  
## 3. Data Cleaning & Exploratory Methodology (Power Query & Excel)
Before building visuals, the raw 2025 transaction dataset (11,949 rows) underwent structured preparation and hypothesis testing:

![Power Query Applied Steps](power_query_steps.png.png)

### Data Preparation (Power Query)
* Standardized text casing, trimmed whitespace, and validated data types across timestamps, transaction amounts (amount_ngn), fees (fee_ngn), channels, partner banks, cities, and failure reasons.
* Engineered binary analytical flags (is_failed) to compute true normalized failure rates (AVERAGE(is_failed)) rather than relying on raw failure counts.
* Built a user-level retention model (1,524 unique users) identifying each user's chronological first transaction outcome, subsequent return behavior (Returned_User), and cumulative lifetime transactions (Total_Txns).
  
### Avoiding Volume Bias & Pruning Noise During Exploration
* **Rate vs. Raw Count Discipline:** High-volume channels and banks naturally produce higher raw failure counts. Every channel and bank comparison was evaluated using percentage failure rates alongside fee contribution so high-traffic segments were not misdiagnosed.
* **Signal Over Noise (What Was Excluded from the Dashboard):** Exploratory cuts across geographic cities showed flat failure rates tightly clustered between 9% and 10%, offering no actionable regional anomaly. Rather than cluttering the executive view with flat metrics, non-actionable cuts were documented in exploration and excluded from the final dashboard.
  
## 4. Key Findings & Strategic Insights
| Headline Metric | 2025 Value | Business Implication |
| :--- | :---: | :--- |
| **Total Attempted Volume** | **₦523.68M** | Strong top-line platform adoption across 11,949 transactions |
| **Total Fee Revenue** | **₦2.25M** | Fee revenue grew **~7x from January to December** |
| **Overall Checkout Failure Rate** | **9.86%** | Nearly 1 in 10 attempted transactions failed |
| **Failed Volume Exposure** | **₦57.50M** | Significant Gross Transaction Volume lost at checkout |

### Insight 1: USSD & FirstBank Represent the Highest Structural Failure Risks
* **Channel Disparity:** Card generates the bulk of PayPulse's fee revenue while maintaining a low failure rate, whereas USSD suffers a 19.72% failure rate despite contributing the lowest fee revenue.
* **Partner Bank Outlier:** FirstBank leads all partner banks with a 13.57% failure rate, compared to peer banks clustering between 8% and 10%.
  
### Insight 2: Failures Spike Both Overnight (1:00 AM) and During Morning Peak Traffic (9:00 AM)
* **Hourly Vulnerability:** Failure rates peak overnight at 1:00 AM (14.29%)—pointing to automated batch settlement or bank maintenance windows—and hit a secondary operational spike during peak morning traffic at 9:00 AM (12.88%).
* **Monthly Trajectory:** While fee revenue expanded ~7x across the year, checkout failure rates spiked sharply in June (11.98%) and December (12.05%).
  
### Insight 3: Upstream Bank Timeouts Drive Over 40% of All Failures
* **Bank Timeout** is the #1 root cause, responsible for 40.58% of all failed transactions, followed by Insufficient Funds (25.38%) and Channel Unavailable (22.67%)—meaning over 63% of failures stem from infrastructure/rail reliability rather than user balance issues.
  
### Insight 4: Refuting the "Immediate Churn" Assumption — Uncovering "Silent Churn"
Testing leadership's hypothesis across all 1,524 users revealed a critical distinction between immediate abandonment and long-term engagement:

![Retention Analysis Table](retention_table.png.png)

* **Immediate Churn Is False:** 70.34% of users whose first transaction failed still returned to transact again—nearly identical to the 72.01% repeat rate of users with a smooth first transaction. Users retry rather than immediately deleting the app.
* **Silent Churn Is Real:** Despite returning, users who experience an initial failure complete 42.60% fewer lifetime transactions (4.69 vs. 8.17 transactions), cutting long-term fee generation nearly in half.
  
### 5. Actionable Recommendations
1. **USSD Smart Routing & Fallback Prompts:** Trigger instant in-app prompts nudging users toward Card or Bank Transfer when USSD timeout rates exceed threshold limits, especially during 1:00 AM and 9:00 AM windows.
2. **Partner Bank SLA Escalation (FirstBank):** Share hourly timeout logs (40.58% failure share) with FirstBank's technical integration team to address 1:00 AM maintenance drops and 9:00 AM load bottlenecks.
3. **First-Transaction Recovery Workflow:** Deploy automated instant retry nudges and zero-fee recovery incentives specifically for the 9.5% of new users whose first checkout fails to recover lost lifetime transaction volume (8.17 vs. 4.69 txns).

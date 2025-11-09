# SALES-STRATEGY-FOR-PENS-AND-PRINTERS-
This report provides a comprehensive analysis for the Sales Team at Pens and Printer, aimed at identifying the most effective sales methods and strategies to engage customers for the launch of a new product.
# Data validation & cleaning
## sales_method 
- Issues observed: inconsistent casing and spellings (e.g., Email, email, em + call, Email + Call).
- Validation: check for nulls, blank strings, and unusual tokens (+, &, and typos).
- Cleaning steps: remove whitespace and unify case.
  ** customer_id **

- Validation: ensure uniqueness (if every row should be a unique customer), or check duplicates if rows are interactions.
- Cleaning: remove nulls or impute/flag; ensure consistent type (string or int).
## Revenue

- During data validation, some records were found to have missing values in the revenue column.
These gaps needed to be handled before analysis.
- Using the mean imputation method assumes that missing revenues are randomly distributed and likely close to the typical customer value.

 # Exploratory Analysis/visuals & interpretation
 
 I created three graphics (rendered below): 
 ## Histogram — Overall revenue distribution (single variable)
<img width="1129" height="644" alt="Screenshot 2025-11-09 213109" src="https://github.com/user-attachments/assets/e3a94145-2a9a-4985-b5ff-b2125c3be116" />


What it shows: how revenues are distributed across all customers.

Interpretation: 
The distribution shows multiple modes (clusters) roughly corresponding to the three sales methods:

- A cluster around ~40–55 (Call customers),
- A cluster around ~85–105 (Email customers),
- A tail from ~100 up to ~238 (Email + Call customers).

  Business implication: revenue is not unimodal; different segments (sales methods) occupy different revenue ranges.

  ## Scatter Plot Analysis: Average Revenue vs. Number of Customers

  <img width="902" height="632" alt="Screenshot 2025-11-09 213154" src="https://github.com/user-attachments/assets/1303924a-8c9d-473c-ba33-80b4c85683b2" />



The scatter plot was used to examine whether sales methods that reached more customers also generated higher or lower average revenue per customer. This helps identify which methods balance scale (number of customers) and effectiveness (revenue per customer).

Interpretation of the Scatter Plot
- The Call method appears far right but low on the y-axis, showing it reaches many customers but brings low revenue per customer.
- The Email method sits in the middle, achieving a higher average revenue with a still sizable customer base — a strong and efficient performer.
- The Email + Call method is highest on the y-axis, producing the highest average revenue per customer, but it is far left, indicating it reaches fewer customers — likely due to higher time or cost requirements.

   Business Implications
- Email is the most balanced method — it delivers strong revenue while remaining scalable and efficient.
- Call-only should be phased down for mass outreach since it offers low revenue and high labor costs.
- Email + Call should be reserved for high-value or high-potential customers because, while lucrative, it is inconsistent and resource-heavy.

## Mean revenue by sales method with std error bars (multi-variable)



<img width="1005" height="648" alt="Screenshot 2025-11-09 213214" src="https://github.com/user-attachments/assets/23bff469-bcd9-4294-bea2-317b013ab0c0" />

- What it shows: mean revenue per sales_method (bar) with vertical lines showing one standard deviation.

Interpretation:
- Call mean ≈ 49, small std → narrow, predictable performance.
- Email mean ≈ 97, small std → better performance and stable.
- Email + Call mean ≈ 171, large std → higher average but much more variable.

Business implication
Email + Call can generate higher revenue per customer, but outcomes are inconsistent.

# Findings

- Email yields good, stable revenue (mean ≈ 96.9, std ≈ 10.8) and is the most scalable / least resource-intensive.

- Call-only is low yield (mean ≈ 49.3) and consumes significant human time — poor ROI if used broadly.

- Email + Call delivers the highest average revenue (mean ≈ 171.5) but with a wide spread (std ≈ 40.9) — meaning results are less predictable and require more effort.

- Distributional quartiles show that median and 25/75% shift upward from Call → Email → Email + Call, confirming consistent uplift from multi-channel contact.

# Definition of a metric for the business to monitor

Metric name: Average Revenue per Contacted Customer (ARCC)

You should compute ARCC by the sales method overall. Also track:
- ARCC_Email, ARCC_Call, ARCC_Email+Call
- Count of customers per method
- Proportion of customers receiving Email + Call (to monitor resource allocation)

Why this metric?
- It directly measures monetary outcome per customer reached.
- It reflects both effectiveness (revenue) and scale (customers contacted).
- It’s simple, comparable over time, and actionable (change method mix to influence ARCC).
## How the business should use the metric to monitor the problem

Monitoring cadence & actions
- Monitor ARCC weekly or monthly by sales_method.
- Track standard deviation and quartiles alongside ARCC; a rising ARCC with rising variance suggests concentration in a few large customers (risk).

Set thresholds:
- If ARCC_Email rises or is stable → invest more in automated email programs.
- If ARCC_Email+Call > ARCC_Email by a substantial margin and incremental cost per contact is justified, expand targeted Email+Call to high-value segments only.
- If ARCC_Call is low and trending down → de-prioritize broad call campaigns; reserve calls for exceptions.

# Summary
- Email is the best default channel: it is scalable, predictable, and delivers solid revenue per customer.
-Email + Call is high upside but high variance: use selectively for high-value customers where the extra team time is justified.
- Call-only is low-return and labor-heavy: phase out for broad usage, keep for special cases.

# Recommendations

- Keep Email as the primary strategy for broad outreach and automation. Use observed ARCC_Email (~97) as baseline performance.

- Introduce a targeted Email+Call program for top  customers (e.g., top 10% by predicted LTV or past spend). Monitor ARCC for that segment and compute incremental ROI after accounting for additional staff time.

- Retire or restrict Call-only campaigns, because the cost/effort does not match the observed revenue.

- Run controlled experiments (A/B tests) before expanding Email+Call: randomly assign similar high-value customers to Email-only vs Email+Call to estimate causal uplift and staffing cost trade-offs.

- Data hygiene: implement the validation steps above for sales_method and revenue to ensure metrics are reliable.

# Interview Preparation

Five technical questions and two behavioural stories for Junior Data Analyst interviews. Answers are kept short enough to say aloud in about a minute.

---

## Part A: Technical questions

### 1. What is the difference between INNER JOIN and LEFT JOIN, and when would you use each?

An **INNER JOIN** returns only rows that have a match in both tables. A **LEFT JOIN** returns every row from the left table and fills the right table's columns with NULL where there is no match.

I use an INNER JOIN when I only care about records that exist on both sides, for example transactions that have a matching customer record. I use a LEFT JOIN when the unmatched rows are the point, for example finding customers with no transactions in the last 30 days.

```sql
-- Customers with no transactions in the last 30 days
SELECT c.customer_id
FROM customers c
LEFT JOIN transactions t
  ON t.customer_id = c.customer_id
 AND t.txn_date >= CURRENT_DATE - INTERVAL '30 days'
WHERE t.customer_id IS NULL;
```

Common trap: putting a filter on the right table in the `WHERE` clause turns a LEFT JOIN into an INNER JOIN. The date filter belongs in the `ON` clause, as above.

### 2. How do you handle missing values and duplicates in a dataset?

I start by measuring before changing anything: `df.isna().mean()` for the share missing per column and `df.duplicated().sum()` for duplicates.

For **duplicates**, I first decide what counts as a duplicate (a full-row match or a match on a key such as transaction ID), then drop with `df.drop_duplicates(subset=[...], keep="first")` and record how many rows were removed.

For **missing values**, the right action depends on why they are missing. I drop rows only when the loss is small and random. For numeric fields I impute with the median because it resists outliers. For categories I use an explicit "Unknown" label so the gap stays visible. If a column is mostly empty, I drop the column. Whatever I choose, I document it in the notebook so the result can be reproduced.

### 3. What is a window function, and when would you use one instead of GROUP BY?

A window function calculates across a set of related rows **without collapsing them**. `GROUP BY` returns one row per group, while a window function keeps every row and adds a calculated column.

I use them for running totals, rankings and comparing a row with its group.

```sql
-- Rank each customer's transactions by amount and show a running total
SELECT customer_id,
       txn_id,
       amount,
       ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY amount DESC) AS amount_rank,
       SUM(amount)  OVER (PARTITION BY customer_id ORDER BY txn_date)    AS running_total
FROM transactions;
```

Typical uses: top-N per group (`ROW_NUMBER`), month-over-month change (`LAG`), and share of total (`amount / SUM(amount) OVER ()`).

### 4. What is the difference between correlation and causation? How would you avoid a wrong conclusion?

Correlation means two variables move together. Causation means a change in one produces the change in the other. Two variables can correlate because of a third factor (a confounder) or by coincidence.

To avoid a wrong conclusion I would: check for confounders and segment the data to see if the pattern holds in every group; look at timing, since a cause must come before the effect; and, where possible, support the finding with a controlled comparison such as an A/B test. When I cannot run one, I word the finding carefully, for example "a sign-up change was **associated with** a lift in conversion", and state what would be needed to confirm it.

### 5. How do you choose the right chart, and how do you make sure a dashboard is useful to a non-technical reader?

I pick the chart from the question being asked:

- **Trend over time** → line chart
- **Comparison between categories** → bar chart (sorted)
- **Relationship between two numbers** → scatter plot
- **Distribution** → histogram or box plot
- **Part of a whole** → stacked bar, or a pie chart only for two or three slices

For usefulness, I lead with the headline number or the answer, use a clear title that states the finding rather than the metric name, remove clutter (heavy gridlines, 3D effects), use colour only to highlight what matters, and label axes with units. Then I test it: if a colleague cannot tell me the main message in about five seconds, I simplify it.

---

## Part B: Behavioural stories (STAR method)

> The facts and figures below come from my CV and my work at M-KOPA. Quoted numbers match the CV.

### Story 1: Using data to reduce false positives in fraud detection

**Situation.** At M-KOPA I monitor high-volume mobile-money and digital-loan transactions for suspicious activity. Some of our risk indicators were flagging genuine customers, which wasted investigator time and delayed legitimate accounts.

**Task.** I was responsible for improving the accuracy of the detection rules without letting real fraud through.

**Action.** I analysed flagged cases in SQL and Python to see which rule conditions produced the most false alarms. I then refined the thresholds and combinations of indicators, and checked each change against confirmed cases before it went live.

**Result.** The refined rules cut false-positive risk flags by **12%**, while the rule set kept a **98% accuracy** rate in identifying suspicious activity. Investigators could spend their time on genuine cases.

**What I learned.** Every rule change needs a before-and-after comparison on real cases, not just a feeling that it looks better.

### Story 2: Turning messy case records into an audit-ready trail

**Situation.** Case evidence was scattered across different places, so preparing for an audit meant a long scramble to find and reconcile documents.

**Task.** I needed to make case records complete, consistent and easy to retrieve.

**Action.** I built and maintained a structured case and evidence repository with a consistent audit trail for every case, and kept it up to date as part of my daily workflow instead of as a clean-up at the end. I also produced bi-weekly trend and risk reports for senior stakeholders across four countries.

**Result.** Audit preparation time fell by **40%**, and the trend reports supported policy updates that reduced repeat incidents by **20%**.

**What I learned.** Good data habits at the point of capture save far more time than clean-up later, and a report only matters when it leads to a decision.

---

## Part C: A question I practised in my mock interview

### How do you explain technical findings to a stakeholder who is not technical?

I use a scenario-based approach. I start with the decision the stakeholder has to make, give the answer in one plain sentence, and then support it with one short, real example. I translate each technical term into plain words tied to that decision. For example, instead of saying "the difference is statistically significant (p < 0.001)", I say "this gap is very unlikely to be luck, so it is safe to plan around". I finish with a clear recommendation and the main limit of the data, and I check that they can repeat the main point back to me.

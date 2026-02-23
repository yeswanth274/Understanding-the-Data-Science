Title: Video walkthrough — Question → Data → Insight (approx. 2 minutes)

Hello — I’ll walk through the README and explain my reasoning using the Question → Data → Insight framework.

0:00–0:20 — Opening and the question
Start by stating the decision you want to inform. For the example README: our decision is to reduce 7-day churn during onboarding. The concrete question is: which onboarding steps are associated with higher 7-day churn and what reparative changes would lower churn by at least 5%?

0:20–0:50 — Data as evidence
Describe the data sources: event logs for onboarding steps, user metadata (signup source, device, region), session timing, and the 7-day outcome label. Note limitations: tracking gaps, biased surveys, and potential confounders like traffic source.

0:50–1:20 — EDA to build observations
Explain the first EDA checks: counts and missingness per column, distribution of time spent per step, drop-off rates by step and cohort (source/device), and simple cohort comparisons. Show one or two quick visuals (drop-off rate by step; churn by signup source).

1:20–1:45 — From observations to insight
Translate an observation into an insight: e.g., “Users from organic search drop at step X and have 12% higher 7-day churn; simplifying step X for that cohort could reduce churn.” State uncertainty and propose an A/B test to measure impact.

1:45–2:00 — Scenario answer (dataset with many columns, no question)
If given many columns but no problem: pause, ask stakeholders what decision matters, propose candidate questions aligned to business goals, inventory the data to confirm feasibility, assess data quality, then run targeted EDA. Warn against building visualizations or models without a decision — it risks overfitting, spurious correlations, and wasted effort.

Closing: briefly restate the flow — question guides data selection, EDA builds evidence, and insights must map to decisions. Thank you.

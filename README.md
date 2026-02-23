# [Learning Milestone] Understanding the Data Science Lifecycle: Question → Data → Insight

## Overview
This document explains the Question → Data → Insight lifecycle and shows how to apply it to a realistic project context. It is written to satisfy the assignment requirements: a clear README (PR submission) and a short video walkthrough script (separate file).

## Part A — Explaining the Lifecycle

- **Start with a clear question:** Good data work begins by converting broad curiosity into a specific, measurable, context-aware question. For example, instead of asking “Why are users unhappy?”, ask “Which onboarding step increases 7-day churn among new users by more than 5 percentage points?” A clear question defines the metric to measure and the decision it will inform.

- **Treat data as evidence:** Data are measurements collected by systems and humans; they can be missing, biased, or misaligned with the question. Understanding where data comes from (event logs, surveys, CRM, APIs), what each column truly represents, and what was measured or omitted is essential before analysis.

- **Explore before explaining:** Use Exploratory Data Analysis (EDA) to observe distributions, outliers, and relationships without forcing causal claims. Summaries, visualizations, and subgroup comparisons build the evidence base that supports or rejects hypotheses.

- **Turn observations into insights:** An insight connects an observation to the question and to a decision. Explain how the observation affects choices, quantify uncertainty, and acknowledge limitations (e.g., sampling bias, missing confounders).

## Part A — Why this order matters
Starting with a question focuses data collection and analysis on useful outcomes. Treating data as evidence prevents overconfidence in noisy signals. EDA prevents premature conclusions and reduces the risk of building irrelevant models.

## Part A — Short checklist to follow in projects
- Define the decision and metric first.
- Inventory and validate data sources.
- Run focused EDA tied to the metric.
- State insights with clear recommendations and caveats.

## Part A — Applying the Lifecycle to a Project Context (example)

Project: Reduce 7-day churn during new-user onboarding for an e-commerce app.

- **Question:** Which onboarding step(s) are associated with increased 7-day churn for new users, and what changes would reduce churn by at least 5%? (Decision: modify the onboarding flow.)

- **Data needed:**
  - Event logs (page/view/event timestamps) showing onboarding steps and completion.
  - User metadata (signup source, device, country, account creation time).
  - Session data (time on step, errors, drop-off timing).
  - Outcome label: 7-day active/inactive flag from product analytics.
  - Optional: short post-onboarding survey for qualitative reasons.

- **Where data comes from:** analytics pipeline (event tracking), backend user DB, A/B test framework, survey tool.

- **What the data represents & limitations:** event timestamps indicate user actions but may miss offline behavior or misattributed events; surveys may be biased toward engaged users; device and region imbalances can confound results.

- **Useful insight:** e.g., “Users entering step X from organic search have a 12% higher 7-day churn; 40% of these users drop off when shown optional profile setup.” Actionable insight: simplify or defer profile setup for this cohort, then measure via A/B test.

## Part B — Video walkthrough instructions (short summary)

- Walk through this README and narrate the decision you want to inform.
- Describe the data sources and the early checks you would run (completeness, missingness, distribution, key joins).
- Explain two or three EDA visuals you would produce and what each would tell you.
- State an insight example and the concrete decision it would inform.

### Scenario (to answer verbally in the video)
If given a dataset with dozens of columns but no problem statement: I would first stop and ask the stakeholders what decision they need to make. If a decision is not available, I would propose a small set of candidate questions tied to business goals, inventory the dataset to see what evidence exists, assess data quality, and run EDA only after picking the most promising question. Skipping these steps risks chasing spurious correlations, building models that don't map to decisions, and wasting time on artifacts unrelated to users.

## Submission checklist
- README: committed to this repository (Understanding-the-Data-Science/README.md).
- Video script: see Understanding-the-Data-Science/VIDEO_SCRIPT.md.
- Suggested git commands below to commit and open a PR.

---

Good luck — if you want, I can also open a branch, commit these files, and draft a PR message for you.

# Predictive Scoring and Anomaly Detection

**Organisation:** Cabinetworks Group (with the risk and credit teams)
**Role:** Data Analyst
**Period:** May 2025 – Present
**Stack:** Python · Pandas · NumPy · scikit-learn · Machine Learning · Feature Engineering · Anomaly Detection · Classification · Predictive Modeling · Model Evaluation · Data Visualization

---

## Case Study Snapshot

**Outcome headline:** Behavioral scoring put the riskiest accounts at the top of the review queue — early delinquency detection up 15%.

**Business question:** Which accounts are drifting toward delinquency right now, and how do reviewers see them first without drowning in false alarms?

**Recommendation (adopted):** Score accounts against their own history (velocity, frequency, amount deviation), work the queue in score order, and keep an evaluation loop that prunes false positives.

**Impact — before / after:**

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Early delinquency-risk detection (index) | 100 | 115 | **+15%** |
| Review queue order | Arrival order | Risk-score order | — |
| Every score | n/a | Delivered with the pattern behind it | — |

## Executive Summary

A predictive modeling project that turns historical financial transaction data into risk scores for early delinquency detection. Instead of review teams working queues in arrival order, accounts are scored by engineered behavioral signals — transaction velocity, payment frequency, amount deviations, and historical behavior patterns — and prioritized by risk. The result: **15% improvement in early detection of delinquency risks**, achieved while actively refining the scoring to keep false positives down.

---

## Business Context

- Early signs of delinquency risk exist in transaction history — changes in payment behavior show up before an account actually defaults.
- Those signals were buried in volume: review teams worked queues in order, so the riskiest accounts waited behind routine ones.
- The naive alternative — flag everything unusual — floods reviewers with false positives and destroys trust in the system.
- The goal was earlier detection **and** a queue reviewers would actually believe in.

## Objectives

1. Build features from raw transaction history that capture **behavior change**, not just account state.
2. Train classification and anomaly-detection models (scikit-learn) to score delinquency risk.
3. Convert scores into a **prioritized review queue**.
4. Run an evaluation loop against the underlying data to **reduce false positives**.
5. Present results as **analyst-ready summaries** — each score with the pattern behind it.

## Data

| Data | Use |
|------|-----|
| Historical transaction records | Amounts, timing, frequency — the raw behavioral signal |
| Payment history | Frequency and regularity features |
| Account history | Baselines for deviation measurement |

## Methodology — Step by Step

### 1. Feature Engineering

Raw transactions were converted into behavioral features per account:

- **Transaction velocity** — activity rate over rolling windows; a sudden acceleration or stop is a signal in itself.
- **Payment frequency** — how regularly an account pays versus its own established rhythm.
- **Amount deviations** — how far current amounts sit from the account's own historical distribution.
- **Historical behavior patterns** — composite features summarizing how the account's behavior has shifted over time.

Design principle: features compare an account **to its own history**, not to population averages — a deviation for this account matters more than a generic threshold.

### 2. Modeling

- **Classification models** (scikit-learn) trained to score the likelihood of delinquency risk from the engineered features.
- **Anomaly detection** run alongside classification to surface out-of-pattern accounts that a supervised model might not be trained to catch.
- Outputs combined into a single prioritized score for the review queue.

### 3. Prioritization

- Accounts ranked by score; reviewers work top-down.
- High-score accounts get reviewed while the risk is still early — the entire point of the system.

### 4. Evaluation & Refinement Loop

- Model outputs were **evaluated against the underlying data** — flagged accounts were checked by hand to see whether the flag was real.
- False positives were analyzed for the feature patterns causing them, and scoring was refined accordingly.
- This loop ran repeatedly; it is where the system's credibility with reviewers was built.

### 5. Reporting

- Findings presented as **analyst-ready summaries**: the score, the features that drove it, and the pattern in plain language.
- Reviewers never received a bare number — every flag came with its reasoning visible.

## Key Findings

1. **Velocity and deviation features carried the most signal.** Sudden changes in an account's own pattern — activity spikes, amount shifts — were more predictive than static account attributes.
2. **First-pass models over-flag.** The initial scoring produced too many low-value alerts; the evaluation-and-refinement loop is what made the output usable. Model quality in production is an iteration process, not a training event.
3. **Explainability drives adoption.** Reviewers acted on scores faster when each score arrived with the pattern that produced it. A black-box score, however accurate, sat unused.
4. **Anomaly detection and classification catch different things.** Running both surfaced at-risk accounts that either method alone missed.

## Results & Business Impact

| Metric | Result |
|--------|--------|
| Early detection of delinquency risks | **+15%** |
| Review workflow | Score-prioritized queues replaced in-order manual review |
| Alert quality | False positives reduced through the evaluation/refinement loop |
| Reviewer trust | Scores delivered with visible reasoning — adopted as the working queue |

## Challenges & How They Were Solved

| Challenge | Solution |
|-----------|----------|
| Risk signals buried in transaction volume | Behavioral feature engineering — velocity, frequency, deviation |
| Too many false positives in early scoring | Manual evaluation of flagged accounts against source data; scoring refined on what was found |
| Reviewers skeptical of model output | Analyst-ready summaries showing the pattern behind every score |

## What This Project Demonstrates

- Applied machine learning in a live business process with a measured outcome (+15%)
- Feature engineering judgment: behavioral, self-referential features over generic attributes
- Model evaluation discipline — checking outputs against ground truth and iterating
- Human-in-the-loop design: prioritization and explainability built for the reviewers who use it
- Communication: model findings translated into analyst-ready summaries for risk and credit stakeholders

## Tech Stack

| Area | Technologies |
|------|--------------|
| Language | Python |
| Libraries | Pandas, NumPy, scikit-learn |
| Methods | Feature engineering, classification, anomaly detection, model evaluation |

## Key KPIs

| KPI | Result |
|-----|--------|
| Early delinquency-risk detection | +15% |
| Queue order | Risk score, not arrival order |
| Score format | Score + the pattern behind it |

## Project Structure

```
predictive-scoring-anomaly-detection/
├── README.md        ← this case study
└── images/          ← charts and visuals
```

## Visuals

![chart](images/p3_features.png)

![chart](images/p3_detection.png)

## How to Review This Project

This is a production-work case study. Model code and data run on internal systems and are not published; the repo documents features, method, evaluation approach, and results, with charts in `images/`.

## Limitations

Trained on internal financial data; the feature-signal chart visualizes the project's qualitative findings on an illustrative scale.

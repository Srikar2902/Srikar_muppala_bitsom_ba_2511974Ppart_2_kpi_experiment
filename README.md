# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

A/B experiment analysis for a subscription-based digital product onboarding campaign. This repository frames the business problem, defines KPIs, analyzes experiment results, evaluates guardrails, and delivers a data-supported rollout recommendation.

## Business Context

The company launched a new onboarding and activation campaign to improve user conversion and early engagement. Users were randomly assigned to:

- **Control** — existing onboarding experience
- **Treatment** — new campaign experience

Leadership needs a recommendation: should Treatment be launched to all users?

### Business Problem Statement

| Element | Detail |
|---------|--------|
| **Decision to be made** | Whether to roll out the new onboarding campaign (Treatment) to all users, selected segments, or continue testing |
| **Who it impacts** | New signups, Product/Growth teams, Customer Support, and Finance |
| **Metric that should improve** | Paid conversion rate — turning signups into paying subscribers within 30 days |
| **Risks to monitor** | Increased support tickets, refund requests, lower revenue per converted user, segment-level decline |
| **Evidence required** | Statistically significant conversion lift with acceptable guardrail performance across key segments |

## Dataset Description

| Attribute | Detail |
|-----------|--------|
| Source file | `data/campaign_experiment_data.xlsx` |
| Original records | 1,408 users |
| Analysis records | 1,400 users (8 duplicate `user_id` rows removed) |
| Experiment period | January – May 2025 signups |
| Groups | Control (690), Treatment (710) |

**Columns:** `user_id`, `signup_date`, `experiment_group`, `region`, `device_type`, `traffic_source`, `plan_type`, funnel flags (`visited_landing_page`, `started_trial`, `completed_onboarding`, `converted_to_paid`), `revenue_30d`, `support_tickets_30d`, `refund_requested`, `days_to_convert`, `engagement_score`.

## North Star Metric

**Paid Conversion Rate** = Users converted to paid / Total users

### Why this metric

- Directly measures the campaign's primary objective: converting signups to paying subscribers.
- Ties directly to subscription revenue growth and business sustainability.
- Funnel metrics (landing visits, trial starts) are **supporting metrics** — they explain the conversion path but do not guarantee revenue.
- Engagement score is a **guardrail** — high engagement without conversion does not grow the business.

### Risks of optimizing blindly

- Driving low-quality conversions that churn quickly or request refunds.
- Increasing support burden without proportional revenue gain.
- Attracting users on low-value plans who never upgrade.

## KPI Tree Summary

```
                    Paid Conversion Rate (North Star)
                              |
        +---------------------+---------------------+
        |                     |                     |
   Activation Funnel    Trial & Onboarding    Revenue Quality
        |                     |                     |
  Landing visit rate   Onboarding completion    ARPU
  Trial start rate     Days to convert     Rev per converted user

  Guardrails: Refund rate | Support ticket rate | Engagement score
```

Full image: `outputs/kpi_tree.png` | Preview: `screenshots/kpi_tree_preview.png`

## Experiment Analysis Approach

### Data preparation (`analysis/experiment_analysis.xlsx`)

| Check | Finding | Action |
|-------|---------|--------|
| Missing values | 14 missing `engagement_score`, 18 `device_type`, 24 `traffic_source`; 1,336 null `days_to_convert` (expected for non-converters) | Filled categorical nulls as "Unknown"; median-filled engagement; `days_to_convert` nulls retained for non-converters |
| Group counts | Control: 690, Treatment: 710 (after dedup) | Balanced randomization confirmed |
| Duplicate user IDs | 8 duplicate rows (8 unique IDs) | Removed duplicates, kept first occurrence |
| Invalid binary values | 0 invalid values in all binary columns | No action needed |
| Revenue outliers | 2 users with revenue > $5,000 (max $8,610.72) | Flagged in `revenue_flag` column; retained in analysis |
| Segment distribution | Balanced across regions, devices, plans, and traffic sources | No stratification issues detected |

### Summary metrics (`outputs/experiment_summary.xlsx`)

Overall Control vs Treatment comparison plus segment breakdowns by region, device type, traffic source, and plan type.

## Hypothesis Test Summary

| Parameter | Value |
|-----------|-------|
| Metric tested | Paid conversion rate |
| Test | One-tailed two-proportion z-test |
| H₀ | Treatment conversion = Control conversion |
| Hₐ | Treatment conversion > Control conversion |
| α | 0.05 |
| Control | 22/690 = 3.19% |
| Treatment | 50/710 = 7.04% |
| Z-statistic | 3.26 |
| P-value (one-tailed) | 0.000549 |
| Result | **Reject H₀** — statistically significant improvement |

Details: `analysis/hypothesis_test_notes.md` | Screenshot: `screenshots/hypothesis_test_output.png`

## Guardrail Metrics Considered

| Guardrail | Control | Treatment | Assessment |
|-----------|---------|-----------|------------|
| Refund rate | 0.00% | 0.42% | Low risk (3 total refunds) |
| Support ticket rate | 14.78% | 24.79% | **Elevated risk** (+10 pp) |
| Engagement score | 57.05 | 62.91 | Positive (+10.3%) |
| Days to convert | 8.86 | 6.40 | Positive (−27.8%) |
| Revenue per converted user | $1,630 | $770 | **Elevated risk** (−52.7%) |

## Final Recommendation

**Launch for selected segments:**

- **Launch** Treatment for Free-plan users and Organic, Paid Search, Email, and Referral traffic.
- **Do not launch** for Social traffic (Treatment underperforms Control: 6.1% vs 7.8%).
- **Hold** Basic-plan rollout — minimal lift (+6.8%) warrants further iteration.
- **Monitor** support capacity and revenue quality for 30 days post-launch.

Full memo: `outputs/recommendation_memo.md`

## Assumptions and Limitations

1. 30-day measurement window may not capture long-term retention or churn.
2. Small conversion counts (72 total) limit segment-level statistical power.
3. Duplicate user IDs removed without investigating root cause.
4. Revenue outliers flagged but retained — sensitivity analysis not performed.
5. Missing engagement scores filled with median; may slightly bias group averages.

## Screenshots Included

| File | Content |
|------|---------|
| `screenshots/summary_metrics.png` | Control vs Treatment summary table |
| `screenshots/hypothesis_test_output.png` | Hypothesis test inputs, output, and decision |
| `screenshots/kpi_tree_preview.png` | KPI tree visualization |

## Tools Used

- **Python 3.9** — analysis pipeline (`scripts/run_part2_analysis.py`)
- **pandas / openpyxl** — data preparation and Excel outputs
- **scipy** — two-proportion z-test and chi-square test
- **matplotlib** — KPI tree and screenshot generation

## Reproduce All Outputs

```bash
pip install pandas openpyxl xlsxwriter matplotlib scipy
python scripts/run_part2_analysis.py
```

## Repository Structure

```
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx
├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md
├── outputs/
│   ├── kpi_tree.png
│   ├── experiment_summary.xlsx
│   └── recommendation_memo.md
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
└── README.md
```

> **Note:** Rename the GitHub repository to `studentname_studentid_part2_kpi_experiment` before submission (e.g., `srikarmuppala_12345_part2_kpi_experiment`).

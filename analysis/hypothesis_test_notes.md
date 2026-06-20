# Hypothesis Test Notes

## Business Context

Leadership must decide whether to roll out the new onboarding and activation campaign (Treatment) to all users or keep the existing experience (Control). The primary business question is whether Treatment meaningfully improves paid conversion without harming user quality, support load, or revenue per converted customer.

## Metric Selected for Hypothesis Test

**Paid conversion rate** — the proportion of users who converted to a paid subscription within 30 days.

### Why this metric

- It is the **North Star metric** for this experiment: the campaign was designed to improve conversion from signup to paid subscriber.
- It directly ties to subscription revenue growth and is the clearest measure of campaign success.
- Funnel metrics (landing visits, trial starts) are leading indicators; conversion is the outcome that funds the business.

## Hypotheses

| Element | Definition |
|---------|------------|
| **Null hypothesis (H₀)** | The paid conversion rate for Treatment equals the paid conversion rate for Control. |
| **Alternate hypothesis (Hₐ)** | The paid conversion rate for Treatment is **greater than** the paid conversion rate for Control. |

## Test Design

| Parameter | Value |
|-----------|-------|
| Test type | **One-tailed** (right-tailed) — we only care about improvement, not deterioration |
| Significance level (α) | **0.05** |
| Statistical test | Two-proportion z-test (equivalent chi-square test of independence on conversion counts) |
| Sample | 1,400 users after deduplication (690 Control, 710 Treatment) |

## Test Inputs

| Group | Sample size (n) | Conversions | Conversion rate |
|-------|-----------------|---------------|-----------------|
| Control | 690 | 22 | 3.19% |
| Treatment | 710 | 50 | 7.04% |

- Pooled conversion rate: 5.14%
- Standard error: 0.0119
- Absolute lift: +3.85 percentage points
- Relative lift: +120.7%

## Test Output

| Statistic | Value |
|-----------|-------|
| Z-statistic | 3.26 |
| P-value (one-tailed) | 0.000549 |
| P-value (two-tailed) | 0.001098 |
| Chi-square p-value | 0.001743 |

## Decision Rule

- If p-value (one-tailed) < 0.05 → Reject H₀; Treatment conversion is statistically significantly higher than Control.
- If p-value ≥ 0.05 → Fail to reject H₀; no evidence of improvement.

## Result

**Reject H₀.** The one-tailed p-value (0.000549) is well below α = 0.05.

Treatment users convert to paid at roughly **2.2× the rate** of Control users (7.04% vs 3.19%), and this difference is statistically significant.

## Business Interpretation

The new campaign experience produces a meaningful, statistically significant lift in paid conversion. From a pure conversion standpoint, the evidence supports launching Treatment.

However, this result alone is **not sufficient** for a full launch recommendation. Guardrail metrics must be evaluated:

1. **Support ticket rate** — Treatment is 10.0 percentage points higher (14.78% vs 24.79%), indicating increased support burden.
2. **Revenue per converted user** — Treatment ARPCU is $770 vs Control $1,630, suggesting lower-value conversions despite higher volume.
3. **Refund rate** — Treatment shows a small increase (0.42% vs 0.00%), though counts are very low (3 refunds total).

Positive guardrails:

- **Engagement score** improved (+5.9 points).
- **Days to convert** decreased (6.4 vs 8.9 days), indicating faster monetization.

## Connection to Business Decision

The hypothesis test confirms the campaign works for its primary goal (conversion). The recommendation must balance this win against guardrail risks—particularly support load and revenue quality—leading to a **segment-qualified launch** rather than an unconditional rollout.

## Evidence

See `screenshots/hypothesis_test_output.png` and the `hypothesis_test` sheet in `analysis/experiment_analysis.xlsx`.

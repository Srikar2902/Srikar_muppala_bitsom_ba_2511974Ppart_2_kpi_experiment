# Recommendation Memo: Onboarding & Activation Campaign Experiment

**To:** Leadership Team  
**From:** Business Analytics  
**Date:** June 2026  
**Subject:** A/B Test Results — New Onboarding Campaign Rollout Decision

---

## Executive Summary

The new onboarding and activation campaign (Treatment) **significantly improves paid conversion** (+120.7% relative lift, p = 0.0005). However, guardrail analysis reveals **elevated support ticket rates**, **lower revenue per converted user**, and **segment-level underperformance in Social traffic**. 

**Recommendation: Launch for selected segments** — roll out Treatment to Free-plan users and most traffic sources, **exclude Social traffic**, and monitor support capacity and revenue quality for 30 days before full rollout.

---

## Business Problem (Summary)

| Element | Detail |
|---------|--------|
| **Decision** | Whether to launch the new onboarding campaign to all users |
| **Stakeholders** | Product, Growth, Customer Support, Finance |
| **Target improvement** | Paid conversion rate and early engagement |
| **Risks to monitor** | Support load, refund rate, revenue quality, segment decline |
| **Evidence required** | Statistically significant conversion lift with acceptable guardrails |

---

## North Star Metric

**Paid Conversion Rate** — users who converted to paid within 30 days divided by total users in each group.

This metric best represents whether the campaign achieves its core business objective: turning signups into paying subscribers. Supporting metrics (trial starts, landing visits) explain *how* conversion improves; guardrails ensure we do not sacrifice quality for volume.

---

## KPI Tree Explanation

The KPI tree decomposes Paid Conversion Rate into three primary drivers:

1. **Activation Funnel** — Landing page visit rate, Trial start rate
2. **Trial & Onboarding** — Onboarding completion rate, Days to convert
3. **Revenue Quality** — ARPU, Revenue per converted user

Three guardrail metrics sit alongside the tree:

- Refund rate
- Support ticket rate
- Engagement score

Treatment improved funnel and onboarding metrics across the board while engagement rose. Revenue quality (ARPCU) declined, signaling that new converters may be lower-value customers.

---

## Experiment Result Summary

| Metric | Control | Treatment | Lift |
|--------|---------|-----------|------|
| User count | 690 | 710 | — |
| Landing page visit rate | 63.62% | 72.39% | +13.8% |
| Trial start rate | 25.07% | 29.01% | +15.7% |
| Onboarding completion rate | 15.65% | 21.13% | +35.0% |
| **Paid conversion rate** | **3.19%** | **7.04%** | **+120.7%** |
| Average revenue per user | $51.97 | $54.25 | +4.4% |
| Average revenue per converted user | $1,630.10 | $770.41 | −52.7% |
| Refund rate | 0.00% | 0.42% | +0.42 pp |
| Support ticket rate | 14.78% | 24.79% | +67.9% |
| Average engagement score | 57.05 | 62.91 | +10.3% |
| Average days to convert | 8.86 | 6.40 | −27.8% |

---

## Hypothesis Test Interpretation

A one-tailed two-proportion z-test on paid conversion rate yielded:

- Z = 3.26, p (one-tailed) = 0.000549
- **Statistically significant improvement** at α = 0.05

The Treatment group converts at 7.04% vs 3.19% for Control. The evidence strongly supports that the campaign improves the North Star metric.

---

## Guardrail Analysis

| Guardrail | Control | Treatment | Risk? |
|-----------|---------|-----------|-------|
| Refund rate | 0.00% | 0.42% | Low — only 3 refunds in Treatment; monitor post-launch |
| Support ticket rate | 14.78% | 24.79% | **High** — +10 pp increase; support team capacity at risk |
| Engagement score | 57.05 | 62.91 | Positive — users are more engaged |
| Days to convert | 8.86 | 6.40 | Positive — faster monetization |
| Revenue per converted user | $1,630 | $770 | **High** — new converters generate ~53% less revenue |

**Key risk:** Treatment drives more conversions but at lower revenue per converted user and with significantly more support contacts. The net revenue impact is modest (+4.4% ARPU) because volume gains are partially offset by lower conversion value.

---

## Segment-Level Insight

Analysis by region, device type, traffic source, and plan type reveals:

| Segment | Insight |
|---------|---------|
| **Plan type — Free** | Strong lift: 3.1% → 9.3% (+203%); primary driver of overall conversion gain |
| **Plan type — Basic** | Minimal lift: 3.6% → 3.9% (+6.8%); campaign adds little value |
| **Plan type — Premium** | Moderate lift: 2.8% → 6.2% (+127%) |
| **Device — Mobile** | Strong lift: 2.6% → 7.4% (+185%) |
| **Traffic — Social** | **Negative lift:** 7.8% → 6.1% (−22%); Treatment underperforms Control |
| **Traffic — Referral** | Strong lift: 2.5% → 11.0% (+345%) |
| **Region** | All regions show positive lift; North (+157%) and East (+152%) strongest |

---

## Final Recommendation

### Launch for selected segments

| Action | Detail |
|--------|--------|
| **Launch** | Free-plan users across all regions and devices |
| **Launch** | Organic, Paid Search, Email, and Referral traffic sources |
| **Do not launch** | Social traffic — Treatment underperforms Control |
| **Hold / continue testing** | Basic-plan users — minimal conversion lift justifies further iteration |
| **Monitor** | Support ticket volume, refund rate, and ARPCU for 30 days post-launch |

---

## Risks and Limitations

1. **Sample size** — Only 72 total conversions (22 Control, 50 Treatment); segment-level estimates have high uncertainty.
2. **Time window** — 30-day revenue and engagement window may not capture long-term retention or churn.
3. **Duplicate records** — 8 duplicate user IDs removed; impact on results is minimal.
4. **Missing data** — 14 missing engagement scores (median-filled), 18 missing device types, 24 missing traffic sources (filled as Unknown).
5. **Revenue outliers** — 2 users with revenue > $5,000 flagged but retained for analysis.
6. **No randomization check** — Segment distributions are balanced across groups, but signup date effects were not tested.

---

## Next Steps

1. Roll out Treatment to Free-plan users and non-Social traffic sources within 2 weeks.
2. Increase support team capacity or add self-service onboarding content to handle projected ticket volume.
3. Run a follow-up experiment on Basic-plan users with a tailored campaign variant.
4. Track 60-day retention and LTV for Treatment converters vs Control to validate revenue quality concerns.
5. Re-test Social traffic with a segment-specific onboarding flow.

---

*Supporting files: `outputs/experiment_summary.xlsx`, `analysis/experiment_analysis.xlsx`, `analysis/hypothesis_test_notes.md`, `outputs/kpi_tree.png`, and screenshots in `screenshots/`.*

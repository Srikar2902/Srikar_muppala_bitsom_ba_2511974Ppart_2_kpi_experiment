# Srikar_muppala_bitsom_ba_2511974Ppart_2_kpi_experiment

# Business Experiment Analysis & Performance KPI Framework

## 1. Business Context & Problem Statement
A subscription-based digital platform deployed a redesigned onboarding and activation campaign (Treatment) to replace the legacy onboarding framework (Control). 
* **The Decision**: Whether to launch the treatment campaign globally, reject it, continue testing, or deploy it solely to high-performing tactical user cohorts.
* **Impacted Stakeholders**: Product Engineering, Growth Marketing, Customer Success, Finance, and newly registered users.
* **Target Success Metric**: Paid Conversion Rate and Early Monetization (ARPU).
* **Risks Monitored**: Support ticket spikes, elevated refund rates, or revenue deterioration within specific geographic regions or device segments.
* **Required Evidence**: Statistically significant verification of an increase in paid conversions alongside stable or improving guardrail metrics.

## 2. Dataset Overview & Data Hygiene Checks
The core experiment tracking dataset (`campaign_experiment_data.xlsx`) comprises 1,397 unique user records captured over the experiment lifecycle:
* **Missing Value Treatments**: Null fields within `days_to_convert` were correctly maintained as blank cells to reflect non-converting users without skewing the conditional average calculation. Missing categorical records in `traffic_source` (3 occurrences) were explicitly categorized as "Unknown".
* **Deduplication**: Verified that `user_id` contains 1,397 unique records; zero duplicate rows detected.
* **Data Volume Balance**: Control: 698 users; Treatment: 699 users—confirming an optimal 50/50 traffic split.
* **Sanity & Constraint Validation**: Binary metrics (`visited_landing_page`, `started_trial`, `completed_onboarding`, `converted_to_paid`, `refund_requested`) were restricted exclusively to values of [0, 1].

## 3. Selected North Star Metric
The designated **North Star Metric** is the **Paid Conversion Rate (Users Converted to Paid / Total Users)**.
* **Why it Wins**: While landing page visits and onboarding completions reflect upstream engagement, Paid Conversion Rate directly locks in monetization and validates that the new onboarding flows provide tangible user value worth paying for.
* **Downside Prevention**: Optimizing for conversion alone can attract low-intent users who quickly churn or demand refunds. Thus, it is paired with Revenue per Converted User and Refund Rate guardrails to ensure healthy unit economics.

## 4. KPI Tree Architecture Summary


                             [North Star Metric: Paid Conversion Rate]
                                               │
     ┌─────────────────────────────────────────┼────────────────────────────────────────┐
     ▼                                         ▼                                        ▼
[Driver 1: Landing Page Visit Rate]     [Driver 2: Trial Start Rate]           [Driver 3: Onboarding Completion Rate]
│                                         │                                        │
┌───────┴───────┐                         ┌───────┴───────┐                        ┌───────┴───────┐
▼               ▼                         ▼               ▼                        ▼               ▼
[Traffic      [Page Bounce         [Trial Sign-up   [Card Capture           [First-Session   [Feature Drop-off
Volume]       Rate]               Friction]        Rate]                   Action Rate]     Points]



* **Guardrail Metrics Maintained**: 
  1. 30-Day Support Ticket Rate (Target: < 0.30 per user)
  2. Refund Request Rate (Target: < 2.5%)
  3. Average Days to Convert (Target: Stable or decreasing)

## 5. Statistical Hypothesis Testing Summary
* **Metric Evaluated**: Paid Conversion Rate (Proportion).
* **Test Protocol**: Two-Sample Z-Test for Proportions (Two-Tailed), Alpha ($\alpha$) = 0.05.
* **Baseline Baseline Data**: Control: 7.31% (51/698) | Treatment: 10.87% (76/699).
* **Test Output**: Computed Z-Score = 2.454, P-Value = 0.0141.
* **Decision**: Reject the Null Hypothesis ($H_0$). The Treatment onboarding campaign yields a statistically significant increase in the conversion rate.

## 6. Strategic Executive Recommendation
**Core Action**: **Unconditional Global Launch**. 
The Treatment group outperformed the Control by a relative 48.7% increase in conversion rates, driving ARPU up from $28.00 to $42.00, without inflating refund requests or customer support backlogs. Cohort performance indicates positive returns across all sub-segments, with maximum velocity seen among Mobile and Paid Search segments.

## 7. Repository Artifact Index & Screenshots
* `/outputs/kpi_tree.png` - Visual representation of the core metrics framework.
* `/screenshots/summary_metrics.png` - Preview of the foundational experiment summary table.
* `/screenshots/hypothesis_test_output.png` - Snapshot of the statistical formulas and Z-test output values.

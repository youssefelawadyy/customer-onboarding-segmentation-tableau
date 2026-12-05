# Customer Segmentation & Onboarding Analysis

An educational case study for an e-learning team deciding where to investigate onboarding friction and what to learn about its audience. The analysis separates the rate across eligible registrations from the distribution of responses among survey respondents.

## Check the denominator before comparing cohorts

The onboarding team needs a baseline that includes people who did not complete the survey. At registration grain, 1,288 completions out of 1,713 registrations gives 75.19%. Rate calculations by payment status apply the same numerator and denominator rules within each group. An observed paid/free gap can guide investigation, but the data does not isolate payment as a cause.

The supplied legend describes a broader population than the analytical CSV. Use the supplied rows for the analysis and treat the legend as field guidance. Group registration dates by cohort and use distinct student IDs to avoid counting the same person more than once. Interpret NULL-coded geography and response values as missing.

## Use response distributions for the right decision

The U.S. and India supplied 47.75% of completed surveys. That figure describes completed responses, while the overall KPI describes all registrations. Geography is unavailable for 410 non-completers. A geographic response share is therefore a poor basis for choosing where to intervene or claiming a country-specific completion rate.

## Proposed follow-up

Investigate weaker cohorts and interview free learners about onboarding friction. Set the eligibility and completion event definitions before testing a change. Collect a more reliable acquisition signal before making channel budget decisions. No implemented action or measured business outcome is documented.

## Validation scope

The project owner manually tested the dashboard and confirmed it worked. Codex reviewed saved files and independently checked selected source totals. No independent native application test was performed.

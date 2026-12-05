# Customer Segmentation & Onboarding Analysis

**Tableau · CSV · Excel data dictionary**

**1,713** registrations · **75.19%** survey completion · **20.85 percentage-point** gap between paid and free learners

## Executive summary

An educational case study for an e-learning team deciding where to investigate onboarding friction and what to learn about its audience. The analysis separates the rate across eligible registrations from the distribution of responses among survey respondents.

## Business problem and analytical questions

Which registration cohorts have lower completion? How does completion vary by payment status? What can self-reported geography, discovery channels, and learning interests tell the team?

## Contribution and provenance

Youssef Ahmed presented the Tableau dashboard and analysis as a portfolio project. The source CSV and field legend were supplied for training. A component-by-component account of starter material and owner-authored work is unavailable. Subsequent Codex work independently checked counts and reviewed workbook contents and documentation.

A course-provided e-learning dataset with 1,713 unique student IDs, 10 fields, and registrations from January through June 2023. The training legend describes more than 3,800 individuals and no missing values. Use the supplied analytical extract for counts and interpret literal NULL values as missing where appropriate.

## Methodology and data validation

Count distinct registrations. Divide distinct students marked onboarded by distinct registrations in the same cohort or payment group. Retain non-completers in the baseline denominator. Use a separate valid-response denominator for response distributions and label the denominator on the chart.

## Technical implementation

The packaged workbook contains the **Students Onboarding** dashboard with six worksheets for completion, registration cohorts, discovery, geography, and learning interests. The canonical private workbook is `Customer Segmentation & Onboarding Analysis.twbx`, which contains a Hyper extract. The zero-byte recovery file has no deliverable content.

## Key insights

- **1,288 of 1,713** registrations completed onboarding (**75.19%**).
- Paid learners completed at **77.55%** and free learners at **56.70%**. This is an observed gap, with no causal estimate.
- The U.S. and India accounted for **47.75%** of completed surveys. Geography is missing for 410 non-completers, which limits comparisons by country.

## Business recommendations

Investigate friction among free learners and weaker registration cohorts. Test a targeted change and measure first-time completion against a defined denominator. Validate acquisition attribution before reallocating marketing spend.

## Limitations and QA

The dataset is observational and response fields have missing values. Discovery sources are self-reported. Static dashboard annotations and filter-sensitive measures require readers to keep their populations distinct.

The project owner manually tested the dashboard and confirmed it worked. Codex reviewed saved files and independently checked selected source totals. No independent native application test was performed.

## Explore the project

Read the [case study](docs/case-study.md) for the analytical decisions and interpretation. A cleared native dashboard capture is pending.

## Source acknowledgment

Course-provided e-learning data and accompanying field legend. The original packages and learner-level values are excluded from this release. No third-party material is licensed through this repository.

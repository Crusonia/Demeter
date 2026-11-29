# Glycemic follow-up and whole-grain structure

Public-source review completed November 29, 2026. This note also feeds the
[community data request](https://github.com/Crusonia/Demeter/issues/115).

Two public studies give Demeter different things to test. KoGES shows how
repeated glucose measurements can distinguish observed worsening from observed
recovery, with uneven attendance and diagnosis-dependent testing. The
whole-grain trial measures the 12-week HbA1c response to a specific food
substitution in people already living with type 2 diabetes. Both appraisals
use published results that were known during review. They support design
and source selection. Clinical calibration and independent evaluation remain open.

## KoGES follow-up for issue 57

[Choe et al.](https://doi.org/10.1007/s00125-026-06866-4) followed adults
aged 40–69 at baseline in Ansan and Ansung, South Korea. The paper reports
fitted transitions among glucose categories based on fasting plasma glucose,
two-hour oral glucose tolerance tests (OGTT) and HbA1c. Incident diabetes is
absorbing in the reported glycemic model. The paper also reports a separate
competing-risk analysis with non-diabetes-related death. The two analyses do
not supply the joint risk sets Demeter needs for glucose, diagnosis, death and
observation. Fitted biennial probabilities cannot by themselves identify
Demeter's annual clinical transition and mortality hazards.

The [electronic supplement](https://static-content.springer.com/esm/art:10.1007%2Fs00125-026-06866-4/MediaObjects/125_2026_6866_MOESM1_ESM.pdf)
gives a flow diagram, attendance by wave and missing-data methods. The flow
starts with 10,038 and yields 7,186 after exclusions, including 13 with no
follow-up glycemic assessment. The analytic cohort divides into 4,495 with
normoglycemia and 2,691 with prediabetes. The separate
[Korea NIH inventory](https://www.nih.go.kr/ko/main/contents.do?menuNo=300919)
lists 10,030 at baseline. The study and inventory counts remain separate
until their release and population definitions can be reconciled.

In supplement Table 1, visits 7 and 8 show 4,863 and 5,161 attendees from the
same analytic cohort. At least **298** people attended visit 8 without attending
visit 7, since at most 4,863 visit-8 attendees could also have attended visit 7.
This lower bound identifies no individuals, death counts or glucose results.
It does rule out permanent dropout at the first missed visit for all participants.
The primary analysis carried forward the last observed glycemic label, with
multiple imputation as a sensitivity analysis. An observation model needs to
preserve actual missed visits, later returns and unavailable assays before
applying any sensitivity assumptions.

The Korea NIH inventory links public XLSX codebooks. The integrated codebook's
variable and instrument rows document the following fields. These are source
definitions. Participant-level coverage, cross-wave linkage and completeness
were outside this public review.

| Public codebook | Fields checked | Consequence for Demeter |
| --- | --- | --- |
| Baseline, rows 6, 1217–1222 and 1252 | `AS1_Edate1` in `YYYYMM`, `AS1_Glu0_ORI` and `AS1_Glu120_ORI` in mg/dL, companion `TR` fields and `AS1_Hba1c` in percent | Preserve month-level timing and which assay series was used. The dictionary documents an instrument change in September 2002. |
| Tenth follow-up, rows 6 and 1258–1264 | `AS11_EDATE11` in `YYYYMM`, `AS11_HBA1C` in percent, fasting and 60/120-minute glucose in mg/dL with distinct original and converted fields | Preserve instrument and conversion status. The instructions for 60/120-minute specimens document that participants diagnosed in an earlier wave are excluded from the post-load testing. Code this as eligibility-driven missingness if the source records support it. |

### Minimum aggregate request

Ask the KoGES study team or the Korea NIH steward for an aggregate extract
for the **full cohort eligible for follow-up**, with the exact release and
study exclusions that reproduce the published cohort. Request these items
under the steward's disclosure rules.

1. Counts of ordered observation patterns, by baseline glycemic category,
   age group and sex, with elapsed-month bands and visit indices. Include the
   criteria for mutually exclusive categories, any overlapping test labels,
   assay eligibility, diagnosis confirmation and glucose-lowering treatment.
   Preserve visits with partial measurements and distinguish original from
   converted glucose fields.
2. Counts by interval and prior observed category for scheduled exams,
   attendance, missed exams, later returns, withdrawal or loss, and subsequent
   diagnosis or death. Include the last observed exam/contact and the ordering
   of first diagnosis, death and censoring where known, with separate unknown
   categories. Use actual observations before any carry-forward or imputation.
3. Mortality-linkage eligibility, covered, unlinked and unknown counts,
   censoring dates, and deaths by elapsed interval and last observed category.
   Supply a reconciliation to the prior two items and describe suppressed
   cells. If only marginal tables can be shared, specify which histories and
   event orderings remain unobservable.

To reproduce the published model as a study-specific comparator, separately
ask for the fitting specification, transition intensity matrix with units,
coefficient covariance, observation/emission assumptions if applicable and
the censoring and imputation rules. The
[Korea NIH linked-data process](https://nih.go.kr/ko/main/contents.do?menuNo=300580)
and [updated cohort profile](https://pmc.ncbi.nlm.nih.gov/articles/PMC13585397/)
describe separately governed mortality linkage. Coverage for the 7,186-person
analysis cohort remains to be confirmed. The public study and codebooks are
available now. The needed linked aggregate was not found in those releases.
The preferred first route is a steward-produced aggregate through `koges@korea.kr`.
Korea NIH lists `coda@korea.kr` for mortality-linked releases in its inventory.

## Whole-grain structure for issue 58

[Reynolds et al.](https://doi.org/10.1016/j.ajcnut.2026.101601) randomized 160
New Zealand adults with established type 2 diabetes to more or less processed
whole-grain food packages, 80 per arm. At 12 weeks, the paper reports the
baseline-adjusted less-minus-more difference of **−2.2 mmol/mol HbA1c**
(95% CI −4.2 to −0.1). Endpoint HbA1c was available for 71 in the less-processed
arm and 72 in the more-processed arm. The comparison used available outcomes
according to assigned arm, and the protocol allowed medical-record sampling
results for some missed end visits. The corresponding fasting-glucose difference was
−0.3 mmol/L (95% CI −1.0 to 0.4).

This is a concrete product substitution. The package changed the structure and
form of products such as oats, rice and bread. The authors classified the bread
as NOVA 4 in both arms and the other provided foods as NOVA 1 in both arms.
Record the replacement foods and particle structure explicitly if evaluating
this lever. Household deliveries measure provision. Table 2 reports intake
for 93 participants at 12 weeks, using cooked weights for several foods.
The endpoint supports a study-specific biomarker
comparison in established diabetes. Prediabetes progression, treatment-free
remission, a dose-response or lag curve, and payer spending were outside the
reported comparison. The group's [two-week crossover study](https://doi.org/10.2337/dc20-0263)
provides a shorter glucose-response comparison with a different endpoint.

### Minimum aggregate request

The article directs reasonable data inquiries to corresponding author Andrew
Reynolds (`andrew.reynolds@otago.ac.nz`). The
[registered trial](https://www.anzctr.org.au/Trial/Registration/TrialReview.aspx?id=383347)
states that consent did not cover individual data sharing outside the trial.
Ask for the allowed aggregate scope, along with the public protocol or analysis
plan and the intervention supplement referenced in the paper. Request
arm-by-visit counts for clinic and medical-record measurements, the qualifying
sample window, reasons for unavailable results, and clinically relevant
medication changes where disclosure permits. Ask for the diary denominators
by arm, additional intake summaries with dry versus prepared units, and an
author-run sensitivity analysis of missing endpoints if feasible. Confirm
what can be reproduced in a public report. Those additions could strengthen the
same trial's biomarker benchmark. A bridge to earlier-risk transitions still
needs compatible follow-up in the intended population and an independent
evaluation source.

## What this changes in model design

| Design trace | Reviewable requirement |
| --- | --- |
| [I-01/I-07/I-11/I-12](design/04_MODEL_INPUTS.md) → [F-08, T-05/T-08](design/05_FORMULATION_AND_TESTS.md), [#57](https://github.com/Crusonia/Demeter/issues/57) | Keep glucose measures, diabetes history and observation status distinct. Represent a missed exam followed by a return, a scheduled assay excluded by protocol and a linked death as different observations. Preserve assay changes and unknown coverage. |
| [I-05/I-07/I-11](design/04_MODEL_INPUTS.md) → [F-04, T-05/T-06/T-08](design/05_FORMULATION_AND_TESTS.md), [#58](https://github.com/Crusonia/Demeter/issues/58) | Match the food substitution, population, endpoint and 12-week horizon when evaluating the trial. Retain the possibility of no downstream clinical effect and require independent evidence to quantify a bridge. |
| [P-02](design/02_CAUSAL_LOOPS.md) | The earlier-risk pathway to health care demand and payer spending still needs its clinical and utilization links. |

The public review used the publisher's articles, the KoGES supplement and
public codebooks, and the trial registry. The request items are ready for
maintainer use. No outreach, participant-data acquisition, parameter changes
or model fitting took place for this appraisal.

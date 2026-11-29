# Project Feedback — Macao Visitor Arrivals and Hotel Performance

**Reviewer:** Pu GuanHua (MC644061)  
**Review status:** AI-assisted technical review draft prepared for the named reviewer's confirmation. This document does not yet represent a confirmed independent peer review.  
**Repository reviewed:** https://github.com/ChenWeiLin567/7204final-project-04-team  
**Review date:** 30 November 2026

## Overall assessment

This is a strong and unusually complete course-project repository. Its main strength is not simply the number of files, but the visible evidence chain connecting public data, a monthly integrated panel, analytical result tables, figures, written explanations and verification. The repository makes a clear argument: Macao's visitor volume recovered, while the source-market and trip-type composition changed. It also handles the distinction between association and causation carefully.

The work is suitable for demonstration and review. Before treating the repository as a fully closed production package, I recommend completing a fresh-environment reproduction record, strengthening negative tests and making the remaining prototype-versus-final status distinctions even more explicit.

## Evidence checked during this review

- A 93-month integrated panel from January 2019 to September 2026, with 194.10 million cumulative arrivals and 68.6% mean hotel occupancy.
- T1–T4 result tables covering period means, source-market shares, correlations and same-month recovery indices.
- Six high-resolution analytical figures and an integrated HTML report with interactive views.
- A 39-page final report in PDF and editable Word formats, plus planning documents, presentations and exact speaker notes.
- An analysis notebook, data dictionary, code manual and verification harness.
- The verification result available when this review was prepared: **12/12 checks passed**, including panel coverage, table structures, figure dimensions and 15 key numerical values.

## What the project does particularly well

### 1. Research design and analytical boundaries

The three research questions form a logical sequence: movement, composition and association. The project avoids the common mistake of treating visitor arrivals and hotel occupancy as the same measure. Separate panels preserve their different units, while correlations are reported overall and by period. The repeated statement that association is not causation is appropriate and necessary.

The same-month recovery index is a particularly useful design choice. Comparing each month with its corresponding month in 2019 reduces the risk of interpreting seasonality or the partial 2026 year as a genuine decline. Leaving unobserved months blank rather than assigning zero is also good evidence practice.

### 2. Data engineering and quality control

The one-to-one monthly key, continuous-coverage checks, overnight-plus-same-day reconciliation and the Individual Visit Scheme subgroup rule address real sources of analytical error. T1–T4 provide a compact numerical reference for the report, slides and website. The verification harness checks both expected values and the existence and resolution of visual evidence.

### 3. Visualization and communication

The six figures use suitable encodings for their tasks: time-series panels, period bars, composition and ranking bars, a visitor-type decomposition, a scatterplot and a calendar heatmap. Direct labels, units, periods, sample sizes and source notes allow the figures to be read independently of the surrounding prose. The English F3 legend improves accessibility without changing the underlying data.

The visual critiques are specific rather than generic. Each member's figure is linked to concrete work and a named review responsibility, making the team's contribution easy to understand.

### 4. Repository organisation and reproducibility

The repository includes much more than a final PDF. It preserves the notebook, processed data, result tables, code manual, interactive report, work plans, presentations and original supplied archives. `README.md` and `PROJECT_README.md` distinguish the portfolio overview from detailed verification instructions. The manifest and SHA-256 values add another layer of traceability.

### 5. Responsible sharing

The project uses public aggregate DSEC data and derived outputs, documents academic-use attribution and avoids exposing credentials or personal visitor-level records. The decision not to redistribute raw workbooks is clearly documented. Public source links and a responsible-sharing record make the repository easier to evaluate responsibly.

## Recommended improvements

### Priority 1 — Complete a fresh-environment reproduction record

The current 12/12 result verifies the frozen outputs, but it does not prove that the complete pipeline rebuilds them from raw DSEC inputs in a clean environment. Run the full sequence in a new folder or clean virtual environment and preserve the terminal log, package versions, checksums and resulting file inventory.

**Acceptance evidence:** a reproducibility log showing the five pipeline stages and the final 12/12 verification result, with no manual file edits between stages.

### Priority 2 — Add failure-path and boundary tests

The existing checks are strongest for expected successful outputs. Add explicit tests for a missing month, duplicate month, non-contiguous series, overnight plus same-day totals not reconciling, occupancy outside 0–100%, source shares outside tolerance and IVS being counted twice. These tests should demonstrate that the pipeline refuses unsafe input rather than silently producing a plausible chart.

### Priority 3 — Make completion status fully consistent

The repository distinguishes complete core analysis, a working interactive prototype and closure checks. Keep this distinction consistent across the website, report, README and `SUBMISSION_CHECK.md`. In particular, avoid allowing “complete” to be read as meaning that clean reproduction, interactive polish and final archive approval are all finished.

### Priority 4 — Strengthen numerical traceability for rounded comparisons

Some comparisons, such as the approximate disruption-period Mainland share, are necessarily rounded. Where exact values are available, include a compact table with numerator, denominator, period and rounded share. This would make the 71.2% versus approximately 87.6% comparison easier to verify independently and reduce dependence on chart reading.

### Priority 5 — Test accessibility and mobile presentation

The portfolio is visually clear, but evaluation should also include keyboard navigation, colour contrast, meaningful alternative text and mobile-size figure readability. Add a short accessibility checklist and screenshots at phone width. For the heatmap and dense time-series figures, consider linking to a full-resolution view rather than shrinking the entire chart.

### Priority 6 — Reduce duplication without losing provenance

The repository preserves both extracted project files and original archives. This is useful for traceability but increases size and download time. Consider keeping the original ZIPs as a separate GitHub Release asset while retaining the extracted working files in the main branch. If the archives are retained in-branch, document why both copies are required.

### Priority 7 — Extend sensitivity analysis responsibly

Before adding forecasting or causal language, test how conclusions change when the disruption years are excluded, when using rank-based associations and when adding room supply, room prices, transport capacity or policy variables. If uncertainty is later quantified, a block bootstrap would be more suitable for monthly dependent observations than an independent-row bootstrap. Full-year 2026 data should also be incorporated when available.

## Suggested action plan

| Action | Evidence to retain | Priority |
|---|---|---|
| Run the full pipeline in a clean environment | Commands, environment file, terminal log, output manifest and final verification result | High |
| Add negative and boundary tests | Test cases showing that invalid keys, totals, categories and ranges fail safely | High |
| Review status wording across all outputs | Consistent statement of complete, prototype and closure items | High |
| Add numerator/denominator evidence for rounded comparisons | Small reviewed table linked to F3 and T2 | Medium |
| Check accessibility and mobile readability | Checklist, mobile screenshots and full-resolution figure links | Medium |
| Review archive duplication | Decision and explanation for in-branch archives versus Release assets | Low |
| Extend sensitivity analysis | Period-exclusion results and additional explanatory variables where available | Future work |

## Closing comment

The project already demonstrates strong data-science practice: explicit research questions, careful source handling, appropriate visual encodings, meaningful individual contributions and a reviewer-friendly verification package. The most valuable next step is to prove the entire pipeline in a fresh environment and document the failure cases. That would turn a strong submitted project into an especially robust and reusable analytical product.

---

**Reviewer signature:** Pu GuanHua (MC644061)  
**Confirmation status:** Pending the named reviewer's confirmation. This signature field must not be interpreted as proof that the named reviewer has already approved this AI-assisted draft.

# Credit Risk Model Validation and Monitoring in R and SQL

[![Validate R and SQL](https://github.com/tonykark1/credit-risk/actions/workflows/validate.yml/badge.svg)](https://github.com/tonykark1/credit-risk/actions/workflows/validate.yml)

This project asks whether a compact credit model can rank risk on a public historical dataset, and what its decision threshold costs. It fits a logistic regression and a shallow decision-tree challenger on the UCI South German Credit data, selects between them on a validation set, evaluates once on a held-out test set, and then adds monitoring, explainability, repeated-split robustness, decision-cost sensitivity and executed SQL data controls. All modeling and graphics are in R. The SQL controls run through Python's standard-library SQLite driver.

On the 200-record test set the selected logistic model has AUC 0.750 (conditional bootstrap 95% interval 0.673–0.817) and Brier score 0.1757, against 0.2100 for a constant-score baseline. At the threshold chosen on validation data under an assumed 5:1 cost ratio, it flags 48 of 60 bad credits (80%) and 65 of 140 good credits (46.4%). The model is suitable as an educational benchmark, not for lending decisions: the data are historical and oversampled for bad credits, so scores are not population default probabilities.

![Results](results/project_summary.png)

Further reading: the [validation memo](VALIDATION_MEMO.md), a [one-page results brief](report.html) (open locally in a browser) and the [executed SQL controls](SQL_CONTROLS.md).

## Quick start

Data are bundled, and the pipeline needs only base R with `rpart`. It runs in about two seconds:

```
Rscript analysis.R
```

The first lines of output are the headline test results:

```text
Selected model: Logistic
Test AUC: 0.750 (bootstrap 95%: 0.673 - 0.817)
Test Brier: 0.1757; baseline: 0.2100
Validation-selected threshold: 0.22; assumed FN:FP cost = 5:1
Test cost units: 125; flag nobody: 300; flag everybody: 140
Bad credits flagged: 48 of 60; good credits flagged: 65 of 140
All numerical checks passed.
```

The monitoring, explainability, robustness and decision-cost checks follow, then `python run_sql_checks.py` runs the SQL controls. See [How to run](#how-to-run).

## Validation findings

Scope: an educational benchmark on a public historical dataset. It is not a lending model. The [validation memo](VALIDATION_MEMO.md) and [Limitations](#limitations) give the detail.

| ID | Area | Finding | Severity | Status | Evidence |
|---|---|---|---|---|---|
| F1 | Population | The data are historical and oversampled for bad credits, so scores are not population default probabilities and there is no defined 12-month outcome. | High | Open, accepted. No PD calibration claim is made. | [VALIDATION_MEMO.md](VALIDATION_MEMO.md) |
| F2 | Validation design | There is one 200-record test split and no out-of-time or external validation. | High | Mitigated in part. 50 repeated development splits show a lower logistic Brier score in 48 of them. | `results/robustness_summary.csv`, [ROBUSTNESS.md](ROBUSTNESS.md) |
| F3 | Decision use | The 5:1 cost ratio and the profile shifts are illustrative assumptions. | Medium | Open, accepted. Sensitivity to the cost ratio is reported. | `results/decision_sensitivity.csv`, [DECISION_SENSITIVITY.md](DECISION_SENSITIVITY.md) |
| F4 | Governance | Explanations are associative, and excluding demographic variables does not establish fairness. | Medium | Open, accepted. | [EXPLAINABILITY.md](EXPLAINABILITY.md) |
| F5 | Data controls | Twelve SQL data checks and five fault-injection tests run on every CI build. | Low | Mitigated. All pass. | [SQL_CONTROLS.md](SQL_CONTROLS.md), `results/sql_quality_checks.csv` |

## Results

| Model | Validation Brier | Test AUC | Test Brier |
|---|---:|---:|---:|
| Logistic regression | 0.1805 | 0.750 | 0.1757 |
| Shallow decision tree | 0.1946 | 0.672 | 0.1966 |
| Constant 30% score | 0.2100 | 0.500 | 0.2100 |

Logistic regression was selected by validation Brier score before the test set was scored. Its test Brier score is 16.3% below the baseline. This is one split of a small sample and is not evidence of superiority across populations.

Confusion matrix on the test set at the validation-selected threshold of 0.22:

| Test outcome | Not flagged | Flagged |
|---|---:|---:|
| Good credit | 75 | 65 |
| Bad credit | 12 | 48 |

With a missed bad credit costing 5 units and a flagged good credit costing 1, the test cost is 125 units, against 140 for flagging everyone and 300 for flagging nobody. These are illustrative relative units, not euros or projected savings, and the threshold is specific to this sample and cost assumption.

## How to run

Requirements: R (tested with 4.6.1) with the `rpart` package, which ships with standard R installations, and Python 3.10 or later for the SQL controls (standard library only). Data and completed results are bundled, so nothing needs downloading.

From the project folder:

```
Rscript analysis.R
python run_sql_checks.py
```

`analysis.R` is the entry point. It fits and evaluates the models, writes everything to `results/`, and then sources `monitoring.R`, `explainability.R`, `robustness.R` and `decision_sensitivity.R`. In RStudio, open `credit-risk-r.Rproj` and source `analysis.R`. `run_sql_checks.py` reads the split manifest that `analysis.R` writes, so run it second. The whole pipeline takes well under a minute.

`python ci/run_checks.py` repeats both steps in a fresh temporary folder that contains only scripts, raw data and SQL, then verifies the outputs. The same check runs on GitHub Actions (see [CI.md](CI.md)). Rerunning from a clean copy reproduces every committed CSV in `results/` exactly.

## Method

Data are split 600 / 200 / 200 into training, validation and test sets, stratified by outcome with a fixed seed. Neither model selection nor threshold choice uses the test set.

Eight pre-specified predictors keep the model compact: checking-account status, duration, log loan amount, credit history, savings, employment duration, installment category and other installment plans. Categorical codes are converted to factors using the source codebook rather than treated as continuous numbers, and `bad = 1 - kredit` makes bad credit the positive class. The logistic model is R's binomial `glm`. The tree has maximum depth 3, complexity parameter 0.01 and minimum split size 40. Models are fitted on the training set only and are not refitted after validation, so the chosen threshold applies to the same fitted model.

The threshold minimises the assumed 5:1 cost on the validation set over a grid from 0.05 to 0.95 in steps of 0.01, with ties going to the lowest threshold. The AUC interval comes from 1,000 bootstrap resamples of the test set, holding the fitted model fixed. Calibration is summarised in five equal-count groups of 40 test records, with tied scores assigned by row order.

Age, the combined personal-status/sex field and the foreign-worker field are omitted. This does not establish fairness: remaining predictors can act as proxies, and no fairness audit is claimed.

## Further analyses

Each module has its own write-up with methods, results and limitations.

[Repeated-split robustness](ROBUSTNESS.md). `robustness.R` refits both fixed specifications on 50 stratified 600/200 splits of the 800 development records, excluding the original test set. Logistic regression has mean validation AUC 0.754 and a lower Brier score than the tree in 48 of 50 paired runs. The splits overlap, so this is a descriptive sensitivity check, not a significance test.

[Decision-cost sensitivity](DECISION_SENSITIVITY.md). `decision_sensitivity.R` re-optimises the threshold on validation data for cost ratios from 1:1 to 20:1. The share of records sent to review rises from 13.5% at 1:1 to 97% at 10:1. The selected thresholds and their metrics are measured on the same validation sample, so they are descriptive.

[Explainability](EXPLAINABILITY.md). `explainability.R` ranks predictors by the increase in validation Brier score over 50 permutations each, and decomposes one test-set score exactly into additive log-odds contributions. Checking-account status and duration lead the ranking. This describes the model's associations, not causes.

[Monitoring](MONITORING.md). `monitoring.R` freezes ten bins on training scores and computes the Population Stability Index. Held-out PSI is 0.027. A designed shift in borrower profiles gives PSI 0.720, above an illustrative review threshold of 0.085 taken from the 95th percentile of simulated PSI values. This demonstrates distribution monitoring, not observed temporal drift.

[SQL controls](SQL_CONTROLS.md). `run_sql_checks.py` loads the raw data and split manifest into in-memory SQLite and runs 12 data-quality and split-integrity controls from `sql/`, plus five fault-injection tests confirming that the controls detect deliberately introduced errors. All pass.

## Data

Source: [UCI South German Credit](https://archive.ics.uci.edu/dataset/573/south+german+credit+update), DOI [10.24432/C5QG88](https://doi.org/10.24432/C5QG88), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), retrieved 11 October 2026. The 1,000 records contain 700 good and 300 bad credits from 1973–1975, with bad credits oversampled. This version of the dataset supplies corrected coding information. The original data file, codebook and the source's own reader script (`data/read_SouthGermanCredit.R`, kept unmodified and not used by the pipeline) are in `data/`. All transformations happen in `analysis.R`. The source amount variable is transformed and cannot support a euro loss estimate, and the label concerns contract compliance rather than a documented 12-month default horizon.

## Limitations

Historical data, outcome-dependent sampling, only 200 test observations and a single split limit generalisation. Calibration on this sample does not establish population PD calibration. The bootstrap interval conditions on the fitted model and does not capture training or model-selection uncertainty. No temporal validation, causal interpretation, population correction, deployment readiness or regulatory compliance is claimed. A serious next version would need a current representative dataset, out-of-time validation, repeated training evaluation, a calibration review and justified decision costs.

## Repository layout

| Path | Contents |
|---|---|
| `analysis.R` | Entry point: data preparation, models, evaluation, assertions, main figure |
| `robustness.R`, `decision_sensitivity.R`, `explainability.R`, `monitoring.R` | Further analyses, sourced by `analysis.R` |
| `run_sql_checks.py`, `sql/` | Executed SQL data controls |
| `ci/run_checks.py`, `.github/workflows/validate.yml` | Clean-folder reproduction check, locally and on GitHub Actions |
| `data/` | Raw data and codebook as distributed by UCI |
| `results/` | Committed outputs: metrics, predictions, split manifest, odds ratios, figures, run log and session info |
| `*.md`, `report.html` | Validation memo and per-module write-ups |

`analysis.R` also writes `results/models.rds` (fitted models and the chosen threshold), which is regenerated on each run and not committed. Each script checks its own results with `stopifnot` assertions, covering source dimensions and label counts, convergence, disjoint splits, metric behaviour on known examples, valid predictions and complete result counts.

## License

Code is released under the [MIT License](LICENSE). The data are from UCI under CC BY 4.0, as credited above.

Built with AI assistance. No employer affiliation is implied.

# [`DEVISE`](https://github.com/cwendorf/DEVISE/)

## Articles

This section contains articles for `DEVISE`. They demonstrate workflows for organizing data, computing and formatting results, and presenting mean or median comparisons with several statistical tools.

- [Core Operations](#core-operations)
- [Mean Comparisons](#mean-comparisons)
- [Median Comparisons](#median-comparisons)

---

### Core Operations

`DEVISE` uses a particular workflow and set of functions to organize and handle data and results.

- [Basic Workflow](./basicWorkflow.md): The coding conventions and process used throughout the package.
- [Data Helpers](./dataHelpers.md): Helper functions for data creation, extraction, selection, and manipulation.
- [Pipeline Helpers](./pipelineHelpers.md): Helper functions for streamlining data processing pipelines.
- [Descriptive Statistics](./descriptiveStatistics.md): Obtaining descriptive statistics for later analyses.

### Mean Comparisons

One main purpose of `DEVISE` is to aid in the presentation of a mean comparison after using other methods or packages to calculate the confidence intervals.

- [Mean Comparisons with Direct Input](./directMeanComparisons.md): Uses direct input of confidence intervals from published sources.
- [Mean Comparisons with Base R](./baseMeanComparisons.md): Uses base R to calculate confidence intervals from data.
- [Mean Comparisons with EASI](./easiMeanComparisons.md): Uses `EASI` to calculate the confidence intervals from data and summary statistics.
- [Mean Comparisons with statpsych and spTools](./spToolsMeanComparisons.md): Uses `statpsych` and `spTools` to calculate confidence intervals from summary statistics.
- [Mean Comparisons with backcalc](./backcalcMeanComparisons.md): Uses `backcalc` to infer confidence intervals from incomplete summary and study statistics.
- [Mean Comparisons with confintr](./confintrMeanComparisons.md): Uses `confintr` to calculate parametric and bootstrapped confidence intervals from data.

### Median Comparisons

Similarly, `DEVISE` can aid in the calculation and presentation of a median comparison derived from other packages.

- [Median Comparisons with Direct Input](./directMedianComparisons.md): Uses direct input of confidence intervals from published sources.
- [Median Comparisons with Base R](./baseMedianComparisons.md): Uses base R to calculate median confidence intervals from data.
- [Median Comparisons with statpsych](./statpsychMedianComparisons.md): Uses `statpsych` to calculate median confidence intervals from data.
- [Median Comparisons with backcalc](./backcalcMedianComparisons.md): Uses `backcalc` to infer median confidence intervals from summary and study statistics.

# [`DEVISE`](https://github.com/cwendorf/DEVISE/)

## Mean Comparisons with `EASI`

This vignette demonstrates two workflows with EASI: one using raw data
and one using summary statistics.

- [Calculate Confidence Intervals from Raw Data](#calculate-confidence-intervals-from-raw-data) 
- [Calculate Confidence Intervals from Summary Statistics](#calculate-confidence-intervals-from-summary-statistics)

------------------------------------------------------------------------

### Calculate Confidence Intervals from Raw Data

#### Analyses of the Conditions

Create a factor and outcome vector for the raw-data workflow.

``` r
gl(3, 10, labels = c("Level1", "Level2", "Level3")) -> Factor
c(6, 8, 6, 8, 10, 8, 10, 9, 8, 7, 7, 13, 11, 10, 13, 8, 11, 14, 12, 11, 9, 16, 11, 12, 15, 13, 9, 14, 11, 10) -> Outcome
```

Estimate condition means and intervals from the raw data.

``` r
(Outcome ~ Factor) |> estimateMeans() |> name_rows(c("Level 1", "Level 2", "Level 3")) -> Conditions
```

Format and visualize the condition intervals.

``` r
Conditions |> style_matrix(title = "Table 1a: Means and Confidence Intervals for Conditions")
```

    Table 1a: Means and Confidence Intervals for Conditions 

    -------------------------------------------------------------- 
                   Est         SE         df         LL         UL 
    -------------------------------------------------------------- 
    Level 1      8.000      0.447      9.000      6.988      9.012
    Level 2     11.000      0.699      9.000      9.418     12.582
    Level 3     12.000      0.775      9.000     10.248     13.752 
    -------------------------------------------------------------- 

``` r
Conditions |> plot_conditions(title = "Figure 1a: Means and Confidence Intervals for Conditions")
```

![](figures/easi-case1-conditions-1.png)<!-- -->

#### Analyses of a Comparison

Estimate the comparison intervals for the selected conditions.

``` r
(Outcome ~ Factor) |> filter_rows(Factor == c("Level1", "Level2")) |> estimateComparison() |> name_rows(c("Level 1", "Level 2", "Comparison")) -> Comparison
```

Present the comparison in a formatted table and plot.

``` r
Comparison |> style_matrix(title = "Table 1b: Means and Confidence Intervals for a Comparison")
```

    Table 1b: Means and Confidence Intervals for a Comparison 

    ----------------------------------------------------------------- 
                      Est         SE         df         LL         UL 
    ----------------------------------------------------------------- 
    Level 1         8.000      0.447      9.000      6.988      9.012
    Level 2        11.000      0.699      9.000      9.418     12.582
    Comparison      3.000      0.830     15.308      1.234      4.766 
    ----------------------------------------------------------------- 

``` r
Comparison |> plot_comparison(title = "Figure 1b: Means and Confidence Intervals for a Comparison")
```

![](figures/easi-case1-comparison-1.png)<!-- -->

### Calculate Confidence Intervals from Summary Statistics

#### Analyses of the Conditions

Provide summary statistics to demonstrate the summary-input workflow.

``` r
c(N = 10, M = 8.000, SD = 1.414) -> Level1
c(N = 10, M = 11.000, SD = 2.211) -> Level2
c(N = 10, M = 12.000, SD = 2.449) -> Level3
construct(Level1, Level2, Level3, class = "bsm") -> IndependentSummary
```

Estimate condition intervals from summary statistics.

``` r
IndependentSummary |> estimateMeans() |> name_rows(c("Level 1", "Level 2", "Level 3")) -> Conditions
```

Format and visualize the condition intervals.

``` r
Conditions |> style_matrix(title = "Table 2a: Means and Confidence Intervals for Conditions")
```

    Table 2a: Means and Confidence Intervals for Conditions 

    -------------------------------------------------------------- 
                   Est         SE         df         LL         UL 
    -------------------------------------------------------------- 
    Level 1      8.000      0.447      9.000      6.988      9.012
    Level 2     11.000      0.699      9.000      9.418     12.582
    Level 3     12.000      0.774      9.000     10.248     13.752 
    -------------------------------------------------------------- 

``` r
Conditions |> plot_conditions(title = "Figure 2a: Means and Confidence Intervals for Conditions")
```

![](figures/easi-case2-conditions-1.png)<!-- -->

#### Analyses of a Comparison

Compute the comparison interval for the summary-input workflow.

``` r
construct(Level1, Level2, class = "bsm") |> estimateComparison() |> name_rows(c("Level 1", "Level 2", "Comparison")) -> Comparison
```

Present the comparison in a formatted table and plot.

``` r
Comparison |> style_matrix(title = "Table 2b: Means and Confidence Intervals for a Comparison")
```

    Table 2b: Means and Confidence Intervals for a Comparison 

    ----------------------------------------------------------------- 
                      Est         SE         df         LL         UL 
    ----------------------------------------------------------------- 
    Level 1         8.000      0.447      9.000      6.988      9.012
    Level 2        11.000      0.699      9.000      9.418     12.582
    Comparison      3.000      0.830     15.307      1.234      4.766 
    ----------------------------------------------------------------- 

``` r
Comparison |> plot_comparison(title = "Figure 2b: Means and Confidence Intervals for a Comparison")
```

![](figures/easi-case2-comparison-1.png)<!-- -->

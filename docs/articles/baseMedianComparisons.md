# [`DEVISE`](https://github.com/cwendorf/DEVISE/)

## Median Comparisons with Base R

This vignette demonstrates a median comparison workflow using the base R
for data entry and interval computation, with `DEVISE` for interval
extraction and visualization.

- [Calculate Confidence Intervals from Raw Data](#calculate-confidence-intervals-from-raw-data)

------------------------------------------------------------------------

### Calculate Confidence Intervals from Raw Data

#### Analyses of the Conditions

Enter the data.

``` r
y1 <- c(5.4, 6.1, 6.8, 7.0, 7.2, 7.5, 7.7, 7.9, 8.1, 8.4)
y2 <- c(6.0, 7.2, 8.1, 8.7, 9.0, 9.2, 9.6, 9.9, 10.1, 10.4)
y3 <- c(7.1, 8.0, 9.2, 9.8, 10.0, 10.5, 10.9, 11.3, 11.9, 12.4)
```

Compute confidence intervals for each level.

``` r
wilcox.test(y1, conf.int = TRUE) |> extract_intervals() -> Level1
wilcox.test(y2, conf.int = TRUE) |> extract_intervals() -> Level2
wilcox.test(y3, conf.int = TRUE) |> extract_intervals() -> Level3
rbind(Level1, Level2, Level3) |>
  name_rows(c("Level 1", "Level 2", "Level 3")) ->
  Conditions
```

Format and visualize the condition intervals.

``` r
Conditions |> style_matrix(title = "Table 1a: Median-Based Confidence Intervals for Conditions")
```

    Table 1a: Median-Based Confidence Intervals for Conditions 

    ---------------------------------------- 
              Estimate         LL         UL 
    ---------------------------------------- 
    Level 1      7.250      6.550      7.900
    Level 2      9.000      7.800      9.800
    Level 3     10.200      8.900     11.300 
    ---------------------------------------- 

``` r
Conditions |> plot_conditions(title = "Figure 1a: Median-Based Confidence Intervals for Conditions")
```

![](figures/base-med-case1-conditions-1.png)<!-- -->

#### Analyses of a Comparison

Compute the comparison interval between Level 3 and Level 1 directly.

``` r
wilcox.test(y3, y1, conf.int = TRUE) |> extract_intervals() -> Difference
rbind(Level1, Level3, Difference) |>
  name_rows(c("Level 1", "Level 3", "Comparison")) ->
  Comparison
```

Present the comparison in a formatted table and plot.

``` r
Comparison |> style_matrix(title = "Table 1b: Median-Based Confidence Interval for a Comparison")
```

    Table 1b: Median-Based Confidence Interval for a Comparison 

    ------------------------------------------- 
                 Estimate         LL         UL 
    ------------------------------------------- 
    Level 1         7.250      6.550      7.900
    Level 3        10.200      8.900     11.300
    Comparison      3.000      1.700      4.300 
    ------------------------------------------- 

``` r
Comparison |> plot_comparison(title = "Figure 1b: Median-Based Confidence Interval for a Comparison")
```

![](figures/base-med-case1-comparison-1.png)<!-- -->

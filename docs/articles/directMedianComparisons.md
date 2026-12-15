# [`DEVISE`](https://github.com/cwendorf/DEVISE/)

## Median Comparisons with Direct Input

This vignette shows how to supply medians and their confidence intervals
directly, then use `DEVISE` to assemble, format, and visualize
conditions and comparisons.

- [Use Confidence Intervals from Multiple
  Conditions](#use-confidence-intervals-from-multiple-conditions)
- [Use Confidence Intervals from Multiple
  Studies](#use-confidence-intervals-from-multiple-studies)

------------------------------------------------------------------------

### Use Confidence Intervals from Multiple Conditions

#### Analyses of the Conditions

When working with published studies or secondary data sources, directly
input the reported medians and confidence intervals. This approach is
useful for meta-analyses, literature reviews, or when reconstructing
results from research reports.

``` r
c(Estimate = 7.350, LL = 6.100, UL = 8.100) -> Level1
c(Estimate = 9.100, LL = 7.200, UL = 10.100) -> Level2
c(Estimate = 10.250, LL = 8.000, UL = 11.900) -> Level3
rbind(Level1, Level2, Level3) |> name_rows(c("Level 1", "Level 2", "Level 3")) -> Conditions
```

Format the condition matrix and visualize the intervals.

``` r
Conditions |> style_matrix(title = "Table 1a: Medians and Confidence Intervals for Conditions")
```

    Table 1a: Medians and Confidence Intervals for Conditions 

    ---------------------------------------- 
              Estimate         LL         UL 
    ---------------------------------------- 
    Level 1      7.350      6.100      8.100
    Level 2      9.100      7.200     10.100
    Level 3     10.250      8.000     11.900 
    ---------------------------------------- 

``` r
Conditions |> plot_conditions(title = "Figure 1a: Medians and Confidence Intervals for Conditions")
```

![](figures/direct-med-case1-conditions-1.png)<!-- -->

#### Analyses of a Comparison

Enter the comparison statistics for the selected conditions. The
comparison estimate and interval should come from the source’s reported
median comparison, rather than being calculated by subtracting the two
condition medians and their confidence limits.

``` r
c(Estimate = 2.900, LL = 1.032, UL = 4.768) -> Difference
rbind(Level1, Level2, Difference) |> name_rows(c("Level 1", "Level 2", "Comparison")) -> Comparison
```

Present the comparison in a formatted table and plot.

``` r
Comparison |> style_matrix(title = "Table 1b: Medians and Confidence Intervals for a Comparison")
```

    Table 1b: Medians and Confidence Intervals for a Comparison 

    ------------------------------------------- 
                 Estimate         LL         UL 
    ------------------------------------------- 
    Level 1         7.350      6.100      8.100
    Level 2         9.100      7.200     10.100
    Comparison      2.900      1.032      4.768 
    ------------------------------------------- 

``` r
Comparison |> plot_comparison(title = "Figure 1b: Medians and Confidence Intervals for a Comparison")
```

![](figures/direct-med-case1-comparison-1.png)<!-- -->

### Use Confidence Intervals from Multiple Studies

When synthesizing results from multiple publications, `DEVISE` makes it
easy to organize and present median estimates from different sources.

``` r
c(Estimate = 7.350, LL = 6.100, UL = 8.100) -> Study1
c(Estimate = 9.100, LL = 7.200, UL = 10.100) -> Study2
c(Estimate = 10.250, LL = 8.000, UL = 11.900) -> Study3
rbind(Study1, Study2, Study3) |> name_rows(c("Study 1", "Study 2", "Study 3")) -> Studies
```

Format and visualize median results from multiple sources.

``` r
Studies |> style_matrix(title = "Table 2: Medians and Confidence Intervals Across Studies")
```

    Table 2: Medians and Confidence Intervals Across Studies 

    ---------------------------------------- 
              Estimate         LL         UL 
    ---------------------------------------- 
    Study 1      7.350      6.100      8.100
    Study 2      9.100      7.200     10.100
    Study 3     10.250      8.000     11.900 
    ---------------------------------------- 

``` r
Studies |> plot_conditions(title = "Figure 2: Medians and Confidence Intervals Across Studies")
```

![](figures/direct-med-case2-studies-1.png)<!-- -->

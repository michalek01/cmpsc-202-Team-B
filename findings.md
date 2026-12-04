
## Baseline Comparison & Empirical Synthesis

| ![Comparison Plot (Linear Scale)](assets/comparison_plot.png) | ![Comparison Plot (Log Time Axis)](assets/comparison_plot_log.png) |
| --- | --- |

The left plot uses a linear time axis. The baseline stays close to zero up to about $n = 10$ and then rises quickly to 3.10 seconds at $n = 13$, while the DP line cannot be told apart from zero. The right plot shows the same data with a logarithmic time axis. On this scale the baseline points lie almost on a straight line, which is what exponential growth looks like when only the time axis is logarithmic. The DP algorithm's running time grows more slowly than the baseline's as $n$ increases, rising from 1.7 µs at $n = 2$ to 37 µs at $n = 13$, so the gap between the two lines keeps getting wider.

| $n$ | Coordinates | Baseline (ms) | DP (ms) | Baseline / DP |
| ---: | ---: | ---: | ---: | ---: |
| 4 | 16 | 0.0293 | 0.0039 | 7.5 |
| 7 | 49 | 1.62 | 0.0106 | 153 |
| 10 | 100 | 74.6 | 0.0222 | 3,357 |
| 13 | 169 | 3,095 | 0.0368 | 84,128 |

At $n = 2$ the two algorithms take the same time, about 1.7 µs, since a $2 \times 2$ chart has only 4 valid paths and there is almost no repeated work for the DP to save. By $n = 13$ the DP is about 84,000 times faster than the baseline.

## Reflection & Complexity Analysis

For the DP, `planning.md` gives a running time of $\Theta(nm)$. A slope of 1.024 on the log-log plot means the time grew almost exactly in proportion to the number of coordinates, so the measurements agree with this bound.

For the baseline, `planning.md` gives the upper bound $O(nm3^{n-1})$. On an $n \times n$ chart this is $n^2 3^{n-1}$, so if the time grew exactly like the bound, going from $n$ to $n + 1$ would multiply it by $3((n+1)/n)^2$. The table compares this with the measured ratio of the medians for the larger sizes. The ratios for every size are computed in `src/plots.ipynb`.

| From $n$ | To $n$ | Measured ratio | $3((n+1)/n)^2$ |
| ---: | ---: | ---: | ---: |
| 8 | 9 | 3.49 | 3.80 |
| 9 | 10 | 3.56 | 3.70 |
| 10 | 11 | 3.51 | 3.63 |
| 11 | 12 | 3.48 | 3.57 |
| 12 | 13 | 3.40 | 3.52 |

The measured ratio was below the bound's ratio for every step from $n = 2$ to $13$, not only the ones shown here. This is expected, because the bound assumes three moves from every coordinate, but a coordinate on the left or right edge of the chart has only two. For $n \ge 8$ the measured ratio stays between 3.4 and 3.6, so each step makes the baseline about 3.5 times slower. Even with the smallest ratio we measured for these sizes, 3.4, a single run on a $20 \times 20$ chart would take around 16,000 seconds, or about four and a half hours. We did not run this, so it is only an estimate, but the DP would finish the same chart in well under a millisecond.

Using dynamic programming we where able to create an alogorithm that finds the correct solution from every node at a faster runnign time then our basline. 

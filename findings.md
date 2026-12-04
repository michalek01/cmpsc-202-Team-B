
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

## DP Scalability

| ![DP Scalability (Linear Scale)](assets/scalability_plot.png) | ![DP Scalability (Log-Log)](assets/scalability_plot_log.png) |
| --- | --- |

The second experiment measured only the DP on square charts with side lengths of 100, 250, 500, 1,000, 1,500, and 2,000. These charts contain 10,000 to 4,000,000 coordinates. Each plotted time is the median of five runs on the same chart. The largest chart took approximately 1.08 seconds. The baseline was not measured at these sizes because its exhaustive search was already taking about 3.10 seconds on a $13 \times 13$ chart.

Both plots use the total number of coordinates, $nm$, on the horizontal axis, rather than the side length $n$. The left plot uses linear axes, while the right uses logarithmic axes. Fitting a line to the logarithms of the six coordinate counts and median running times gives a slope of approximately 1.024. Thus, over the measured range, the DP's running time grew approximately in proportion to the number of coordinates. The measurements are stored in [the results CSV](assets/empirical_results.csv), and the plots and fit are produced in [the plotting notebook](src/plots.ipynb).

## Reflection & Complexity Analysis

For the DP, `planning.md` gives a running time of $\Theta(nm)$. A slope of 1.024 on the log-log plot means the time grew almost exactly in proportion to the number of coordinates, so the measurements agree with this bound.

For the baseline, `planning.md` gives the upper bound $O(nm3^{n-1})$, which becomes $O(n^2 3^{n-1})$ on a square chart. For reference, the function $f(n) = n^2 3^{n-1}$ has the ratio $f(n+1)/f(n) = 3((n+1)/n)^2$. The table compares this reference ratio with the measured ratio of median running times for the larger sizes. A Big-O upper bound does not require the measured ratios to equal or stay below this reference ratio. The ratios for every size are computed in `src/plots.ipynb`.

| From $n$ | To $n$ | Measured ratio | $3((n+1)/n)^2$ |
| ---: | ---: | ---: | ---: |
| 8 | 9 | 3.49 | 3.80 |
| 9 | 10 | 3.56 | 3.70 |
| 10 | 11 | 3.51 | 3.63 |
| 11 | 12 | 3.48 | 3.57 |
| 12 | 13 | 3.40 | 3.52 |

For the steps shown in the table, the measured ratios are approximately 3.4 to 3.6. This rapid growth is consistent with the exponential search described in `planning.md`, but these finite measurements do not prove the asymptotic bound. Boundary coordinates have fewer than three legal moves, which makes the bound a loose description of the recursion tree; this fact alone does not determine the ratios of measured running times. Even with the smallest ratio we measured for these sizes, 3.4, a single run on a $20 \times 20$ chart would take around 16,000 seconds, or about four and a half hours. We did not run this, so it is only an estimate, but the DP would finish the same chart in well under a millisecond.

## Conclusion

Both algorithms find the maximum total biomass density score and a valid path from the surface to the ocean floor that achieves it. The DP avoids repeated exploration by computing the best score from the surface to each coordinate once and storing predecessors to reconstruct an optimal path. Its $\Theta(nm)$ running time makes it practical for much larger grids than the exhaustive baseline: in our measurements, it was approximately 84,000 times faster on a $13 \times 13$ chart and processed a $2{,}000 \times 2{,}000$ chart in approximately 1.08 seconds.

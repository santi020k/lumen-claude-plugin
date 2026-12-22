# Data Visualization Selection

## Choose by Question

| Question                               | Component         | Decision rule                                                       |
| -------------------------------------- | ----------------- | ------------------------------------------------------------------- |
| One compact trend                      | `Sparkline`       | Pair with a labeled metric; omit axes and legends.                  |
| Compare categories                     | `BarChart`        | Stack only when the combined total matters.                         |
| Ordered or time-based trend            | `LineChart`       | Preserve missing observations as gaps; use the matching X scale.    |
| Small positive part-to-whole breakdown | `PieChart`        | Prefer bars for precise comparison or more than about seven slices. |
| Relationship between numeric measures  | `ScatterChart`    | Bubble size needs a meaningful third measure.                       |
| Concentration in a labeled matrix      | `Heatmap`         | Use a diverging scale only with a meaningful neutral midpoint.      |
| Daily activity                         | `CalendarHeatmap` | Use date-only identities; omitted days stay missing.                |
| Cohort stages                          | `FunnelChart`     | Preserve stage order; the application calculates conversion rates.  |
| Distribution summaries                 | `BoxPlot`         | Supply precomputed quartiles, whisker bounds, and outliers.         |
| Low-to-high intervals                  | `RangeChart`      | Use the same unit and domain for both bounds.                       |
| Magnitudes and trends together         | `ComboChart`      | Mixed marks must share a meaningful value domain.                   |
| Changes explaining a final balance     | `WaterfallChart`  | Supply signed deltas and explicit totals.                           |
| Ranked categories                      | `LollipopChart`   | Use a common scale with a zero-based stem.                          |
| Reference versus current values        | `DumbbellChart`   | Make both endpoints and their units explicit.                       |
| Actual versus target                   | `BulletChart`     | Use a zero-inclusive domain and meaningful target/range labels.     |
| Binned observations                    | `Histogram`       | Supply bins and counts; unequal widths require density.             |
| Specialized custom plot                | `Chart`           | Use the web escape hatch with Lumen tokens and accessible data.     |

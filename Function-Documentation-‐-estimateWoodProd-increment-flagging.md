## Function Logic
The helper function `flagDiameterIncrements` identifies anomalous stemDiameter values per individualID by comparing time series data that result in increments > 3.5 cm/year (e.g., likely data entry errors). Rows with a stemDiameter that contribute to increments > 3.5 cm/year are iteratively flagged until none remain.

To determine which row(s) is/are responsible for the root cause of the anomaly, the function repeatedly finds the steepest jump between neighboring stemDiameter values, then flags whichever of the two values is more likely to be the bad one. It keeps going until no jump is steeper than the threshold. The detailed steps are:

1. **Set up a flag column**. If the table doesn't already have an `incrementFlag` column, it creates one with every row set to FALSE.

1. **Ignore rows already flagged**. Each pass works only on rows that haven't been flagged yet. Once a reading is flagged, it is treated as if it doesn't exist.

1. **Calculate increment rates**. For the remaining rows, it calculates the absolute annual growth rate between each pair of consecutive values: the change in diameter divided by the years between them.

1. **Stop if increment rates are plausible**. If there are fewer than two rows left, or no step exceeds the empirically determined threshold (3.5 cm/year), the function stops.

1. **Find the worst rate**. The steepest step is the jump between row i - 1 and row i. The root cause must be one of those two readings.

1. **Test each suspect**. For each of the two candidates, it temporarily removes that value and checks the steepest rate that remains. Removing a value connects its neighbors directly, so a bad value creates a steep jump on both sides of it. Removing the true culprit should leave a smoother series.

1. **Flag the most likely suspect**. The value whose removal leaves the smaller worst rate is flagged. If the two are tied, the earlier value is flagged.

1. **Repeat**: The loop returns to step 1, so several bad readings can be flagged one at a time.

## Worked Example
Suppose five stemDiameters (cm) are recorded in consecutive years: 10, 11, 20, 12, and 13. The increments are 1, 9, 8, and 1 cm/year. The steepest is between 11 and 20.

* Removing 11 leaves 10, 20, 12, 13. The worst remaining rate is 10 cm/year.
* Removing 20 leaves 10, 11, 12, 13. The worst remaining rate is 1 cm/year.

The function flags 20, since removing it produces the smoothest series. After that, every remaining increment is < 3.5 cm/year, so the function stops.

## Caveats
* Ties go to the earlier reading. When only two unflagged rows remain, removing either one leaves a single row with no rate to measure, so both candidates score zero. The function then always flags the earlier row, even if the later one is the real problem.
* The function assumes rows are in date order. The rate calculations use row position, so unsorted data will produce meaningless results.
* The function only compares the two ends of the steepest step. It won't consider a culprit further away. This is intentional, but it means a reading that is only mildly off relative to its neighbors may not be caught.
* Absolute rates are employed. Sudden drops and sudden jumps are treated the same way.
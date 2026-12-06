# Questions and answers: data and code

## How was charging rate calculated?

Each run was timed from the first displayed 40% reading to the first displayed 60% reading. The state-of-charge gain is therefore 20 percentage points. Rate is `20 / elapsed_min`. The raw stopwatch readings are kept in `data/raw/known_runs.csv`, and the derived analysis values are in `data/clean/runs.csv`.

## Why recompute rate in the analysis script?

The script recomputes rate from the raw elapsed time and the fixed 20 point window. This keeps the measured quantity visible and makes the calculation easy to check. The derived column in the clean data matches the recomputed value.

## Are there missing data?

No. All 32 device and treatment cells have a recorded run. Each device has four treatments, and the treatment order matches the randomisation table. The stopwatch reading for R31 was corrected to 1:14:43.44, which gives 74.724 min and agrees with the stored elapsed time.

## What does the randomisation script do?

`scripts/randomise.R` sets seed `20261120`, gives each device its own random permutation of the four treatments, and writes the allocation to `data/raw/randomisation.csv` and `data/raw/randomisation.txt`. The seed makes the allocation reproducible. A different seed would give another valid allocation with the same statistical structure.

## How are treatment labels kept consistent?

The script keeps aligned vectors for treatment, charger, and cable. One permutation selects all three values at the same position. A treatment code cannot disagree with its charger or cable label. The table of device by treatment is used to confirm one run in every cell.

## What does the station swap do?

Station 1 starts with 20 W and station 2 starts with 140 W. The chargers swap after run 16. This balances station conditions across power levels and prevents station from being confounded with charger power.

## How does the analysis script fit the model?

The script reads the clean data, sets factor levels, recomputes rate, and checks the device by treatment table. It fits `aov(charge_rate ~ device + charger * cable)` and obtains the residual mean square from `deviance(fit) / df.residual(fit)`. That value is the common denominator for F tests and contrast intervals.

## Why fit a second model?

The second model uses treatment as a single four-level factor. It exists only so `TukeyHSD` can compare all four treatment means. It has the same residual error as the main model.

## How are the planned contrasts implemented?

The script computes the interaction contrast within each device from the four treatment means. It averages those contrasts within the high and low draw classes. Standard errors use the pooled mean square and the group sizes, which are 3 and 5. The high minus low standard error uses `1/3 + 1/5`.

## What do the diagnostic plots check?

`residuals_vs_fitted.png` checks constant variance. `qq_plot.png` checks normality. `interaction_plot.png` shows the charger by cable pattern. Each plot is written with `png()` and closed with `dev.off()`.

## Can the analysis be rerun elsewhere?

Yes. Use R 4.5.2 or later and run both scripts from the repository root. Paths are relative. The scripts write tables to `outputs/tables/` and figures to `outputs/figures/`. With the recorded seed, the allocation is reproducible.

## What should not be inferred from `aov()`?

Device is entered as a fixed block in this course-style ANOVA. This is not a mixed model. The residual mean square is not R squared or a goodness-of-fit measure. Draw class is not entered as a treatment factor. The recomputed rate is a transparent calculation, not a correction of a bad column.

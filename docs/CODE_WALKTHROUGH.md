# Code walkthrough

This note explains what each part of the two scripts does. It follows the current files in `scripts/`. For the reasoning behind the design and model choices, see [question and design](QA_01_QUESTION_AND_DESIGN.md), [analysis and results](QA_02_ANALYSIS_AND_RESULTS.md), and [data and code questions](QA_03_DATA_AND_CODE.md).

## Files and outputs

`scripts/randomise.R` writes the allocation files in `data/raw/`. `scripts/analysis.R` reads `data/clean/runs.csv` and rewrites the files in `outputs/tables/` and `outputs/figures/`. Both scripts use relative paths and are run from the repository root.

## Randomisation script

The script sets seed `20261120` before any random draw. A seed fixes the pseudo-random sequence, so the same allocation is produced on every run.

Three aligned vectors define the four treatments. `treatments` holds the treatment codes. `chargers` and `cables` hold the matching factor levels. The vectors use the same order. When one permutation selects a position, all three values move together. A treatment code cannot disagree with its charger or cable label.

An empty data frame is created with six columns. These are `device_id`, `device`, `slot`, `treatment`, `charger`, and `cable`. The loop over devices 1 to 8 gives each device its own call to `sample(4)`. That call shuffles the integers 1 to 4. The shuffled indices reorder all treatment vectors for that device. Each device therefore receives all four treatments once, in a random order.

`rbind()` appends each four-row device table to the allocation table. After eight iterations, the table has 32 rows. A separate call to `sample(c("140W", "20W"))` decides which charger starts at each station. The written text file records the seed, both starting chargers, and the rule to swap chargers after run 16.

The final three commands are checks. `head()` prints the first rows. `table(device, treatment)` prints an 8 by 4 table used to confirm one run in every block and treatment cell. `station_start` prints the starting allocation.

## Analysis script, data setup

The script creates output directories first. `dir.create()` uses `recursive = TRUE` and suppresses warnings when the directories already exist.

The clean data are read with `stringsAsFactors = FALSE`. Text columns are then converted deliberately with `factor()`. Charger levels are ordered as 20 W then 140 W. Cable levels are ordered as 3 A then 5 A. Draw class is ordered as low then high in the clean data factor definition used by the script. Treatment is built from charger and cable with `paste()`. Device is taken from `device_name`.

Rate is recomputed as `delta_soc / elapsed_min`. The measurement window is fixed at 20 percentage points, so this is the transparent calculation of the response from the recorded time. A device by treatment table checks that all 32 cells are present.

## Model and error term

The main model is fitted with `aov(charge_rate ~ device + charger * cable)`. Device is the block. The star expands to charger, cable, and charger by cable interaction. The residual mean square is computed as `deviance(fit) / df.residual(fit)`. For an `aov` object, `deviance()` is the residual sum of squares. Dividing by 21 residual degrees of freedom gives the pooled error used by the F tests and the contrast intervals.

A second model uses `device + treatment`. This treats the four treatment combinations as one four-level factor. It exists because `TukeyHSD()` can then compare all pairs of treatment means. The residual error is unchanged.

## Treatment means and planned contrasts

`expand.grid()` lists the four charger and cable combinations. `tapply()` obtains each treatment mean. The standard error for each cell mean is `sqrt(MSE / 8)` because each treatment has eight runs.

The within-device contrast is computed from the 8 by 4 matrix of device means. For each device it is the cable difference at 140 W minus the cable difference at 20 W. The four coefficients are `+1`, `-1`, `-1`, and `+1`. The block effect cancels inside each device. `match()` aligns each device row with its draw class.

The high and low groups are averaged separately. Their standard errors use `2 * sqrt(MSE / n)`. The factor 2 comes from the squared contrast coefficients, whose sum is 4. The high minus low standard error uses `2 * sqrt(MSE * (1/n_H + 1/n_L))`. A small local function builds all three 95% intervals using `qt(0.975, 21)`.

These contrasts are exploratory because draw class was defined after measurement. They use the same 21 df error term as the main model.

## Outputs and diagnostics

Three tables are written with `capture.output()` and `write.csv()`. These are the ANOVA table, the treatment cell means, and the planned contrast intervals.

Three figures are written with `png()`. The residual versus fitted plot checks constant variance. The normal Q-Q plot checks residual normality. The interaction plot shows the charger by cable pattern. Each plot is closed with `dev.off()`, which writes the file to disk.

## Rerun checklist

Run the scripts from the repository root with R 4.5.2 or later. Keep the relative directory structure unchanged. `randomise.R` regenerates the allocation files from the fixed seed. `analysis.R` regenerates the tables and figures from the clean data. The printed ANOVA and contrast results should match the committed outputs.

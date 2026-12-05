# Analysis plan

## Model

`Y_ijk = mu + b_i + alpha_j + beta_k + (alpha beta)_jk + epsilon_ijk`

Here `i = 1,...,8` indexes devices, `j = 1,2` indexes charger power, and `k = 1,2` indexes cable type. Device is a block. Charger and cable are fixed effects. The error is independent with mean zero and common variance.

The model is fitted with `aov(charge_rate ~ device + charger * cable)`. Device absorbs between-device differences. Charger, cable, and their interaction each have 1 df.

## Degrees of freedom

There are 32 observations. Subtracting 1 intercept, 7 block effects, 1 charger effect, 1 cable effect, and 1 interaction effect leaves 21 residual degrees of freedom. The residual mean square is the denominator for every F test and contrast interval.

## Additivity

Each block-treatment cell has one observation. Block by treatment interaction cannot be separated from experimental error, so the F tests rely on an additive model. The per-device profile plot across the 4 treatments is the check. A visible non-additive pattern would weaken the pooled error term and must be reported as a limitation.

## Planned contrasts

For device `i`, the within-block interaction contrast is

`d_i = y_i(140W,5A) - y_i(140W,3A) - y_i(20W,5A) + y_i(20W,3A)`

The block effect cancels in `d_i`. The coefficients are `+1, -1, -1, +1`, so `Var(d_i) = 4 sigma^2`.

Let `H` be the high-draw blocks and `L` the low-draw blocks. Define

`delta_H = mean(d_i for i in H)` and `delta_L = mean(d_i for i in L)`

Then `SE(delta_H) = 2 sqrt(MSE / n_H)` and `SE(delta_L) = 2 sqrt(MSE / n_L)`. The difference `delta_H - delta_L` compares the cable effect across power classes. Its standard error is `2 sqrt(MSE (1/n_H + 1/n_L))`.

All three intervals use the same 21 df MSE at 95%. The two draw classes were defined after measurement, so the subgroup statements are exploratory.

## Diagnostics

The residual versus fitted plot checks constant variance. The normal Q-Q plot checks normality. The per-device profile plot checks additivity and shows the source of any interaction. A log-scale refit and a robustness check with run slot as a covariate were also run; neither changes the conclusions.

## Limits

Device type is not randomised. Treatment conclusions apply to the 8 tested devices and do not extend to a random sample of devices. Error variance is not homogeneous across devices. With one run per cell, block by treatment interaction cannot be separated from error, so the F tests are conservative rather than anti-conservative.

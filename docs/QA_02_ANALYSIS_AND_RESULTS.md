# Questions and answers: analysis and results

## What model was fitted?

The model was an additive randomised complete block model with a 2 by 2 factorial treatment structure.

`Y_ijk = mu + b_i + alpha_j + beta_k + (alpha beta)_jk + epsilon_ijk`

Device is a block. Charger and cable are fixed effects. The error is independent with mean zero and common variance. The model was fitted with `aov(charge_rate ~ device + charger * cable)` in R. The star adds both main effects and the charger by cable interaction.

## Why are there 21 error degrees of freedom?

There are 32 observations. The model estimates one intercept, seven device effects, one charger effect, one cable effect, and one interaction effect. Subtracting those 11 terms leaves 21 residual degrees of freedom. The residual mean square is 0.1154 percentage points squared per min squared. It is the denominator for every F test and contrast interval.

## What did the ANOVA show?

| Effect | Df | F | p |
| --- | ---: | ---: | ---: |
| device | 7 | 6.194 | 0.000510 |
| charger | 1 | 15.226 | 0.000821 |
| cable | 1 | 0.197 | 0.661690 |
| charger:cable | 1 | 0.128 | 0.724012 |

The device effect is large, which confirms that blocking was useful. The charger effect was detected. The cable main effect and the charger by cable interaction were not detected.

## What is the charger effect?

The 140 W charger increased charging rate by 0.47 percentage points per min on average, with a 95% confidence interval from 0.22 to 0.72. The effect appears across the tested devices. It does not mean charging rate is proportional to charger power. Phones were often close to their own limit at 20 W, while laptops gained more from the higher supply.

## Why was the cable effect not detected?

A 3 A cable becomes a practical limit only when a device can draw above 60 W. Five of the eight devices stayed below that level under the study chargers. The average cable effect was therefore diluted. This is a non-detection, not proof that cable type never matters. The interval still allows a positive effect.

## What about the high-draw devices?

The draw-class comparison is exploratory because the grouping was defined after measurement. The high-draw within-block contrast was 0.306 with a 95% interval from -0.509 to 1.122. The high minus low contrast was 0.353 with a 95% interval from -0.679 to 1.384. Both intervals include zero. A separate laptop-only cable difference at 140 W was +0.32 with a 95% interval from -0.08 to 0.72. These are different estimates and should not be reported as the same quantity.

## How were the planned contrasts computed?

For each device, the contrast was the cable difference at 140 W minus the cable difference at 20 W. The coefficients on the four treatment means are +1, -1, -1, and +1. The block effect cancels inside each device. High and low groups were then averaged separately. All intervals use the same 21 df error term from the main model.

## Why report Tukey and planned contrasts together?

TukeyHSD compares all pairs of the four treatment means after the fact. The planned contrast answers one question specified in advance: whether the cable effect depends on charger power within a device. They serve different purposes and are reported separately. The planned contrast is the main result for the mechanism question.

## Why not use power draw as a continuous covariate?

The draw-class label is a post hoc binary label, not a calibrated continuous measurement. A linear adjustment is not justified. Blocking also avoids imposing a functional form on device effects.

## What does the additivity assumption mean?

With one observation per device and treatment cell, block by treatment interaction cannot be estimated separately from error. The F tests assume that block and treatment effects add. The per-device profile plot is the check. Profiles differ across device types, so additivity is an approximation. The interaction goes into the error term, which makes the tests conservative rather than anti-conservative.

## What diagnostics were checked?

The residual versus fitted plot checks constant variance. The normal Q-Q plot checks normality. The interaction plot shows the treatment pattern. Variance differs across devices, mainly because the laptops have larger rates. A log-scale refit and a check with run slot as a covariate did not change the conclusions. The original scale is kept for reporting.

## What is the conclusion?

On these eight devices, the 140 W charger was faster than the 20 W charger. No cable main effect or charger by cable interaction was detected. The high-draw results point in the predicted direction, but the intervals include zero. The conclusion is limited to these eight devices, these two chargers, and these two cables.

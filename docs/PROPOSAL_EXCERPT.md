# Proposal excerpt

This note keeps the scientific parts of the original proposal. Administrative details and identifiers are not included.

## Research question

The experiment studies how charger power and cable current rating affect charging rate. The cable question is specific. A standard 3 A USB-C cable caps 20 V power delivery at 60 W. A 5 A e-marked cable can carry more power. Devices that draw less than 60 W cannot distinguish the two cables. Devices that can draw more than 60 W may charge faster with the e-marked cable when the charger can supply enough power.

The proposal predicted a crossover pattern. The cable effect should appear only under the high-power charger, and only on high-draw devices. Low-draw devices serve as within-study controls.

## Treatment structure

The treatment structure is a 2 by 2 factorial.

| Factor | Low level | High level |
| --- | --- | --- |
| Charger power | 20 W USB-C PD unit | 140 W USB-C PD unit |
| Cable | standard 3 A cable | 5 A e-marked cable |

One physical charger was used for each power level throughout the experiment. The same cable model was reused for a given cable treatment.

## Experimental unit and blocking

The experimental unit is one charging session on one device under one treatment. Each session covers the 40% to 60% screen state-of-charge window. The blocking factor is the physical device. Eight USB-C devices were used across phone, tablet, and laptop types.

Devices were blocked because battery capacity, cell chemistry, charge-controller limits, and power negotiation differ across devices. These differences are not randomised away. The block structure allows treatment comparisons within each device.

A device had to complete all four treatments to serve as a complete block. Devices that could not complete the four treatments were excluded.

## Randomisation and replication

Within each device, the four treatments were assigned to four session slots by a computer-generated random permutation with a recorded seed. Sessions ran two at a time, one at each power level, with staggered starts. The charger occupying each station was randomised at the start, and the two chargers were swapped halfway through the experiment.

There was one run per treatment per block. With eight devices, this gives 8 runs per treatment and 32 runs in total. The eight blocks provide replication for the treatment comparisons.

## Response and procedure

The response is charging rate in battery percentage points per minute. It is computed as the state-of-charge gain divided by elapsed minutes. The gain is 20 percentage points in the fixed 40% to 60% window.

Before each run, optimised or adaptive charging and charge limits were disabled. Devices used airplane mode, background applications were closed, and the screen stayed off except for a brief wake on a common schedule. The same settings and timing rules were used for all devices and treatments.

Measurement resolution is limited by the 1% state-of-charge display and 2 min checks. The fixed start and end levels and the within-block comparisons limit the effect of that error.

## Design efficiency

The experiment used 32 runs, each about 15 to 60 min. Two stations ran one session per power level, with total station time of about 8 to 12 h. Devices were discharged off-station under a fixed load between runs.

The complete block structure is balanced and orthogonal. Each treatment has eight runs, and every comparison stays inside one device. The one-run-per-cell design is a time compromise. It leaves block by treatment interaction in the error term.

## Planned analysis

The proposed model was a randomised complete block model with a 2 by 2 factorial treatment structure.

`Y_ijk = mu + b_i + alpha_j + beta_k + (alpha beta)_jk + epsilon_ijk`

Here `i` indexes devices, `j` indexes charger power, and `k` indexes cable type. Device is a block. Charger and cable are fixed effects. The error term is independent with mean zero and common variance.

The planned methods were two-way F tests for charger, cable, and interaction, each with 1 df and 21 error df, plus Tukey comparisons among the four treatment means. The proposal also specified 95% confidence intervals and two planned contrasts. The contrasts compare the charger by cable pattern within high-draw blocks and within low-draw blocks. They use the pooled error term.

The planned tables and plots were an ANOVA table, a table of treatment means with standard errors, a charger by cable interaction plot, a per-device profile plot, residual versus fitted plots, and a normal Q-Q plot. The plan called for residual checks and a log-scale refit if assumptions failed.

The proposal stated the main design limitation explicitly. With one run per block and treatment combination, block by treatment interaction cannot be separated from random error. The F tests therefore rely on an additive model.

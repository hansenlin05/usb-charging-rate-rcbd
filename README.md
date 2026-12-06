# USB Charging Rate Experiment

**A reproducible randomised complete block study of charger power and cable current on 8 USB-C devices.**

This repository contains the measurement protocol, raw and cleaned data, analysis scripts, and outputs for a small experiment on charging speed. Each device was tested once under each of 4 charger and cable combinations, giving 32 runs in total.

## Question

Does charger power change charging speed, and does the effect of a 5 A e-marked cable depend on whether a device can draw more than 60 W? Charger power is 20 W or 140 W. Cable type is a standard 3 A cable or a 5 A e-marked cable. Device is a block because the same device was measured under all 4 treatments.

## Key results

| Effect | Estimate | 95% CI | p |
| --- | --- | --- | --- |
| Charger, 140 W minus 20 W | +0.47 battery percentage points per min | 0.22 to 0.72 | 0.000821 |
| Cable, 5 A minus 3 A | small and not detected | not reported | 0.661690 |
| Charger by cable | not detected | not reported | 0.724012 |

The 140 W charger was faster on every device type. Cable type mattered mainly for high-draw devices, where a 3 A cable can cap USB-C PD at 60 W. On the 3 laptops, the 5 A minus 3 A estimate at 140 W was +0.32 percentage points per min with a 95% CI from -0.08 to 0.72. The interval includes zero, so the cable result is a direction, not a detection.

![Charger by cable interaction](outputs/figures/interaction_plot.png)

## Design

The design is a randomised complete block with 8 devices and 4 treatments. Treatment order within each device was randomised with seed `20261120`, and the 2 chargers swapped stations after run 16 to reduce station confounding. Each session covered the 40% to 60% screen state of charge window, so the response is `20 / elapsed_min` in battery percentage points per minute. Device is a block. Charger and cable are fixed effects.

## Quick start

Use R 4.5.2 or later and run both scripts from the repository root.

```bash
Rscript scripts/randomise.R
Rscript scripts/analysis.R
```

`randomise.R` regenerates the allocation files in `data/raw/`. `analysis.R` reads `data/clean/runs.csv` and rewrites the tables in `outputs/tables/` and the figures in `outputs/figures/`. Paths are relative, so the repository works after cloning without edits.

## Repository layout

| Path | Content |
| --- | --- |
| `data/raw/known_runs.csv` | measured run records before derived columns |
| `data/raw/randomisation.csv` | treatment order for all 8 devices |
| `data/raw/randomisation.txt` | seed, station start, and swap rule |
| `data/clean/runs.csv` | analysis data with derived rate |
| `scripts/randomise.R` | allocation and station randomisation |
| `scripts/analysis.R` | ANOVA, means, contrasts, and diagnostics |
| `outputs/tables/` | ANOVA, cell means, and planned contrasts |
| `outputs/figures/` | residual, Q-Q, and interaction plots |
| `docs/` | collection protocol, analysis plan, proposal excerpt, and Q&A notes |

## Method notes

See [the analysis plan](docs/ANALYSIS_PLAN.md) for the model, degrees of freedom, planned contrasts, and assumption checks. See [the collection protocol](docs/DATA_COLLECTION.md) for device classification, treatment codes, and field definitions.

The question and design notes are split into four short files. [Question and design](docs/QA_01_QUESTION_AND_DESIGN.md) covers the rationale, blocking, randomisation, draw class, station swap, and scope. [Analysis and results](docs/QA_02_ANALYSIS_AND_RESULTS.md) covers the model, ANOVA, effect estimates, contrasts, diagnostics, and interpretation. [Data and code](docs/QA_03_DATA_AND_CODE.md) covers data checks, the randomisation script, model code, contrast code, and reproducibility. [Measurement and data quality](docs/QA_04_MEASUREMENT_AND_DATA_QUALITY.md) covers the reading rule, retained slow runs, device state, uncontrolled variables, and how to describe a negative result.

See [the proposal excerpt](docs/PROPOSAL_EXCERPT.md) for the original research question, treatment structure, response definition, design justification, and planned analysis. See [the glossary](docs/GLOSSARY.md) for plain definitions of design, measurement, and analysis terms. See [the device specifications note](docs/DEVICE_SPECS_AND_PD_MECHANISM.md) for published device facts and the 60 W USB-C PD mechanism. See [the code walkthrough](docs/CODE_WALKTHROUGH.md) for a section-by-section guide to the two scripts.

## Limitations

The 8 devices are a convenience sample. Conclusions about treatments apply to these devices only, not to a random sample of phones, tablets, or laptops. Each block-treatment cell has one run, so block by treatment interaction cannot be separated from error and the F tests rely on an additive model. Variance differs across devices, mainly because the laptops have larger rates. Temperature and battery health were not controlled. Device-specific charge curves are not linear, so rate is not proportional to charger power.

## Maintainer

Hansen Lin.

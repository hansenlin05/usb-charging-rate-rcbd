# Questions and answers: question and design

## What question did the experiment ask?

We asked whether charger power and cable current rating change charging rate, and whether the cable effect appears only on devices that can draw more than 60 W. Charger power had two levels, 20 W and 140 W. Cable type had two levels, a standard 3 A cable and a 5 A e-marked cable. The response was battery percentage points gained per minute in the 40% to 60% state-of-charge window.

## Why use a randomised complete block design?

Each device was measured once under all four charger and cable combinations. That gives one complete block per device and 32 runs in total. Comparisons stay inside one device, so fixed differences between devices are removed before treatment effects are estimated. This matters here because devices differ in battery size, cell chemistry, charge controller limits, and USB-C power negotiation.

## Why is device a block instead of a treatment factor?

Device type cannot be randomised. A phone stays a phone and a laptop stays a laptop. If device type were treated as a treatment factor, the design and the scope of the conclusions would change. The eight devices are a convenience sample, so treatment conclusions are limited to these eight devices under these two chargers and these two cables.

## Why measure rate instead of total charging time?

Total charging time depends strongly on battery capacity. A phone and a laptop can have very different battery sizes, so raw time is not comparable across devices. Rate keeps the comparison fair. The fixed 40% to 60% window also keeps the measurement in a relatively steady part of the charge curve.

## Why use the 40% to 60% window?

At low state of charge, a device may still be ramping up and negotiating power. At high state of charge, many devices taper the current. The middle window is closer to the constant-current portion and gives a cleaner comparison across devices.

## Why only two charger levels and two cable levels?

The two levels test a specific mechanism. A standard 3 A USB-C cable caps 20 V power delivery at 60 W. A 5 A e-marked cable can carry more. The 20 W and 140 W chargers, together with the 3 A and 5 A cables, form a 2 by 2 factorial that can estimate the charger effect, the cable effect, and their interaction.

## What is draw class?

Draw class is a post hoc label for effective draw under the two study chargers. Three devices drew above the 60 W cable cap and were labelled high. Five stayed below it and were labelled low. The check used a display cable and published device specifications. It was not an independently calibrated power measurement. Because the grouping was defined after measurement, subgroup results are exploratory.

## Why did the chargers swap stations?

Two chargers were used at two stations. If one charger stayed at one station for all runs, station effects such as desk position, airflow, or temperature could be confused with charger power. The chargers swapped after run 16, the midpoint of the experiment, so each power level used each station for half of the runs.

## Why one run per device and treatment?

Each run can take from about 15 to 90 min, so one run per cell made the experiment feasible. The eight devices still provide replication for each treatment. The cost is that block by treatment interaction cannot be separated from experimental error. The analysis therefore uses an additive model and reports that assumption as a limitation.

## Were devices excluded?

Devices that could not complete all four treatments were excluded. A complete block requires every treatment in every block. Exclusions happened before randomisation and followed the same rule for all devices.

## What does the design support?

The design supports treatment comparisons within the tested devices. It does not support a claim about a random sample of phones, tablets, or laptops. It also does not separate device by treatment interaction from error. These limits are stated in the repository README and in the analysis plan.

# Questions and answers: measurement and data quality

## How were the readings taken?

A stopwatch started at the first displayed 40% reading and stopped at the first displayed 60% reading. Only elapsed minutes were used in the analysis. The screen state of charge was displayed at 1% resolution. Every device followed the same wake schedule and settings. The raw stopwatch readings are kept in `data/raw/known_runs.csv` and in the notes field of the clean data.

## Why report elapsed time instead of the analysed rate?

Elapsed time is the direct observation. Rate is derived from it. Keeping elapsed time makes the measurement auditable. The response is `20 / elapsed_min` because the window is fixed at 20 percentage points. The formula is stated in the collection protocol.

## Why is the gain always 20 percentage points?

The rule was first displayed 40% to first displayed 60%. The gain is therefore fixed by protocol. The 1% display resolution affects the elapsed time, not the defined width of the window.

## Why were some very slow runs kept?

The slowest runs are laptops at 20 W. About 80 min for a 20 percentage point window is consistent with their battery size and with the 20 W supply limit. Removing those runs would make the charger effect look larger than the data support. They are real observations and were retained.

## Two 20 W runs on the same laptop differ by 22%. Is that a cable effect?

At 20 W both cables are far below the 60 W cap. Cable type cannot create that difference under the study conditions. The spread is more consistent with device state, such as starting temperature, background activity, or charge-management behaviour. The same devices at 140 W show a smaller cable difference. That pattern does not support a cable explanation at 20 W.

## Does the randomisation handle order effects?

Treatment order was randomised inside each device. That spreads time trends across treatments rather than tying one treatment to one slot. A run slot covariate check was also made and did not change the conclusions. The exact diagnostic value is not needed for the main result.

## Is draw class a measured power value?

It is effective draw under the two study chargers, checked against the 60 W cable cap. It is not an independent calibrated power measurement. Published specifications were used as context. The Honor Power device is the clearest example. Its 66 W peak needs a proprietary charger and cable. Under the study chargers its effective ceiling was near 38 W, so it is classified as low draw.

## Who read the screens, and could that introduce bias?

The reading rule was objective: first displayed 40% and first displayed 60%. The same person tracked a given device where possible. The same 1% resolution applied to all runs. The raw times are retained, so the measurement can be checked against the recorded notes.

## Were temperature and battery health controlled?

Temperature was limited by running in the same room and by staggered starts, but it was not measured. Battery health was not recorded for each device. These are limitations. They affect precision and should not be used to select or remove individual runs after seeing the results.

## Any runs were missing or entered twice?

No. All 32 device and treatment cells have one recorded run. The device by treatment table in `scripts/analysis.R` checks that every cell contains one observation. The allocation table and the clean data share the same treatment labels.

## Does a phone with a high percentage per minute charge faster than a laptop?

No. Percentage per minute is relative to battery size. A small battery gains 20 percentage points sooner than a large battery. Absolute rate across different devices is not comparable. That is why every treatment comparison stays inside one device.

## How should a negative result be described?

Use "not detected" rather than "no effect". The cable main effect and interaction were not detected. The intervals still allow some positive effect. A non-detection means the data do not provide enough evidence under this design and sample size. It is not proof that the effect is zero.

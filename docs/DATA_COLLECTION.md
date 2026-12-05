# Data collection protocol

## Response

The response is charging rate in battery percentage points per minute. Each session covers the 40% to 60% screen state of charge window, so `delta_soc` is 20 and `rate = delta_soc / elapsed_min`. `elapsed_min` converts a stopwatch reading such as `10:46.98` into `10 + 46.98/60 = 10.783` minutes.

All labels are ASCII tokens that match the randomisation table. Charger values are `140W` and `20W`. Cable values are `5A` and `3A`. Treatment values are `140W_5A`, `140W_3A`, `20W_5A`, and `20W_3A`. Draw class values are `high` and `low`.

## Devices

| device_id | device_name | device_type | spec_max_W | draw_class |
| --- | --- | --- | --- | --- |
| D1 | MacBookPro14_M2Pro_2023 | laptop | 96 | high |
| D2 | MacBookPro14_M1_2021 | laptop | 96 | high |
| D3 | iPhone16Pro | phone | 30 | low |
| D4 | iPhone17Pro | phone | 40 | low |
| D5 | iPadPro11_4th | tablet | 20 | low |
| D6 | iPhone15ProMax | phone | 27 | low |
| D7 | HonorPower | phone | 66 | low |
| D8 | MacBookAir_M5 | laptop | 70 | high |

Draw class is set by effective draw under the two study chargers against the 60 W cable cap. D7 is rated 66 W only over a private protocol with its own charger. Its ceiling with the study chargers is about 38 W, so it is low.

A 3 A cable caps 20 V USB-C PD at 60 W. A 5 A e-marked cable allows up to 100 W. A 3 A cable can therefore hold a 96 W laptop at 60 W, while a phone drawing below 60 W is unaffected by the cap. This is the mechanism behind the draw-class split.

## Randomisation

Seed `20261120` fixes the order. Each device receives its own random permutation of the 4 treatments. Station 1 starts with 20 W, station 2 starts with 140 W, and the chargers swap after run 16. `scripts/randomise.R` regenerates both `data/raw/randomisation.csv` and `data/raw/randomisation.txt`.

## Fields

| Field | Definition |
| --- | --- |
| `run_id` | unique session label |
| `device_id` | device code, D1 to D8 |
| `device_name` | device model token |
| `draw_class` | high or low effective draw |
| `slot` | treatment position within a device, 1 to 4 |
| `treatment` | charger and cable combination |
| `station` | measurement station, 1 or 2 |
| `charger` | 20W or 140W |
| `cable` | 3A or 5A |
| `soc_start_pct` | starting screen state of charge |
| `soc_end_pct` | ending screen state of charge |
| `delta_soc` | state-of-charge gain, normally 20 |
| `elapsed_min` | elapsed minutes in the window |
| `rate_pct_per_min` | `delta_soc / elapsed_min` |
| `screen_wake_ok` | whether screen wakes followed the common schedule |
| `notes` | stopwatch reading and field notes |

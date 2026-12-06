# Device specifications and USB-C PD mechanism

This note records published device facts that help explain the study results. All links were checked on 2026-12-06. Third-party values are marked. No value here changes the data, randomisation, run labels, or analysis model.

## Sources

| Source | Supports |
| --- | --- |
| [Apple Support, MacBook Pro 14-inch 2023](https://support.apple.com/en-us/111340) | D1 battery, adapter, fast-charge condition, ports |
| [Apple Support, MacBook Pro 14-inch 2021](https://support.apple.com/kb/SP854?locale=en_US) and [technical specifications](https://support.apple.com/en-us/111902) | D2 battery, adapter, fast-charge condition, ports |
| [Apple Support, MacBook Air M5](https://support.apple.com/en-us/126320) | D8 battery, adapter, fast-charge condition, ports |
| [Apple Support, Fast charge a MacBook](https://support.apple.com/en-us/102378) | Fast-charge definition and valid adapter combinations |
| [Apple Support, iPhone 16 Pro](https://support.apple.com/en-us/121031) | D3 fast-charge threshold and USB-C port |
| [Apple Support, iPhone 17 Pro](https://support.apple.com/en-us/125090) | D4 fast-charge threshold and USB-C port |
| [Apple Support, iPad Pro 11-inch 4th generation](https://support.apple.com/en-us/111842) | D5 battery and port |
| [Apple Support, iPhone 15 Pro Max](https://support.apple.com/en-is/111828) | D6 fast-charge threshold and USB-C port |
| [ZOL, iPhone 16 Pro](https://wap.zol.com.cn/1951/1950438/index.html) | D3 battery capacity, third party |
| [ZOL, iPhone 17 Pro](https://wap.zol.com.cn/2140/2139584/index.html) | D4 battery capacity, third party |
| [Honor official, Honor Power](https://www.honor.com/cn/phones/honor-power/) | D7 battery and 66 W condition |
| [Chongdiantou, Honor Power protocol test](https://www.chongdiantou.com/archives/1747277726011.html) | D7 SCP, FCP, PD, and PPS support |

## Published specifications

| ID | Device | Battery | Included adapter | Fast-charge condition | Charging port |
| --- | --- | --- | --- | --- | --- |
| D1 | MacBook Pro 14-inch 2023, M2 Pro | 70 Wh, 69.6 Wh actual | 67 W or 96 W depending on chip | 96 W USB-C adapter | MagSafe 3 and three Thunderbolt 4 ports |
| D2 | MacBook Pro 14-inch 2021, M1 family | 70 Wh, 69.6 Wh actual | 67 W or 96 W depending on chip | 96 W USB-C adapter | MagSafe 3 and three Thunderbolt 4 ports |
| D3 | iPhone 16 Pro | 3,582 mAh, third party | 20 W USB-C adapter is the reference | 20 W or higher gives about 50% in 30 min | USB-C |
| D4 | iPhone 17 Pro | 3,988 mAh, third party | USB-C cable, no adapter in box | 40 W or higher gives about 50% in 20 min | USB-C |
| D5 | iPad Pro 11-inch 4th generation | 28.65 Wh, official | 20 W USB-C adapter | No separate threshold on the Apple spec page | Thunderbolt / USB 4 |
| D6 | iPhone 15 Pro Max | Apple does not publish watt-hours | 20 W USB-C adapter is the reference | 20 W or higher gives about 50% in 30 min | USB-C |
| D7 | Honor Power | 8,000 mAh typical, 7,850 mAh rated | 66 W HONOR SuperCharge adapter and cable | 66 W needs the original adapter and cable over SCP | USB 2.0 Type-C |
| D8 | MacBook Air M5 | 53.8 Wh, official | 40 W Dynamic Power Adapter, 60 W max | 70 W or higher USB PD source | MagSafe 3 and two Thunderbolt 4 ports |

The D8 entry assumes the 13-inch model because the study label does not state a screen size. Apple lists a 15-inch M5 Air with a larger battery. If the study device were the 15-inch model, the D8 battery figure would need to change.

The D2 study label says M1. Apple's 14-inch 2021 page lists M1 Pro and M1 Max. Both share the same 69.6 Wh rating and 96 W fast-charge condition, so the label does not change the relevant specification.

## Charging protocol facts

Apple defines fast charge for the laptops as reaching about 50% in around 30 min with an approved adapter and cable combination. For 14-inch MacBook Pro models introduced in 2021 or later, approved combinations include a 140 W or 96 W USB-C adapter with a USB-C to MagSafe 3 cable or a USB-C charge cable. For MacBook Air models introduced in 2022 or later, approved combinations include 140 W, 96 W, 70 W, and on 13.6-inch models 67 W adapters.

The iPhones and iPad use USB Power Delivery on their USB-C ports. Published thresholds differ by model. The iPhone 16 Pro and iPhone 15 Pro Max use a 20 W reference. The iPhone 17 Pro uses a 40 W reference. The 140 W study charger can satisfy every published threshold when the cable supports the required current. The 20 W study charger is below the iPhone 17 Pro threshold.

Honor Power is the only study device that relies on a proprietary protocol for its peak rate. The 66 W figure needs the original adapter and cable over SCP. With the study chargers, the relevant paths are PD and PPS. A local observation recorded an effective ceiling near 38 W with the study chargers. That observation is lower than the published 66 W PPS ceiling and the two figures are not interchangeable.

## Why the 60 W cable cap matters

A standard 3 A USB-C PD cable caps 20 V operation at 60 W. A 5 A e-marked cable raises the 20 V ceiling to 100 W. At the 20 W charger setting, both cables are far below the cap. The cable type can only change the power limit when both the charger and the device can use more than 60 W.

Published fast-charge thresholds and the 60 W cable cap describe different limits. A 40 W or 96 W adapter rating is what a manufacturer asks for to reach a stated fast-charge time. The 60 W cap is what a standard 3 A cable allows at 20 V. A device drawing less than 60 W cannot distinguish the two cables in this study.

This gives the mechanism for the draw-class split. The three high-draw devices can approach or exceed the cable cap under the 140 W charger. The five low-draw devices stay below it under the study chargers. The grouping is post hoc and is based on effective draw, not on nameplate rating alone.

## What these facts do not establish

Published capacity and adapter ratings do not replace measured device draw. The D7 ceiling near 38 W is a local observation under the study chargers, not a published specification. The D3 and D4 capacities come from third-party listings. No official watt-hour value is used for those devices. Screen state of charge has 1% resolution, and the charge curve is not exactly linear, so rate is not proportional to power.

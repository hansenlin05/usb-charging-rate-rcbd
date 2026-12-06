# Glossary

## Design terms

| Term | Plain definition |
| --- | --- |
| factor | A variable whose levels are set by the researcher. Charger and cable are factors. |
| level | One value of a factor. Charger levels are 20 W and 140 W. |
| treatment | One combination of factor levels. This study has four treatments. |
| treatment factor | A factor assigned deliberately to experimental units so its effect can be estimated. |
| blocking factor | A source of variation that cannot be randomised but can be isolated by grouping similar units. |
| block | A group of experimental units measured under all treatments. Each device is a block. |
| randomised complete block design | A design in which every block receives every treatment once, with treatment order randomised inside each block. |
| factorial design | A design that studies two or more factors and their combinations. |
| 2 by 2 factorial | Two factors with two levels each, giving four treatments. |
| experimental unit | The smallest unit receiving one treatment and producing one response. Here it is one charging session. |
| randomisation | Assigning treatment order by chance to reduce bias and time trends. |
| seed | A number that fixes the random sequence so an allocation can be reproduced. |
| station | A physical charging position. Two stations were used. |
| confounding | Two effects vary together so they cannot be separated. |
| replication | Observing the same treatment in more than one block. |
| slot | The treatment position within one device, from 1 to 4. |
| orthogonal | Treatment counts are balanced across blocks so effects can be estimated separately. |
| balanced | Each treatment has the same number of runs. |
| draw class | A post hoc label for effective draw under the study chargers, either high or low against a 60 W cap. |
| convenience sample | Units chosen for availability rather than random sampling from a defined population. |
| scope of inference | The set of units and conditions to which the conclusions apply. |

## Measurement terms

| Term | Plain definition |
| --- | --- |
| response | The measured outcome. Here it is charging rate. |
| charging rate | Battery percentage points gained per minute. |
| SOC | State of charge, the displayed battery percentage. |
| USB-C PD | USB-C Power Delivery, the standard used to negotiate voltage and current. |
| e-marked cable | A cable with an electronic marker that permits 5 A operation. |
| 60 W cap | The 20 V by 3 A limit of a standard USB-C PD cable. |
| effective draw | The power a device actually receives under the study chargers. |
| fast-charge threshold | The adapter rating needed for a manufacturer's stated fast-charge time. This is not the same as the cable cap. |
| reproducibility | Getting the same results from the same data, code, and seed. |

## Analysis terms

| Term | Plain definition |
| --- | --- |
| ANOVA | Analysis of variance. It compares variation between effects with residual variation. |
| aov | The R function used to fit the analysis-of-variance model. |
| main effect | The average effect of one factor across levels of the other factor. |
| interaction | A situation where the effect of one factor depends on the level of another factor. |
| additive model | A model that assumes block and treatment effects add without a block by treatment term. |
| df | Degrees of freedom, the number of independent pieces of information available for estimation. |
| sum of squares | The accumulated squared deviation attributed to a source. |
| mean square error | Residual sum of squares divided by residual degrees of freedom. It is the denominator for the F tests. |
| F-statistic | The ratio of an effect mean square to the residual mean square. |
| p-value | The probability of a result at least as extreme as the observed one if the null hypothesis were true. |
| residual | Observed value minus fitted value. |
| fitted value | The value predicted by the model. |
| contrast | A planned linear combination of treatment means that answers one specific question. |
| planned contrast | A contrast specified before looking at the response data. |
| post hoc | Chosen after looking at the data. |
| exploratory | Reported as suggestive because the grouping or comparison was defined after measurement. |
| Tukey HSD | A post hoc method that compares all pairs of means while controlling the family-wise error rate. |
| standard error | The estimated standard deviation of an estimator. |
| confidence interval | A range of values compatible with the data at a stated confidence level. |
| Q-Q plot | A quantile-quantile plot used to check whether residuals are close to normal. |
| profile plot | A plot of treatment means for each block, used to check additivity and effect patterns. |
| negative result | A result where the data do not provide enough evidence for an effect. It is not proof that the effect is zero. |

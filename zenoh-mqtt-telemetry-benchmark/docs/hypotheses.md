# Hypotheses

All hypotheses are **working guesses**. They are tested statistically; if the data disagree they are rejected and reported as rejected. Significance level 0.05, Holm correction for multiple comparisons.

| # | H0 (null) | H1 (alternative) | Data and test | Decision |
|---|---|---|---|---|
| 1 | Latency (or bandwidth) of Zenoh + Protobuf is equal to or higher than each other combination | It is lower | Per-run values, each Experiment 1 level. Two-factor ANOVA, then one-sided Zenoh + Protobuf vs each other | Reject H0 for all three comparisons after Holm, and effect-size CI excludes 0 |
| 2 | Zenoh recovery time is equal or longer (and delivery equal or lower) than MQTT | Recovery is shorter and delivery higher | Levels G1 to G4 of Experiment 1. Factorial ANOVA (middleware x level), interaction, one-sided per level | Reject H0 for both metrics at the tested levels |
| 3a | Delivery rate with buffering is equal or lower than without | It is higher | Experiments 1 and 2, per combination. One-sided two-group test | Reject H0 for all four combinations after Holm |
| 3b | Mean delivery with buffering in Experiment 2 is not above 99 % | It is above 99 % | Per combination and duration. One-sample, one-sided | Lower bound of the 95 % CI above 99 % |
| 4 | Index of Zenoh + Protobuf is not higher than the others | It is higher | Index from Experiment 1. Bootstrap (10,000) and weight sensitivity | 95 % CI of the difference excludes 0, and rank 1 in at least 90 % of weight vectors |

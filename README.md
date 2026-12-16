# Zenoh vs MQTT for High-Frequency Multimodal Telemetry

### Performance evaluation of fault-tolerant middleware in a Patch-Dock-Server architecture

![Status](https://img.shields.io/badge/status-research%20in%20progress-orange)
![Phase](https://img.shields.io/badge/phase-experiments%20next-blue)
![Middleware](https://img.shields.io/badge/middleware-Zenoh%20%7C%20MQTT-7048e8)
![Format](https://img.shields.io/badge/format-Protobuf%20%7C%20JSON-2b6cb0)
![Language](https://img.shields.io/badge/python-analysis-3776ab)

**Author:** Syarief Choirul Anwar, Computer Engineering, Faculty of Computer Science, Universitas Brawijaya

![Patch-Dock-Server architecture](zenoh-mqtt-telemetry-benchmark/docs/images/architecture.png)

> **Research in progress.** The problem, theory and method are finished. The experiments have not been run yet. Everything in the "Expected outcomes" part of this page is a **hypothesis**, not a finding. Numbers will only appear in the Results section after they have been measured.

![Research status](zenoh-mqtt-telemetry-benchmark/docs/images/research-status.png)

## Contents

- [Why this research](#why-this-research)
- [Research questions and hypotheses](#research-questions-and-hypotheses)
- [What is being compared](#what-is-being-compared)
- [Experimental design](#experimental-design)
- [Metrics](#metrics)
- [Composite performance index](#composite-performance-index)
- [Statistical analysis](#statistical-analysis)
- [Simulated testbed and assumptions](#simulated-testbed-and-assumptions)
- [Expected outcomes (hypotheses)](#expected-outcomes-hypotheses)
- [How the hypotheses will be tested](#how-the-hypotheses-will-be-tested)
- [Results](#results)
- [Roadmap](#roadmap)
- [Limitations](#limitations)
- [Repository structure](#repository-structure)
- [References](#references)

## Why this research

Wearable health monitoring (Internet of Medical Things) streams several signals at once, for example ECG, PPG, motion and temperature, at high rates. A common design has three tiers:

- **Patch**: the sensor node on the body.
- **Dock**: a gateway that receives data from the patch and forwards it.
- **Server**: the central receiver that stores and analyses the data.

The wireless links in this chain are fragile. Packet loss, jitter and short disconnections can make physiological data arrive late or not at all. Earlier work evaluated middleware and data formats separately and in other domains: Zenoh in robotics and industrial IoT (Zhang et al., 2024; Barón et al., 2025), binary serialization for maritime IoT (Kumar et al., 2026), and MQTT in a health monitor without controlled disturbance (Alshammari, 2023).

No reference study compares **middleware, data format, graded network disturbance and local buffering together** in one patch-dock-server setup. This project does that.

## Research questions and hypotheses

![Research questions, hypotheses and tests](zenoh-mqtt-telemetry-benchmark/docs/images/hypotheses.png)

| | Research question | Working hypothesis (to be tested) |
|---|---|---|
| RQ1 | How do the four middleware and format combinations compare in mean latency and bandwidth? | H1: Zenoh + Protobuf has significantly lower latency and bandwidth than each of the other three. |
| RQ2 | How does increasing disturbance affect recovery time and delivery rate of Zenoh compared with MQTT? | H2: Zenoh recovers faster and delivers a higher share of messages than MQTT. |
| RQ3 | How does local buffering on the dock affect delivery rate, including during a server disconnection? | H3: Buffering raises delivery rate for every combination and keeps it above 99 % during disconnection. |
| RQ4 | Which combination has the highest composite performance index? | H4: Zenoh + Protobuf has the highest index and a rank that is stable when the index weights change. |

Hypotheses are written as null and alternative statements in [`docs/hypotheses.md`](zenoh-mqtt-telemetry-benchmark/docs/hypotheses.md). If the data do not support a hypothesis, it is rejected and reported as rejected. A different combination may turn out better, and that outcome is a valid result.

## What is being compared

### Middleware: Zenoh and MQTT

![MQTT and Zenoh compared](zenoh-mqtt-telemetry-benchmark/docs/images/middleware-comparison.png)

| Aspect | MQTT | Zenoh |
|---|---|---|
| Pattern | Publish-subscribe | Publish-subscribe, query-reply and storage |
| Identifier | Topic names and filters (wildcards) | Key expressions (slash-separated, wildcards) |
| Intermediary | A broker receives and forwards every message | Peer, router or client roles; mesh, star or clique topologies |
| Session and liveness | Clean Start, Session Expiry Interval, Keep Alive with PINGREQ | Scouting (discovery) and liveliness |
| Delivery guarantee | QoS 0 (at most once), QoS 1 (at least once), QoS 2 (exactly once) | Reliable mode |

To keep the comparison fair, both run at an equivalent reliability level: **MQTT QoS 1** and **Zenoh reliable mode**.

### Data format: Protobuf and JSON

![JSON and Protobuf payload size from the literature](zenoh-mqtt-telemetry-benchmark/docs/images/payload-format.png)

JSON is text and carries field names in every message. Protocol Buffers (Protobuf) is binary, uses field numbers from a schema, and is usually much smaller but not readable without the schema. The 418 to 138 byte figure above comes from Kumar et al. (2026) for a 20-field payload. **The sizes for this project's own message will be measured**, not taken from that paper.

The message schema is in [`proto/telemetry.proto`](zenoh-mqtt-telemetry-benchmark/proto/telemetry.proto) and an example in [`proto/sample-message.json`](zenoh-mqtt-telemetry-benchmark/proto/sample-message.json).

```
{"seq":0,"ts_us":1700000000000000,"ecg":[-108,47,1020,1801,-1861],"ppg":[576,3291],"acc":[0.905,0.446,-0.537],"temp":36.66}
```

**Synthetic workload.** The data is generated, not recorded from people, so no ethics approval is needed at this stage.

| Channel | Rate | Samples per message |
|---|---|---|
| ECG | 250 Hz | 5 |
| PPG | 100 Hz | 2 |
| Accelerometer (3 axes) | 50 Hz | 1 |
| Temperature | 1 Hz | 1 (refreshed every second) |

Messages are sent at **50 per second**, with a fixed random seed so every run receives the same load.

## Experimental design

![Experimental design](zenoh-mqtt-telemetry-benchmark/docs/images/experimental-design.png)

A full factorial design with **10 replications per condition**, 640 runs of 300 s each in total.

| | Experiment 1 | Experiment 2 |
|---|---|---|
| Disturbance | Graded packet loss and jitter on both links | Dock-to-server link cut for 10, 30 or 60 s |
| Factors | 2 middleware x 2 formats x 5 levels x 2 buffering | 2 middleware x 2 formats x 3 durations x 2 buffering |
| Conditions | 40 | 24 |
| Runs (x10) | 400 | 240 |
| Answers | RQ1, RQ2, RQ4 | RQ3 (and part of RQ2) |

| Level | Packet loss | Jitter | Meaning |
|---|---|---|---|
| G0 | 0 % | 0 ms | No disturbance (base delay 20 ms) |
| G1 | 1 % | 10 ms | Light |
| G2 | 5 % | 30 ms | Moderate |
| G3 | 10 % | 60 ms | Severe |
| G4 | 20 % | 100 ms | Very severe |

![Timeline of one run](zenoh-mqtt-telemetry-benchmark/docs/images/run-timeline.png)

Each run lasts 300 s: 30 s warm-up, the disturbance window, then recovery. After the generator stops, the system waits 30 s so in-flight messages can arrive before counting. Runs are executed in randomized order, from a clean state, by the same script.

**Pilot first.** Before the main experiment, a pilot of 3 runs per condition checks that the injected disturbance matches the setting, that clocks are consistent, that G1 to G4 degrade performance step by step, and whether 10 replications are enough (10 per group detects a large effect, d about 1.3, at alpha 0.05 and power 0.8). Parameters are frozen and logged before the main data are collected.

## Metrics

| Metric | Definition | Unit |
|---|---|---|
| Latency | Server receive time minus patch send time, per message. Reported as mean per run, with median and 95th percentile. | ms |
| Throughput | Unique messages (and payload bytes) received by the server per second in the measurement window | msg/s, KB/s |
| Bandwidth use | Bytes on the patch-dock and dock-server links, including protocol headers and retransmissions, divided by unique messages received | byte / message |
| Delivery rate | Unique messages received divided by messages sent by the patch, times 100 | % |
| Recovery time | Time from the end of the disturbance until median latency in a 5 s window is back under 1.2 times the G0 median for the same combination, for 10 consecutive seconds. With buffering on, also the time until the dock queue is empty. | s |

```
Mean latency   L = (1/N_rx) * sum_i (t_rx,i - t_tx,i)
Throughput     T = N_rx / delta_t
Delivery rate  R = (N_rx / N_tx) * 100 %
Bandwidth      B = S_byte / N_rx
```

## Composite performance index

![Composite performance index](zenoh-mqtt-telemetry-benchmark/docs/images/composite-index.png)

Throughput, latency and delivery rate are min-max normalised across the four combinations and averaged with equal weights. A combination is declared best **only if** it passes all three checks: the bootstrap 95 % confidence interval of its index difference excludes zero, it ranks first in at least 90 % of 1,000 random weight vectors, and the ranking holds when normalising against G0. Otherwise the report will say that no single best combination can be named.

## Statistical analysis

The unit of analysis is one run (10 independent observations per condition). Significance level 0.05, computed with SciPy and statsmodels in Python.

- Check normality (Shapiro-Wilk) and equal variance (Levene).
- If the assumptions hold: factorial ANOVA and Welch tests. Otherwise: aligned rank transform ANOVA and Mann-Whitney U. Latency and recovery time are log-transformed when right-skewed.
- Multiple comparisons: Holm correction.
- Effect sizes (Cohen's d or Cliff's delta) with 95 % confidence intervals. A significant but tiny difference is not called a meaningful advantage.

| H | Null hypothesis | Test | Decision rule |
|---|---|---|---|
| 1 | Zenoh + Protobuf latency (or bandwidth) is equal to or higher than the others | Two-factor ANOVA, then one-sided Zenoh + Protobuf vs each other | Reject H0 for all three comparisons after Holm, effect-size CI excludes 0 |
| 2 | Zenoh recovery time is equal or longer (and delivery equal or lower) than MQTT | Factorial ANOVA (middleware x level), interaction, one-sided per level | Reject H0 for both metrics at the tested levels |
| 3a | Delivery with buffering is equal or lower than without | One-sided two-group test, per combination | Reject H0 for all four combinations after Holm |
| 3b | Mean delivery with buffering during disconnection is not above 99 % | One-sample one-sided test | Lower bound of the 95 % CI above 99 % |
| 4 | Zenoh + Protobuf index is not higher than the others | Bootstrap (10,000) and weight sensitivity | CI of difference excludes 0 and rank 1 in at least 90 % of weights |

## Simulated testbed and assumptions

A physical patch-dock-server testbed is **not available**, so the runs will be executed on a model-based simulation written in Python. This has an important consequence: only message size and serialization time can be measured directly (from the Protobuf and JSON libraries). Everything else is a **model assumption**, and the study checks how much the conclusions depend on it with a second scenario.

The starting values below are assumptions. They will be reviewed in the pilot, then frozen and logged before any main run.

| Parameter | Starting value (assumption) | Basis |
|---|---|---|
| Message payload size, serialization time | **To be measured** with the JSON and Protobuf libraries | Measured |
| Base one-way delay per link | 20 ms plus jitter (normal, minimum 1 ms) | Design (Experiment 1 table) |
| Middleware processing per link | MQTT 1.0 ms, Zenoh 0.5 ms (log-normal, CV about 0.4). Scenario B: 0.75 ms for both | Assumption |
| Protocol overhead per message | MQTT 23 B plus 4 B PUBACK, Zenoh 12 B, TCP/IP 40 B per segment | MQTT from packet structure, Zenoh assumed |
| Lost-packet recovery | First retransmit after 0.1 s, then doubling | Simplified TCP behaviour |
| Queues | Patch 256 msg. Dock relay 100 msg (no buffering) or 6,000 msg (buffering, 120 s of data) | Design |
| Queue drain after reconnect | 500 msg/s | Assumption |
| Disconnection detection | MQTT 15 s, Zenoh 10 s (each +/- 1 s) | Assumption (1.5x Keep Alive, lease time) |
| Reconnection | MQTT back-off 1, 2, 4, ... up to 120 s. Zenoh 1 s, 2 s, then every 4 s. Handshake about 0.16 s | Assumption, **not verified** against real software |

**Scenario B** repeats all 640 runs with both middleware given the same processing time (0.75 ms). If a conclusion flips between scenario A and B, it depends on the assumed parameters and is reported that way.

## Expected outcomes (hypotheses)

These are the guesses that motivate the experiments. They are written here so they are on record before any data exist.

| Topic | What we expect | What would change our mind |
|---|---|---|
| Payload and bandwidth | Protobuf should cut bandwidth substantially on both middleware, because it is binary and drops field names | Little or no reduction after headers and retransmissions are counted |
| Latency | Small differences between combinations when the link is clean. Differences may vanish at high disturbance because delay and retransmission dominate | A clear, consistent Zenoh advantage at every level |
| Recovery | Zenoh may recover faster because of a shorter assumed detection time and lighter reconnection. This will depend strongly on the assumed parameters | The advantage disappears in scenario B, which would show it is an artifact of the assumptions |
| Buffering | Buffering should raise delivery rate to near 100 % during disconnection, at the cost of much higher latency for the stored messages | Delivery stays below 99 %, or the queue limit is reached |
| Best combination | Zenoh + Protobuf is the working guess, but the index may not separate the combinations because differences can be tiny | Another combination ranks first, or no stable winner |

## How the hypotheses will be tested

This is the concrete procedure that turns each hypothesis into a yes or no. It is written before any data exist, so the decision rules cannot be tuned afterwards. Every step produces a file in `results/`, so the whole chain can be checked.

### Phase A: prepare (shared by all hypotheses)

| Step | Action | Done when | Output |
|---|---|---|---|
| A1 | Build the simulator of patch, dock and server with two links, queues, retransmission, disconnection detection and reconnection for both middleware | One run of each of the 4 combinations completes and writes a log | `simulation/` |
| A2 | Log every message: sequence number, send time, receive time, link bytes, dock queue length, buffering on or off, run id and seed | Replaying a run with the same seed gives identical logs | `data/*.csv` |
| A3 | Measure JSON and Protobuf message size and serialization time on 2,000 generated messages | Mean size and time per format recorded | `results/serialization.csv` |
| A4 | Verify the disturbance: for G1 to G4, run 5 runs and compare the observed loss with the set value | Observed loss within 1 percentage point of the setting | `results/disturbance-check.csv` |
| A5 | Pilot: 3 runs per condition. Check G0 delivery is close to 100 %, G1 to G4 degrade step by step, and estimate variance | Variance estimate known, replication count confirmed (10, or increased) | `results/pilot-summary.md` |
| A6 | Freeze all parameters and seeds, record them, then tag the commit `params-frozen` | Tag exists before any main run starts | `docs/frozen-parameters.md` |

### Phase B: run the experiments

| Step | Action | Count | Output |
|---|---|---|---|
| B1 | Experiment 1, scenario A: 4 combinations x 5 levels x 2 buffering x 10 replications, in randomized order | 400 runs | `data/exp1_A.csv` |
| B2 | Experiment 2, scenario A: 4 combinations x 3 durations x 2 buffering x 10 replications | 240 runs | `data/exp2_A.csv` |
| B3 | Repeat B1 and B2 with equal middleware processing time (scenario B) | 640 runs | `data/exp1_B.csv`, `data/exp2_B.csv` |
| B4 | Compute the five metrics per run (latency, throughput, bandwidth, delivery rate, recovery time) | one row per run | `results/metrics_per_run.csv` |
| B5 | Sanity checks: no duplicate run ids, every run has 12,000 sent messages in the window, no run with a technical failure | All checks pass | `results/data-quality.md` |

### Phase C: test each hypothesis

**H1: Zenoh + Protobuf has lower latency and bandwidth**

1. Take per-run mean latency and bandwidth from Experiment 1, buffering off, one level at a time.
2. Check normality (Shapiro-Wilk) and equal variance (Levene). Log-transform latency if right-skewed.
3. Run a two-factor ANOVA (middleware x format). If assumptions fail, use aligned rank transform ANOVA.
4. Run one-sided comparisons: Zenoh + Protobuf against each of the three other combinations. Welch test, or Mann-Whitney U if assumptions fail.
5. Apply Holm correction across the three comparisons. Compute Cohen's d or Cliff's delta with a 95 % CI.
6. **H1 is accepted** for a level only if all three comparisons are significant after Holm and no effect-size CI includes 0. Report latency and bandwidth separately, per level. If it holds for bandwidth but not for latency, say "partly accepted".

**H2: Zenoh recovers faster and delivers more than MQTT**

1. Take recovery time and delivery rate for levels G1 to G4 of Experiment 1, buffering off.
2. Fit a factorial ANOVA (middleware x level) and read the interaction term.
3. Run one-sided Zenoh-versus-MQTT tests at each level for both metrics, with Holm correction.
4. Repeat with Experiment 2 data (disconnection) as a second line of evidence.
5. Repeat everything on scenario B. **H2 is accepted** only if the Zenoh advantage is significant in scenario A **and** survives scenario B. If it appears only in scenario A, report it as dependent on the assumed detection and reconnection times.

**H3: Buffering raises delivery and exceeds 99 % during disconnection**

1. H3a: for each of the 4 combinations, compare delivery rate with buffering on versus off, using one-sided Mann-Whitney U on Experiments 1 and 2. Holm correction across the 4 combinations.
2. H3b: for each combination and disconnection duration, run a one-sided one-sample test of delivery rate against 99 %. Accept only if the lower bound of the 95 % CI is above 99 %.
3. Record the cost at the same time: mean latency of stored messages, peak dock queue length, and the time until the queue is empty. A gain in delivery that comes with an unacceptable delay must be reported as a trade-off.
4. Check whether the queue limit (6,000 messages) was ever reached in the 60 s case.

**H4: Zenoh + Protobuf has the highest composite index**

1. For every disturbance condition c and combination k, compute mean throughput, latency and delivery rate and min-max normalise them across the four combinations.
2. Compute the index with equal weights and average across conditions.
3. Bootstrap the per-run data 10,000 times and take the 95 % CI of each index difference.
4. Draw 1,000 random weight vectors (uniform Dirichlet) and count how often each combination ranks first.
5. Recompute the index with normalisation against G0 values.
6. **H4 is accepted** only if Zenoh + Protobuf passes all three checks: the CI of its difference to every other combination excludes 0, it ranks first in at least 90 % of weight vectors, and it is first with G0-based normalisation. If not, state that no single best combination can be named.

### Phase D: decide and report

| Step | Action | Output |
|---|---|---|
| D1 | Fill the outcome table below for each hypothesis: accepted, partly accepted or rejected | this README |
| D2 | Generate the figures: latency per level, bandwidth per combination, delivery with and without buffering, recovery time, composite index with CI | `docs/images/` |
| D3 | Compare scenario A and B and list every conclusion that changes | `results/sensitivity.md` |
| D4 | Discuss rejected hypotheses with the same depth as accepted ones | thesis chapters 4 and 5 |

## Results

Not available yet. This table is filled only after Phase C.

| Hypothesis | Outcome | Evidence | Survives scenario B? |
|---|---|---|---|
| H1: lower latency and bandwidth | pending | pending | pending |
| H2: faster recovery, higher delivery | pending | pending | pending |
| H3a: buffering raises delivery | pending | pending | pending |
| H3b: delivery above 99 % during disconnection | pending | pending | pending |
| H4: highest composite index | pending | pending | pending |

## Roadmap

- [x] Problem statement, research questions and hypotheses
- [x] Literature review and research gap
- [x] Method: variables, factorial design, metrics, composite index, statistical plan
- [x] Protobuf schema and sample message
- [ ] Simulator: patch, dock, server, two links, queues, reconnection
- [ ] Measure JSON and Protobuf message size and serialization time
- [ ] Pilot runs (3 per condition) and parameter freeze
- [ ] Main runs: Experiment 1 (400) and Experiment 2 (240), scenario A
- [ ] Sensitivity runs: scenario B (640)
- [ ] Statistical analysis, hypothesis tests, composite index
- [ ] Fill the outcome table, generate the figures, write the discussion
- [ ] Conclusions, then validation on a physical testbed (future work)

Planned effort, following the method chapter: about 3 weeks for the simulator and data logging, 1 week for the pilot, 2 weeks for the main runs, 2 weeks for analysis and 3 weeks for writing.

## Limitations

1. Results from a simulation are model results, not measurements on wearable hardware. Differences between middleware depend on assumed parameters.
2. Network emulation does not cover all real wireless behaviour, for example bursty packet loss.
3. Synthetic data does not reproduce real physiological variation, although delivery performance depends mainly on message size and rate.
4. Only one reliability level per middleware is tested (MQTT QoS 1, Zenoh reliable).
5. Both middleware are assumed to run over an ordered, reliable transport such as TCP. Other transports are not evaluated.
6. Results are specific to the hardware and software versions used and should be generalised to real wearables with care.

## Repository structure

```
.
├── README.md
└── zenoh-mqtt-telemetry-benchmark/
    ├── proto/
    │   ├── telemetry.proto          # Protobuf schema
    │   └── sample-message.json      # example JSON message
    ├── docs/
    │   ├── hypotheses.md            # null / alternative hypotheses
    │   └── images/                  # README figures (PNG) and SVG sources in src/
    ├── simulation/                  # simulator (planned)
    ├── analysis/                    # statistics and plots (planned)
    ├── data/                        # raw per-run logs (not committed)
    └── results/                     # tables and summaries
```

## References

- Alshammari, H. H. (2023). The internet of things healthcare monitoring system based on MQTT protocol. *Alexandria Engineering Journal*, 69, 275-287. https://doi.org/10.1016/j.aej.2023.01.065
- Barón, M., Diez, L., Zverev, M., Juárez, J. R., & Agüero, R. (2025). On the performance of Zenoh in industrial IoT scenarios. *Ad Hoc Networks*, 170, 103784. https://doi.org/10.1016/j.adhoc.2025.103784
- Bray, T. (Ed.). (2017). The JavaScript Object Notation (JSON) data interchange format (RFC 8259). IETF. https://datatracker.ietf.org/doc/html/rfc8259
- Eclipse Zenoh. Crate zenoh [documentation]. https://docs.rs/zenoh
- Google. Protocol Buffers documentation. https://protobuf.dev
- Kumar, N., Falcitelli, M., Kotopulos De Angelis, F., Pagano, P., & Noto, S. (2026). Evaluating binary serialization protocols for IoT/M2M applications over hybrid terrestrial and non-terrestrial networks. *Telecom*, 7(2), 43. https://doi.org/10.3390/telecom7020043
- OASIS. (2019). MQTT version 5.0 (OASIS Standard). https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html
- Zhang, J., Yu, X., Ha, S., Peña Queralta, J., & Westerlund, T. (2024). Comparison of middlewares in edge-to-edge and edge-to-cloud communication for distributed ROS 2 systems. *Journal of Intelligent & Robotic Systems*, 110, 162. https://doi.org/10.1007/s10846-024-02187-z

## How to cite (work in progress)

> Anwar, S. C. *Performance Evaluation of the Fault-Tolerant Zenoh and MQTT Middleware for High-Frequency Multimodal Telemetry Transmission in a Patch-Dock-Server Architecture.* Research in progress, Universitas Brawijaya, 2026.

## Author

**Syarief Choirul Anwar**, Computer Engineering, Universitas Brawijaya. GitHub: [@SYARIEFANWAR](https://github.com/SYARIEFANWAR)

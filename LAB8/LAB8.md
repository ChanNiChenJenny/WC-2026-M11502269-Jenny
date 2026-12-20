# Lab 8: Channel Models and KPM Observation (Student Guide)
> **Notes (OAI v2.4.0):**
> - `grep 'SINR' ue.log` returns nothing in v2.4.0. The UE was started with `--log_config.phy_log_level debug` and the SINR is taken from the `SS-SINR` line. With debug on, iperf3 dropped to 4.55 Mbit/s, so the throughput runs used a UE without debug; SINR was read in separate UE sessions at the same noise setting (−60 / −5).
> - `CARR.PDSCHMCSDist` does not exist in v2.4.0 (0 matches in both logs). MCS statistics from the gNB log (`dlsch_rounds … MCS (0) N`) were used instead. Counts are numbers of statistic lines, and the bad-channel counts only use log lines written after the good run ended.

## Submission Format

Every question requires screenshots **and** a brief explanation.

## Task 1: Confirm the Channel Models Are Active — 15 points

The channel configuration defines `rfsimu_channel_enB0` (downlink) and
`rfsimu_channel_ue0` (uplink), but the gNB and UE each use only one model. The gNB
receives uplink signals, so it applies `ue0`; the UE receives downlink signals,
so it applies `enB0`. Reconnect to both telnet servers and inspect the current
state without modifying it:

```bash
telnet 127.0.0.1 9090
```
```text
channelmod show current
```

```bash
telnet 127.0.0.1 9091
```
```text
channelmod show current
```

Record:

```text
Model index in use by the gNB (port 9090, owner = rfsimulator) = 1
Model name = rfsimu_channel_ue0
Current noise_power_dB = -60

Model index in use by the UE (port 9091, owner = rfsimulator) = 0
Model name = rfsimu_channel_enB0
Current noise_power_dB = -60
```

Submit two screenshots: one of the gNB's `channelmod show current` output and
one of the UE's. Both must show the `model owner` line.

![image](Image/task1-1.jpg)

![image](Image/task1-2.jpg)



Short answer: The same `channelmod_rfsimu.conf` defines both
`rfsimu_channel_enB0` and `rfsimu_channel_ue0`, but only one model on each side is marked `owner: rfsimulator`. What does this tell you about how the channel models are applied to the uplink and downlink directions?

> **Ans**: Each side applies the model only to the signal it **receives**. The gNB receives the uplink, so it owns `ue0` (model 1); the UE receives the downlink, so it owns `enB0` (model 0). The other model on each side shows `owner: not set` and has no effect, which is why only model 1 on the gNB and model 0 on the UE had to be changed.



Grading: Six fields, 6 points; two screenshots, 6 points; short answer, 3 points.

## Run the Good-Channel KPM Measurement (data collection, not graded)

In Terminal E, start the iperf3 server and look up the addresses, using the same
method as Lab 7, Section 8.2:

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201

EXT_DN_IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"

UE_IP=$(ip -br addr show oaitun_ue1 | awk '{print $3}' | cut -d/ -f1)
echo "$UE_IP"
```

> These two variables are available only in the terminal where you set them.
> Run the `iperf3` commands in Sections 7 and 9 in that same terminal.

In Terminal D, start the KPM xApp. If you already built `xapp_kpm_moni` in Lab 7,
you can skip rebuilding it and simply confirm that the file is still present:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
ls build/examples/xApp/c/monitor/xapp_kpm_moni || \
  cmake --build build --target xapp_kpm_moni -j"$(nproc)"

XAPP_DURATION=40 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab8-artifacts/xapp-kpm-good.log
```

Then follow this schedule in Terminal E:

| Time after xApp startup | Action |
|---|---|
| 0–8 seconds | Do nothing |
| At about 8 seconds | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 25` (DL, about 25 seconds) |
| Until 40 seconds | Let the xApp exit on its own |

**Save the iperf3 results summary from this run**; you will need it for Task 2.

![image](Image/supp-iperf-good.jpg)


## Task 2: Good-Channel KPM Evidence — 20 points

Analyze `lab8-artifacts/xapp-kpm-good.log`. Find a **UE-level** report containing fields such as `DRB.UEThpDl` and `RRU.PrbTotDl`. Choose one from the middle of the iperf3 run, when the values are stable; avoid the transition periods of about two seconds at either end. Also find the SINR for that period in the UE log:

```bash
grep 'SINR' lab8-artifacts/ue.log | tail -1
```

Record:

```text
SINR in the UE log = 48.1 dB
Peak DRB.UEThpDl received by KPM during this period = 48244.78 kbps
Corresponding RRU.PrbTotDl = 36 %
Corresponding DRB.RlcSduDelayDl = 4725.05 µs
```

Submit two screenshots: the selected KPM report and the SINR line in the UE log.

![image](Image/task2-1.jpg)

![image](Image/task2-2.jpg)

Short answer: What channel quality would you expect from this SINR value?
> **Ans**: I would expect a very good channel quality. An SS-SINR of 48.1 dB is high enough for the highest MCS with almost no errors. 

Is that expectation consistent with the throughput and PRB utilization reported by KPM?
> **Ans**: Yes. Throughput is high (48244.78 kbps) with low RLC delay (4725.05 µs), and PRB utilization is only 36 % because a high MCS lets each PRB carry more data.

Grading: Four fields, 6 points; two screenshots, 6 points; short answer, 8 points.

## Degrade the Channel and Measure Again (data collection, not graded)

Connect to the UE's telnet server and increase the downlink channel noise to
degrade the channel:

```bash
telnet 127.0.0.1 9091
```
```text
channelmod modify 0 noise_power_dB -5
channelmod show current
```

Confirm that `noise` is now `-5.000000`, then leave telnet. **Change only the UE
side this time**. Leave the gNB side (uplink) at the `-60` value set in
Section 4.5.

Run another measurement:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
XAPP_DURATION=30 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab8-artifacts/xapp-kpm-bad.log
```

| Time after xApp startup | Action |
|---|---|
| 0–6 seconds | Do nothing |
| At about 6 seconds | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 15` (DL, about 15 seconds) |
| Until 30 seconds | Let the xApp exit on its own |

**Save the iperf3 results summary from this run as well.**

![image](Image/supp-iperf-bad.jpg)

## Task 3: Bad-Channel KPM Evidence and Comparison — 30 points

Analyze `lab8-artifacts/xapp-kpm-bad.log` and compare it with the good-channel
data from Task 2.

### Basic comparison table — 14 points

Use the same method as Task 2: select one report from the stable period and
check the corresponding SINR in the UE log. Complete the table:

| Metric | Good channel (Task 2) | Bad channel |
|---|---|---|
| `noise_power_dB` set via telnet | -60 | -5 |
| SINR in the UE log | 48.1 dB | 10.1 dB |
| Peak `DRB.UEThpDl` | 48244.78 kbps | 32689.25 kbps |
| `RRU.PrbTotDl` | 36 % | 60 % |
| `DRB.RlcSduDelayDl` | 4725.05 µs | 17944.68 µs |

Submit a screenshot of a bad-channel KPM report and a screenshot of the bad-channel SINR in the UE log.

![image](Image/task3-1.jpg)

![image](Image/task3-2.jpg)

### Shift in the MCS distribution — 16 points

`CARR.PDSCHMCSDist[BinX=..][BinY=..][BinZ=..]` contains **cumulative counters**.
They accumulate from RIC/gNB startup and are not reset for each measurement.
When comparing the two logs, looking only at which total is larger is
insufficient. Look for bins whose counts are much higher in the bad-channel log than in the good-channel log.

Find the **last complete set** of `CARR.PDSCHMCSDist` entries in each log, from
`BinZ=0` through `BinZ=28`. `BinX` is fixed and can be ignored:

```bash
grep "PDSCHMCSDist" lab8-artifacts/xapp-kpm-good.log | tail -29
grep "PDSCHMCSDist" lab8-artifacts/xapp-kpm-bad.log | tail -29
```

`CARR.PDSCHMCSDist` is not available in v2.4.0 (0 matches in both logs):

![image](Image/task3-3c.jpg)

Record:

```text
Good channel: bin with the largest count (BinZ) = 0 (idle), approximate count = 514
              (largest active bin: BinZ = 28, count = 22)
Bad channel:  bin with the largest count (BinZ) = 0 (idle), approximate count = 147
              (largest active bins: BinZ = 11 and 13, count = 4 each)
In the bad-channel log, which bins have counts at least ten times those of the same bins in the good-channel log?
List the bin numbers: none
```

> **Note:** The "10×" criterion assumes cumulative per-bin counters. My substitute counts are numbers of periodic statistic lines (a handful per bin), measured on a log segment that excludes the good run, so no bin reaches 10× (the largest ratio is 4×, at MCS 13). The evidence of degradation is instead the disappearance of the high-MCS bins (16–28) and the concentration at MCS 10–15.

Submit one screenshot highlighting the same low-MCS bin, or neighboring low-MCS bins, in both the good-channel and bad-channel results.

![image](Image/task3-3a.jpg)

![image](Image/task3-3b.jpg)


Short answer: Did the bin with the largest count change under bad channel conditions? If it did not, what does that mean? Where should you look for the actual evidence of channel degradation?
> **Ans**: No. The largest bin stayed at MCS 0 (idle time) in both logs, so it says nothing about the channel. The actual evidence is in the active MCS values: 28 under the good channel, but never above 15 under the bad channel, together with the HARQ retransmissions and non-zero BLER.

Grading: Comparison table, 14 points (2 points for each of the five bad-channel
metric values, plus 4 points for the correct overall trend); MCS distribution
entries, 10 points; short answer, 6 points.

## Task 4: Why PRB Utilization Alone Cannot Explain the Throughput Drop — 20 points

Using the peak `DRB.UEThpDl` and corresponding `RRU.PrbTotDl` recorded in Tasks 2
and 3, calculate the average data rate carried per 1% PRB utilization:

```text
Good channel: DRB.UEThpDl ÷ RRU.PrbTotDl = 48244.78 ÷ 36 = 1340.13 kbps per 1% PRB utilization
Bad channel: DRB.UEThpDl ÷ RRU.PrbTotDl = 32689.25 ÷ 60 =  544.82 kbps per 1% PRB utilization
Ratio (good ÷ bad) ≈ 2.46 times
```
Short answers:

1. What incorrect conclusion might someone draw by looking only at `RRU.PrbTotDl`, given that the good-channel and bad-channel values are actually very close?
> **Ans**: In my run the PRB values were **not** close (36 % vs 60 %). Looking only at `RRU.PrbTotDl`, one could conclude that the bad channel is simply "busier", or that PRB utilization predicts throughput. In fact the bad channel used **more** PRBs and delivered **less** throughput. PRB utilization measures resource occupancy, not how much data each PRB carries.
2. Which field or fields contain the evidence that distinguishes the two channel conditions?
> **Ans**: `DRB.UEThpDl` and `DRB.RlcSduDelayDl` (4.7 ms → 17.9 ms) in KPM, together with the UE SINR (48.1 → 10.1 dB). Since `CARR.PDSCHMCSDist` is missing, the gNB-log MCS drop (28 → ≤15), the BLER and the HARQ retransmissions serve as the additional evidence.
3. Which conclusion from Lab 7 is being demonstrated again here in a different situation?
> **Ans**: The Lab 7 conclusion that a single KPM metric (here PRB utilization) is not sufficient evidence of throughput or channel quality; several metrics must be read together.

Grading: Three calculation fields, 6 points; the three short answers are worth
5, 4, and 5 points respectively, for a total of 14 points.

## Task 5: What This Experiment Demonstrates, and What It Does Not — 15 points

Complete the table. Each row requires one line of concrete evidence, such as a
log entry, a numerical value, or command output.


| Statement | Supported by this experiment? | Your evidence |
|---|---|---|
| Increasing `noise_power_dB` degrades the quality of the downlink signal received by the UE | Yes | UE SS-SINR 48.1 dB (−60) → 10.1 dB (−5) |
| This experiment proves that a weaker signal in the real world will always cause exactly the same proportional drop in throughput | No | Only two settings in a simulator; SINR fell ~38 dB while throughput fell only ~31 % (37.1 → 25.5 Mbit/s), not proportionally |
| `RRU.PrbTotDl` alone can determine whether channel quality is good or bad | No | Good: 36 % PRB, 48.2 Mbit/s; bad: 60 % PRB, 32.7 Mbit/s. PRB rose while throughput fell |
| This AWGN channel model simulates real-world multipath fading | No | `channelmod show current` shows `type AWGN`, `taps: 1`, `channel length: 1`, `max Doppler: 0`, `Max path delay: 0` |

![image](Image/task5.jpg)

Short answer: Besides `noise_power_dB`, which parameter names appear in the help text for `channelmod modify`? Why were they not used in this experiment?
> **Ans**: `riceanf`, `aoa`, `randaoa`, `plos`, `offset` and `forgetf`. They were not used because this experiment changes only one variable, `noise_power_dB`, which directly sets the received SINR in the single-tap AWGN model.

Grading: Four rows at 3 points each, 12 points total; short answer, 3 points.



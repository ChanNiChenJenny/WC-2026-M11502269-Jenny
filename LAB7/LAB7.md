# Lab 7: O-RAN Near-RT RIC and xApp

## Task 1: E2 Setup and gNB Identity — 25 points

### Step 1: Read the configured identity — 8 points

```bash
cd ~/openairinterface5g
grep -nE 'gNB_ID|mcc =|mnc =|near_ric_ip_addr|sm_dir' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Complete the table:

```text
gNB_ID (hexadecimal) = 0xe00
MCC = 208   MNC = 99
Near-RT RIC IP = 127.0.0.1
SM library path = /usr/local/lib/flexric/
```


The gNB ID is hexadecimal, but the RIC and xApp print it in decimal. Convert it
and include the command and its output in your report:

```bash
printf '%d\n' 0xVALUE
```

```text
gNB_ID in decimal = __3584____
```

![image](Image/1.jpg)

Briefly answer: how do a hexadecimal gNB ID and a decimal RIC Node ID identify
the same gNB?
> **Ans**: `gNB_ID = 0xe00` in the config file equals 3584 in decimal, so they are the same integer in different notations. The gNB sends this gNB_ID to the RIC as its Node ID and the RIC prints it in decimal, so Node ID 3584 is the gNB configured with `gNB_ID = 0xe00`.


Scoring: completed table, 3 points; conversion command and output, 2 points;
explanation, 3 points.

### Step 2: gNB-side evidence — 8 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2 NODE|E2 AGENT|E2.?SETUP' lab7-artifacts/gnb.log
```

Find and record:

```text
E2 Agent initialization: 
    RIC address= **127.0.0.1**
    port= **36421**
Line showing E2 SETUP-REQUEST tx = line __ **110**   ____
Line showing E2 SETUP RESPONSE rx = line ___**111**___
```

![image](Image/2-1.jpg)

Submit one screenshot showing both the `tx` and the `rx` line. Briefly answer:
from the gNB's point of view, what do `tx` and `rx` mean here?
> **Ans**: `tx` means the gNB's E2 Agent transmitted the E2 Setup Request to the RIC; `rx` means the gNB received the E2 Setup Response from the RIC.
Scoring: screenshot, 3 points; three fields, 2 points; explanation, 3 points.

### Step 3: RIC-side evidence and why both sides are needed — 9 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2[ _-]SETUP[ _-]REQUEST|Accepting RAN function' lab7-artifacts/ric.log
```

Record:

```text
RIC E2 SETUP-REQUEST rx = line 16
PLMN reported by the RIC = 001/01 (printed as "1. 1")
Node ID reported by the RIC = 3584
RAN type reported by the RIC = ngran_gNB
One accepted RAN Function = ID 2, ORAN-E2SM-KPM
```
> The config file has MCC 208 / MNC 99; I overrode it to 001 / 01 on the command line to match my Core, so the RIC reports 001/01.

![image](Image/2.jpg)

Complete this table:

| E2 Setup event | Which log proves it | What it establishes |
|---|---|---|
| gNB transmits E2 Setup Request |gnb.log:110 |gNB sent the request |
| RIC receives E2 Setup Request |	ric.log:16 | the request reached the RIC|
| RIC accepts advertised RAN Function(s) |ric.log:17–24 | RIC registered the advertised RAN Functions|
| gNB receives E2 Setup Response |gnb.log:111 | the response returned to the gNB, setup completed|

Briefly answer:

1. Does the Node ID in the RIC log match the decimal value you computed in Step 1? What does that match prove?
   > **Ans**: Yes, the RIC Node ID is 3584, which equals the decimal value of 0xe00 from Step 1. This proves the RIC registered the gNB configured with `gNB_ID = 0xe00`.


2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup completed?
    > **Ans**: `tx` only proves the gNB sent the request. The RIC-side `rx` and acceptance, plus the gNB-side `rx` response, are needed to prove both directions completed.


Scoring: screenshot, 2 points; five fields, 2 points; completed table, 2 points;
two explanations, 3 points.

## Task 2: E42 Setup and E2 Node Discovery — 15 points

Open Terminal D, go to `openair2/E2AP/flexric`, then build and run the Hello
World xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"

./build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
```

Submit **one** screenshot of the xApp output containing all four items below.
Highlight each one.

| Required item in the screenshot | Points |
|---|---:|
| E42 Setup Request transmission and E42 Setup Response reception | 4 |
| The line reporting the number of connected E2 nodes | 3 |
| The `E2 node 0 info` line, including PLMN and RAN type | 3 |
| The line listing supported RAN Function IDs | 2 |

Record:

```text
Connected E2 nodes = **1**
nb_id reported by the xApp = **3584**
Supported RAN Function IDs = **2, 3, 142, 143, 144, 145, 146, 148**
```

![image](Image/3.jpg)

Briefly answer below the screenshot:

1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places does this one configured value now appear in?
   > **Ans**: Yes, both are 3584. The value appears in three places: (1) the gNB config and gNB log (gNB_ID = 0xe00, nb_id = 3584), (2) the RIC log (Node ID 3584), and (3) the xApp output (nb_id 3584).

2. The xApp connects to the RIC, not to the gNB. Why? Name the interface at each end.
   > **Ans**: The xApp does not talk to the gNB directly; it goes through the RIC, which manages the E2 nodes and relays messages. The gNB–RIC link is the E2 interface and the xApp–RIC link is the E42 interface.
   
Scoring: screenshot with four items, 12 points; two explanations, 3 points.

## Run One KPM Measurement Session (data collection, not graded)

Task 3 and Task 4 both analyse the **same log**, produced by the single run in
this section. Collect the data first, then answer the questions.

### 1. Build the KPM monitoring xApp

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_kpm_moni -j"$(nproc)"
```

### 2. Prepare the traffic generator

In Terminal E, start the iperf3 server inside the external DN container and find
its current address:

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201

EXT_DN_IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"
```
![image](Image/4.jpg)
`LISTEN` on port `5201` means the server is ready. Do not assume a fixed
address: the container may receive a different IP after a Core restart. Use the
value `echo` printed in every command below.

Then store the UE address in a variable as well. The UE must already be
running with an `oaitun_ue1` interface, from Sections 4.4 and 4.5:

```bash
UE_IP=$(ip -br addr show oaitun_ue1 | awk '{print $3}' | cut -d/ -f1)
echo "$UE_IP"
```
![image](Image/5.jpg)

```text
External DN IP = 192.168.70.135
UE IP = 10.0.0.2
```

> **Both variables exist only in the terminal that set them.** The `iperf3`
> commands in Section 8.3 must run in that **same terminal** (Terminal E). If
> you switch terminals, or see `Unable to connect to server`, check with
> `echo "$UE_IP" "$EXT_DN_IP"` and re-run the two commands above if needed.

### 3. Run the 100-second measurement

In Terminal D, start the KPM xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric

XAPP_DURATION=100 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab7-artifacts/xapp-kpm.log
```

Then follow this timeline in Terminal E:

| Time after the xApp starts | Action | Sample |
|---|---|---|
| 0 – 15 s | Do nothing | **Idle** |
| about 15 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 30` | **DL** |
| when it finishes | wait a few seconds | — |
| about 55 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -t 30` | **UL** |
| until 100 s | let the xApp finish | — |

`-R` is reverse mode: the external DN sends data to the UE, which is
**downlink**. Without `-R`, the UE sends to the external DN, which is
**uplink**.

**Save both iperf3 summaries**; Task 4 needs them.
`iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 30`

![image](Image/6.jpg)

`iperf3 -B $UE_IP -c $EXT_DN_IP -t 30`

![image](Image/7.jpg)

### 4. Searching the log afterwards

```bash
cd ~/openairinterface5g
grep -n 'SUBSCRIPTION' lab7-artifacts/xapp-kpm.log
grep -n -A 10 'UE ID type' lab7-artifacts/xapp-kpm.log | less
```

![image](Image/8.jpg)

> Run this section once. If something goes wrong and you need to repeat it,
> **redo 8.2 and 8.3 together**, not just the xApp, or the three conditions
> will not line up in time. Rename the old
> `lab7-artifacts/xapp-kpm.log` first so the two runs do not mix.

## Task 3: KPM Subscription and Indication — 20 points

This task analyses `lab7-artifacts/xapp-kpm.log`, produced in Section 8.

### Step 1: Subscription evidence — 10 points

Find lines equivalent to:

```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 ...
[xApp]: SUBSCRIPTION RESPONSE rx
```
![image](Image/9.jpg)

![image](Image/10.jpg)

Record:

```text
RAN_FUNC_ID used = 2
Which Service Model is that ID? = ORAN-E2SM-KPM
```

Submit one screenshot containing both lines. Seeing more than one
request/response pair is normal: the example xApp subscribes to more than one
report style.

Briefly answer: in Task 1 the RIC accepted this RAN Function during E2 Setup.
What does the subscription here add that E2 Setup did not already prove?
> **Ans**: E2 Setup only proved that the gNB advertised KPM and the RIC registered it. The subscription proves the xApp actually requested the service and the gNB accepted and activated it (`SUBSCRIPTION RESPONSE rx`).


Scoring: screenshot, 4 points; two fields, 2 points; explanation, 4 points.

### Step 2: KPM Indication evidence — 10 points

Find one **UE-level** report containing:

```text
KPM ind_msg ...
UE ID type = ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
```
![image](Image/11.jpg)

The xApp also prints long reports beginning with `CARR.PDSCHMCSDist[...]`.
Those are cell-level MCS-distribution reports. They are valid KPM data, but do not use them for this lab.

Submit one screenshot showing `KPM ind_msg` and at least two KPI values.
Briefly answer:

1. What does the arrival of a KPM Indication prove that a Subscription Response alone does not?
    > **Ans**: The Subscription Response only shows that the gNB accepted the subscription. An arriving KPM Indication proves that measurement data actually flowed from the gNB through the RIC to the xApp.


2. Which two KPI values did you pick, and what does each measure?
    > **Ans**: `DRB.UEThpDl` and `DRB.UEThpUl`. `DRB.UEThpDl` is the UE downlink throughput, and `DRB.UEThpUl` is the UE uplink throughput .
       
Scoring: screenshot, 4 points; two explanations, 6 points.

## Task 4: Idle, DL and UL Comparison — 25 points

All three samples come from the **one** xApp run in Section 8, so the
subscription and the reporting period are identical across them.

### Step 1: The three-condition table — 10 points

Select one representative UE-level report per condition and complete:

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
|---|---:|---:|---:|---:|---:|
| Idle |0.00 |0.00 | 0| 0| 10|
| DL (`-R`) | 81466.89| 869.42| 16|4 | 22|
| UL (no `-R`) | 315.44| 46251.92|0 |36 | 76|

Scoring: completed table with three conditions, 7 points; report numbers
identified, 3 points.

### Step 2: Downlink evidence — 6 points

Submit one screenshot of a UE-level KPM report taken during the DL run, plus the matching iperf3 summary. Briefly explain which values show that the direction is downlink.
> **Ans**: `DRB.UEThpDl` is about 81 Mbps (far above `DRB.UEThpUl` at 0.87 Mbps) and `RRU.PrbTotDl` is 16% (versus 4% for `RRU.PrbTotUl`), which show that the traffic direction is downlink. This matches the iperf3 `-R` run (external DN to UE) at 78.1 Mbits/sec.

![image](Image/6.jpg)

![image](Image/11.jpg)

### Step 3: Uplink evidence — 6 points

Submit one screenshot of a UE-level KPM report taken during the UL run, plus the matching iperf3 summary. Briefly explain which values show that the direction is uplink.
> **Ans**: `DRB.UEThpUl` is about 46 Mbps (far above `DRB.UEThpDl` at 0.32 Mbps) and `RRU.PrbTotUl` is 36% (versus 0% for `RRU.PrbTotDl`), which show that the traffic direction is uplink. This matches the iperf3 run without `-R` (UE to external DN) at 34.0 Mbits/sec.

![image](Image/14.jpg)

![image](Image/15.jpg)

### Step 4: Comparison — 3 points

Compare the three rows. State which KPI changed most clearly in each direction.

> **Ans**: The clearest downlink change is `DRB.UEThpDl` (0 → 81466.89 kbps), and the clearest uplink change is `DRB.UEThpUl` (0 → 46251.92 kbps). The opposite direction is non-zero because of TCP ACKs and control signalling, and UL is lower than DL because the TDD configuration has more downlink resources.



Two results are expected and are not errors:

- Values in the opposite direction are not zero. TCP acknowledgements, HARQ feedback and control signalling all use the other direction.
- UL throughput is lower than DL. This gNB uses a TDD configuration with more downlink than uplink resources.

Do not expect the KPM throughput and the iperf3 throughput to be numerically equal. They are measured at different layers over different time windows.

## Task 5: Assemble the Procedure and Find Its Boundary — 15 points

### Step 1: Draw the full MSC — 7 points

Draw a Message Sequence Chart with **three** lifelines, in this order:

```text
KPM xApp        Near-RT RIC        gNB (E2 Agent)
```

Include these messages in the correct order and direction:

1. E2 Setup Request
2. E2 Setup Response
3. E42 Setup Request
4. E42 Setup Response
5. RIC Subscription Request (RAN_FUNC_ID 2)
6. RIC Subscription Response
7. RIC Indication carrying a KPM report (mark that it repeats periodically)

Label every message with your own evidence: a log file and a line number.
You may draw by hand or use Mermaid, draw.io, or another tool.

Scoring: correct order, 3 points; correct directions and endpoints, 2 points;
evidence labelled on every message, 2 points.

![image](Image/6.jpg)

```mermaid
sequenceDiagram
    participant X as KPM xApp
    participant R as Near-RT RIC
    participant G as gNB (E2 Agent)

    Note over G,R: E2 Setup
    G->>R: 1. E2 Setup Request<br/>gnb.log:110 tx / ric.log:16 rx
    R->>G: 2. E2 Setup Response<br/>gnb.log:111 rx

    Note over X,R: E42 Setup
    X->>R: 3. E42 Setup Request<br/>xapp-kpm.log:22 / ric.log:28
    R->>X: 4. E42 Setup Response<br/>xapp-kpm.log:23 / ric.log:29

    Note over X,G: KPM Subscription
    X->>R: 5. RIC Subscription Request (RAN_FUNC_ID 2)<br/>xapp-kpm.log:26
    R->>X: 6. RIC Subscription Response<br/>xapp-kpm.log:27

    loop periodic KPM report (100 reports in this run)
        G->>R: RIC Indication (KPM report)
        R->>X: 7. RIC Indication<br/>xapp-kpm.log:30 (report 1) ... 261 (report 22, DL) ... 855 (report 76, UL) ... 1119 (report 100)
    end

    Note over X,G: RIC Control Request position
    X--xR: RIC Control Request (NOT OBSERVED)<br/>no match in ric.log / xapp-kpm.log / gnb.log (grep exit code 1)
```
### Step 2: Separate capability, data and control — 5 points

Complete this table. Every row needs a specific log line as evidence.

| Claim | True in this lab? | Your evidence |
|---|---|---|
| The gNB supports the KPM Service Model |Yes |ric.log:17 ![image](Image/17.jpg)|
| The RIC knows this gNB exists | Yes|ric.log:16 ![image](Image/18.jpg)|
| An xApp receives KPM measurements from this gNB | Yes|xapp-kpm.log:261 ![image](Image/19.jpg)|
| An xApp changed the gNB scheduler | No|grep returned no match (exit code 1)![image](Image/20.jpg) |

### Step 3: The message that never appeared — 3 points

On your MSC from Step 1, mark the position where a **RIC Control Request** would appear if an xApp were controlling the gNB. Use a dashed arrow or a note
to show that it did not occur in your run.

Briefly answer: which log line proves that KPM data reached the xApp, and which **absent** event proves that no RAN control took place? Explain why the absence of that event is legitimate evidence in this lab.
> **Ans**: `xapp-kpm.log` line 261 (report #22 `KPM ind_msg`) proves that KPM data reached the xApp. The absent event is the RIC Control Request: it appears in none of `ric.log`, `xapp-kpm.log` or `gnb.log`. This is valid evidence because RAN control can only happen through a RIC Control Request, so its absence means no control action took place.

![image](Image/20.jpg)


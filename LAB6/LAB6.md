# Lab 6: NTN Initial Access and RRC Connection Setup

## Task 1: LEO Channel and Initial Synchronization

**Step 1**

![image](Image/1.jpg)

```text
Satellite orbit height = 600 km
Configured propagation delay = 20 ms
Observed downlink delay = 18.885 ms
Observed DL Doppler shift = 57.341 kHz
PCI = 0
```

1. What do `propagation delay` and the first `Downlink delay` represent? Why might they differ?

> **Ans**: `propagation delay` (20 ms) is the configured, static delay of the RFsimulator channel. `Downlink delay` (18.885 ms) is computed by the `SAT_LEO_TRANS` model from the satellite geometry and changes as the satellite moves (18.885 → 18.839 → 18.793 ms), so the two are not equal.

2. Which line proves that the UE found and synchronized with the cell?

> **Ans**: Line 99, `Initial sync successful, PCI: 0`.

## Task 2: NR and NTN System Information

**Step 1**

![image](Image/2.jpg)

![image](Image/3.jpg)

```text
MIB frame number = 1
MIB transport channel = BCH
SIB1 frame number = 2
SIB1 transport channel = DL-SCH
SIB1 trackingAreaCode = 0x00a000 (40960)
```

1. Why do MIB and SIB1 appear repeatedly in the PCAP?

> **Ans**: They are broadcast periodically to all UEs in the cell, not sent once to a specific UE. A UE can power on or enter the cell at any time, so they must be repeated.

2. Even in NTN, why must the UE obtain MIB and SIB1 first?

> **Ans**: The MIB tells the UE where to find SIB1, and SIB1 provides the cell access information and common configuration (including RACH parameters) needed for Msg1. NTN changes the channel, not the access procedure.

**Step 2**

![image](Image/4.jpg)

![image](Image/5.jpg)

```text
SIB19 frame number = 18
Transport channel = DL-SCH
ntn-UlSyncValidityDuration-r17 = s5
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4627000
ta-CommonDrift-r17 = -230000
ephemerisInfo-r17 type = positionVelocity-r17
```

UE log: line 109 `Found SIB19`; line 112 `k_offset = 40 ms (40 slots)`. (`timing_advance_ntn:` does not appear in this build; the `k_offset` line is the equivalent.)

1. What additional information does SIB19 provide?

> **Ans**: NTN-specific information: common timing advance and drift, the cell-specific K_offset, the UL synchronization validity duration, and the satellite position and velocity (ephemeris).

2. Why does an NTN UE need timing/drift and position/velocity information?

> **Ans**: The satellite delay is long and changing, so the UE must pre-compensate its uplink timing (TA and drift) and track Doppler, using position and velocity to update them, so its uplink arrives in the gNB's receive window.

3. Does `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log?

> **Ans**: Yes (40 and 40 ms/40 slots). This proves the UE decoded SIB19 and applied the broadcast value.

## Task 3: Random Access

**Step 1**

![image](Image/6.jpg)

![image](Image/7.jpg)

```text
Number of PRACH transmissions in UE log = 421
Successful-chain PRACH frame.slot = 710.4
Successful-chain preambleIndex = 5
PRACH tracer frame number = 3175
RAPID = 5
RACH Attempt Number = 0
```

1. Which `preambleIndex` matches the tracer `RAPID`?

> **Ans**: `preambleIndex = 5` matches `RAPID = 5`. The gNB detected the preamble this UE sent, so both records describe the same Msg1.

2. Can you conclude the other PRACH transmissions were never sent?

> **Ans**: No. The UE log records what the UE transmitted, while the gNB tracer records what the gNB detected. Under the long NTN delay the gNB may miss a preamble or not complete the procedure, so the counts differ.

**Step 2**

![image](Image/8.jpg)

```text
RAR frame number = 3176
RA-RNTI = 61
RAPID = 5
Timing Advance = 0
Temporary C-RNTI = 7248 (0x1c50)
```

1. Does the RAR `RAPID` match the successful chain?

> **Ans**: Yes (5 = 5). The RAR is the gNB's response to this UE's Msg1.

2. Purpose of the Temporary C-RNTI, and where does it reappear?

> **Ans**: It is the temporary identity the UE uses to send Msg3 and receive Msg4. The same RNTI (7248) appears again in the Msg3 `RRCSetupRequest` (frame 3183).

## Task 4: RRC Connection Setup

**Step 1**

![image](Image/9.jpg)

```text
RRCSetupRequest frame number = 3183
Context RNTI = 7248
ue-Identity type = randomValue
establishmentCause = mo-Signalling
```

1. Does `Context RNTI` match the RAR Temporary C-RNTI?

> **Ans**: Yes (7248). Msg3 was sent with the identity assigned in the RAR, so both belong to the same Random Access procedure.

2. Is the RRC connection complete after only `RRCSetupRequest`?

> **Ans**: No. It is only a request; the gNB has not responded yet. The connection is established only after `RRCSetup` and `RRCSetupComplete`.

**Step 2**

![image](Image/10.jpg)

```text
RRCSetup frame number = 3184
Context RNTI = 7248
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = 1
```

1. Direction and role?

> **Ans**: gNB to UE. It is Msg4, the last step of the four-step Random Access, and the response to the RRC connection request.

2. What is the gNB completing or configuring?

> **Ans**: It completes contention resolution (confirming this UE won the access) and configures SRB1 and `masterCellGroup` so the UE can use dedicated RRC signaling.

**Step 3**

![image](Image/11.jpg)

```text
RRCSetupComplete frame number = not decodable (see Note)
Context RNTI = 7248
rrc-TransactionIdentifier = not observable in the PCAP
selectedPLMN-Identity = not observable in the PCAP
```

Note: `nr-rrc.rrcSetupComplete_element` finds no packet in this capture. The UE generated RRCSetupComplete (UE log line 339) and sent it as uplink SRB1 RLC segments (frames 3889, 4251), but only two segments reached the gNB and the gNB's RLC STATUS PDUs (frames 3895, 3904, 4252) NACK the missing bytes, so the message cannot be reassembled.

1. Do the RNTI and transaction ID match?

> **Ans**: The RNTI matches (7248), so the uplink SRB1 data belongs to the same UE. The transaction ID cannot be read from this PCAP; it should equal the `RRCSetup` value (1), which lets the gNB match the Complete to its Setup.

2. Which procedure does `RRCSetupComplete` complete? Does a `dedicatedNAS-Message` mean 5GC Registration is complete?

> **Ans**: It completes the RRC Connection Setup. The `dedicatedNAS-Message` (Registration Request) is only carried to the core network; Registration is complete only after the AMF responds, so it does not prove 5GC Registration.

**Step 4**

![image](Image/12.jpg)

```text
4-Step RA procedure succeeded = line 334
Received NR_RRCSetup = line 335
State = NR_RRC_CONNECTED = line 337
Generating RRCSetupComplete = line 339
```

1. Why is `4-Step RA procedure succeeded` alone insufficient?

> **Ans**: It only proves contention was resolved at the MAC level. The RRC connection still requires the UE to process `RRCSetup`, enter `RRC_CONNECTED`, and send `RRCSetupComplete`.

2. What does `State = NR_RRC_CONNECTED` prove?

> **Ans**: It proves the UE's RRC state is connected with SRB1 configured. It does not prove 5GC Registration or PDU Session establishment, which are NAS procedures.

## Task 5: Complete NTN Procedure vs. Terrestrial NR

**Step 1: MSC** (L = UE log line, F = Wireshark frame)

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE,gNB: LEO channel 600 km (L68, L76, L86)
    Note over UE: RRC_IDLE - Cell search / initial sync, PCI 0 (L99)
    gNB-->>UE: MIB (F1)
    gNB-->>UE: SIB1 (F2)
    gNB-->>UE: SIB19 (F18, UE L109, L112)
    UE->>gNB: Msg1 PRACH, preamble 5 (L327, F3175)
    gNB-->>UE: Msg2 RAR, Temp C-RNTI 7248 (F3176)
    UE->>gNB: Msg3 RRCSetupRequest (F3183)
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution (F3184, L335)
    UE->>gNB: RRCSetupComplete (L339, RLC segments F3889, F4251)
    Note over UE: RRC_CONNECTED (L337)
```

**Step 2: Comparison table**

| Item | Lab 5 | Lab 6 (NTN) | Same / diff. | Lab 6 evidence |
|---|---|---|---|---|
| Message sequence | Msg1–Msg4, RRCSetupComplete | Same | Same | F3175–F3184, L334–L339 |
| System information | MIB, SIB1 | MIB, SIB1, **SIB19** | Different | F18, L109, L112 |
| Msg2 to Msg3 timing | 9 slots, about 4.5 ms | About 48 ms (711.1 to 715.9) | Different | F3176, F3183 |
| Msg1 transmissions | 1 (L81) | 36 until success (421 in total) | Different | L115–L327 |
| Timing advance source | RAR (TA = 0) | SIB19, 37.6 ms (RAR TA = 0) | Different | L112, F3176 |
| Final RRC state | RRC_CONNECTED | RRC_CONNECTED | Same | L337 |

**Step 3**

1. Which rows are differences in the procedure itself, and which are only parameters, timing, or channel?

> **Ans**: The message sequence and final state are the same, so the RRC/MAC procedure did not change; the only addition is the SIB19 broadcast. The Msg2→Msg3 gap (K_offset), the number of Msg1 transmissions (long round-trip delay) and the TA source (SIB19 pre-compensation) are differences in parameters, timing and the radio channel.

2. Does `RRC_CONNECTED` mean the same in both labs?

> **Ans**: Yes. In both it is the UE's RRC state: an RRC connection with SRB1 exists. It does not prove NAS Registration or PDU Session establishment. In this NTN run the gNB log shows `LCID 1 RX 0 bytes`, so the UE-side state alone does not show that the gNB received the complete RRCSetupComplete.

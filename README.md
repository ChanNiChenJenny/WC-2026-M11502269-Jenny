# Wireless Communications Study Notes 
###### tags: `Wireless Communications`

## :notebook_with_decorative_cover: Personal Information
- Name:陳詹妮(CHEN,CHAN NI)
- number:M11502269
- Research Direction: 5G, O-RAN
- My background:I am a first-year master's student in the Department of Electronic Computer Engineering. Both my undergraduate research and my coursework were oriented toward communications, including Communication Systems, Signals and Systems, and Computer Networks.
- The reason why I want to take this course: I chose this course because my research focuses on 5G O-RAN. Although I already have a basic grasp of the subject, I hope to gain a more comprehensive and in-depth understanding of the field as a whole. The topics covered in this course will strengthen the research foundation I need both now and in the future, and help me build a complete conceptual picture of 5G/6G systems.

## :notebook_with_decorative_cover: Assignment
- **LAB0: Basic Wireshark Operational and Capture**
    - Assignment Information: [Lab0](https://hackmd.io/@Z4OmT2gcTXeLxBPXrn-2SQ/ry3RfjvFMg)
    - **Deadline : 12:00, Sep. 28**
    - Goal:
In this lab, you will know the basic Wireshark operation and how to capture the packages
    - delivery: [陳詹妮 Assignment Lab0](https://hackmd.io/@Jenny-115/BJLf9j9Yfx).
    -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSeY8uVnBUwJ6l6CwQ6arx3JHthTJupHBeA2WwyD-EUIYqHHrg/viewform?usp=publish-editor) (DL: 23:59, Sep. 30)

- **LAB1: Analyzing UE–gNB Connectivity in an OAI 5G SA Network**
    - Assignment Information: [Lab1](https://hackmd.io/A4w9WqU8R4mYgvaWxj6J1A?view)
    - **Deadline : 12:00, Sep. 28**
    - Goal:
In this lab, you will use Wireshark to analyze how a UE establishes an RRC connection with an OAI gNB and then registers with the 5G Core.
    - delivery: [陳詹妮 Assignment Lab1](https://hackmd.io/@Jenny-115/By--nOuqzx).
    -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSeY8uVnBUwJ6l6CwQ6arx3JHthTJupHBeA2WwyD-EUIYqHHrg/viewform?usp=publish-editor) (DL: 23:59, Sep. 30)
      

- **LAB2 : gNB TDD Traffic Analysis**
    -  Assignment Information: [Lab2](https://hackmd.io/FdvEox64RheiXp0_Eh90Hw?view)
    -  **Deadline : 12:00, Nov. 9**
    - Goal:
In this lab,you will compare three 5-second UDP iperf3 tests. You will learn how TDD slot allocation can affect downlink and uplink performance.
    -  delivery: [LAB2](LAB2/LAB2.md).
    -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLScz-Kt_9ArkXOl8sG99549xqGK7W7vAqoY4lbbc3ph03zvFaw/viewform?usp=publish-editor) 


- **LAB3 : gNB TDD Traffic Analysis**
    -  Assignment Information: [Lab3](https://hackmd.io/_13mS4lLSY-pVwvtiHfPMw)
    -  **Deadline : 12:00, Nov. 16**
    - Goal:
The network is deployed using OpenAirInterface (OAI).
     - delivery: [LAB3](LAB3/LAB3.md).
     - [ ] Peer review :

- **LAB4 : O-RAN Advanced**
    - Assignment Information:[Lab4](https://hackmd.io/uMmEMQrUSvay4aWaGphB7g)
    -  **Deadline : 12:00, Nov. 23**
    -  Goal:
        -  The network is deployed using OpenAirInterface (OAI) with an F1-split gNB architecture, where the gNB is separated into a Central Unit (CU) and a Distributed Unit (DU).
        -  Students will observe and analyze the communication between different network components, including CU, DU, 5G Core and UEs. The lab also introduces important protocols such as F1AP, NGAP, GTP, RLC, and E2AP.
     - delivery: [LAB4](LAB4/LAB4.md).
     - [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSeU5-_y7QUD2rFBU-K60wNgAoNFOLayq3fhBavxBv1ez03feQ/viewform)
 

- **LAB5 : From Initial Access to RRC Connection Setup**
  - Assignment Information:[Lab5](https://github.com/zongyi0311/WC-course-2026/tree/main/Lab5)
  - **Deadline : 12:00, Nov. 30**
  - Goal:
    - Trace a successful NR Initial Access procedure from cell search to RRC_CONNECTED.
    - Use UE logs and Wireshark MAC-NR PCAP to identify MIB/SIB1, 4-step Random Access, and RRC setup messages.
    - Reconstruct the UE–gNB message sequence and distinguish RAN access from 5GC registration.
  - delivery: [LAB5](LAB5/LAB5.md). 
  - [ ] Peer review :[Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSfpKvx7YearQIE6tBgbepTxCc5qGPC8sktOcpu58qNb8HB_iA/viewform)
 
- **LAB6 :NTN Initial Access and RRC Connection Setup**
  - Assignment Information:[Lab6](https://github.com/zongyi0311/WC-course-2026/blob/main/Lab6/Lab6.md)  
  - **Deadline : 12:00, Dec. 7**
  - Goal:
    - Understand the purpose of F1 handover.
    - Trace a successful UE move from the source DU to the target DU using logs and PCAP evidence.
  - delivery: [LAB6](LAB6/LAB6.md). 
  - [ ] Peer review :[Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSf7LuYRp0jTmfN4hQoChR6NOzXS5q7o7MQa-VEUOvX5YjM2xg/viewform)

- **LAB7 :O-RAN Near-RT RIC and xApp**
  - Assignment Information:[Lab7](https://github.com/zongyi0311/WC-course-2026/blob/main/Lab7/Lab7.md) 
  - **Deadline : 12:00, Dec. 14**
  - Goal:
    - Connect a gNB to a Near-RT RIC over E2, subscribe an xApp to KPM measurements over E42, and observe how the reported KPIs change across Idle / DL / UL traffic — without touching RAN control.
  - delivery: [LAB7](LAB7/LAB7.md). 
  - [ ] Peer review :[Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLScpTLLROBw1Hvy7dODd7aZQt83lIx5AdUedCdexvX-4gMDTjw/viewform)


- **LAB8 :Channel Models and KPM Observation**
  - Assignment Information:[Lab8](https://github.com/OscarZeroTW/WC-2026-M11402262-Oscar/blob/main/Lab/Lab8/Lab8.md)
  - **Deadline : 12:00, Dec. 21**
  - Goal:Use the channel model to create good and bad downlink conditions. Compare KPM measurements to see how channel quality affects throughput and MCS.
  - delivery: [LAB8](LAB8/LAB8.md).
  - [ ] Peer review :[Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSdJ4jQJZkxEUs4ugRAqluvHCgLDCkMjgq0BugoNUrblVG9KAw/viewform)

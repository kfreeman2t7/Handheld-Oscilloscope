# Handheld Oscilloscope
# **1.0 Overview**<a id="h.k450dqsup5au"></a>

|                                   |                      |                          |
| --------------------------------- | -------------------- | ------------------------ |
| Block Name                        | Spec                 | Value                    |
|                                   |                      |                          |
| Analog Front End (AFE)            | Input Voltage Range  | -5V - 5V                 |
|                                   | Output Voltage Range | 0V - 5V                  |
|                                   | Power Rails          | 5V, -5V, GND             |
|                                   | Bandwidth            | 1 MHz                    |
| Analog-to-Digital Converter (ADC) | Input Voltage Range  | 0V - 5V                  |
|                                   | Output Voltage Range | {0V, 5V}                 |
|                                   | Power Rails          | 5V, GND                  |
|                                   | Bandwidth            |                          |
| Display                           | Input Voltage Range  | {0V, 5V}                 |
|                                   | Output Voltage Range |                          |
|                                   | Power Rails          | 1.2V, 5V, GND            |
|                                   | Bandwidth            |                          |
| Power Supply (PSU)                | Input Voltage Range  | 5V (USB-C)               |
|                                   | Output Voltage Range | {5V, -5V, 3.3V, 1.2V}    |
|                                   | Power Rails          | 5V, -5V, 3.3V, 1.2V, GND |
|                                   | Bandwidth            |                          |


# ********<a id="h.v8h1wlp67g7n"></a>

# **2.0 AFE Design**<a id="h.klsdhedqoe3n"></a>

## 2.1 Parameters<a id="h.vm4m9o4791ki"></a>

|           |                        |                     |                               |
| --------- | ---------------------- | ------------------- | ----------------------------- |
| IC        | Power Rails (Exc. GND) | Input Voltage Range | I/O Bandwidth                 |
| OPA192IDR | -5V, 5V                | -5V - 5V            | 10 MHz (G = 1), 5 Mhz (G = 2) |
| MCP6002T  | 5V                     | 0V - 5V             | 1 MHz                         |


# ********<a id="h.3zwjcqoquir4"></a>

# **3.0 ADC/Sampler Design**<a id="h.h3gbmlc14fge"></a>

## 3.1 ADC Parameters<a id="h.49wa56ynq9cr"></a>

Target Specs:

|            |     |       |
| ---------- | --- | ----- |
| Bandwidth  | (B) | 1 MHz |
| Stages     | (N) | 6     |

Implicit Stage Specs:

|                              |   |
| ---------------------------- | - |
| Op Amps Stages Per ADC Stage | 2 |
| Comparators Per Stage        | 1 |
| Muxes Per Stage              | 1 |

Nyquist-based Sampling Time:

fsample=2B=2 MHz

Tsample=1fsample=0.5 s=500 ns\
TdelayTsampleN=83.3 ns83 ns (delay per stage)

Pipeline Stage Delay Time:

![](https://docs.google.com/drawings/u/4/d/1jkMPJpdPj4VCM6UotTR4PPyylEAyJk9tIJY6xtTp5IQKql7RFaxrkiG7tD4F5b9RsCZS_inIeiMgmmt34KIS9_IIZ4_iLGigeILqGKfwE1yy84eztqjJhg/image?w=386\&h=193\&rev=182\&drawingRevisionAccessToken=QCLUuwYvFiCB6A\&ac=1\&fmt=svg\&parent=1Ua0fIW3lWr1-xmP-qcFK6wlH3IfkRVNPDOeENaQhGvI)

VrefVdiff: TO+Tmux+TC+TO=2TO+Tmux+TC

VinVdiff: TO

TVo\<TVrefTdelay=TVref=2TO+Tmux+TC

TO=22 ns, TC=7.5 ns 

(For TO to be this low, op amps with rail-to-rail clipping is used, but theoretically inputs should not go above 2.5V)

Assume Tmux\<TC: 2TO+Tmux+TC=TdelayTC=Tdelay-Tmux-2TO=31.5 ns

Tmux=4 ns

Tdelay=2TO+Tmux+TC=55.5 ns

Tsample=NTdelay=6(55.5 ns)=333 ns

fsample=1Tsample=3.003 MHz

B=fsample2=1.502 MHz\
\
Assuming V<sub>ref</sub> buffer is already settled:&#x20;

Tdelay=TO+Tmux+TC=33.5 ns

Tsample=NTdelay=6(35.5 ns)=201 ns

fsample=1Tsample=4.98 MHz

B=fsample2=2.49 MHz

In practical operation, the bandwidth is \~5x lower; B497 kHz

Pipeline Stage Delay Summary

|               |                                     |               |       |
| ------------- | ----------------------------------- | ------------- | ----- |
| IC            | Description                         | Maximum Delay | Count |
| TLV3501AIDBVR | High-speed Comparator               | 7.5 ns        | 1     |
| OPA2836IDR    | Precision Op-Amp (Not Rail-to-Rail) | 22 ns         | 2     |
| 74LVC1G3157GW | 2:1 Analog Multiplexer              | 4 ns          | 1     |


## <a id="h.nu52q0vqgr7a"></a>

## 3.2 AFE Sample/Hold Parameters<a id="h.f3r65kegwymv"></a>

|                         |                          |
| ----------------------- | ------------------------ |
| Hold Capacitance        | 1 nF                     |
| Hold Resistance         | 100                      |
| Op Amp Delay (OPA350UA) | 220 ns (0.1% difference) |


# 3.3 Full-Scale ADC Parameters<a id="h.4jhzivyngpxk"></a>

Tdelay=TADC+Tsample=201 ns+220 ns=421 ns

B=12Tdelay=1.188 MHz

CLK holds sample on high and acquires sample on low.

TCLKlowTsample=220 ns TCLKhighTADC=201 ns

Assuming 50% Duty Cycle:\
\
TCLK=2max({Tsample, TADC})=2Tsample=440 nsfCLK2.27 ns


# **4.0 Display Design**<a id="h.1lvdcxvl1teg"></a>

## 4.1 Parameters<a id="h.uraphmqodrv4"></a>

|                 |                        |                                           |
| --------------- | ---------------------- | ----------------------------------------- |
| IC              | Power Rails (Exc. GND) | Description                               |
| ICE40HX1K-VQ100 | 1.2V                   | FPGA for display control and ADC clocking |
| HS12864-18-BU   | 5V                     | Scope display                             |


# ********<a id="h.nqhmka4il66o"></a>

# **5.0 PSU Design**<a id="h.hxsjw45ve1gs"></a>

## 5.1 Parameters<a id="h.6b41es30y8it"></a>

|              |                        |                             |               |
| ------------ | ---------------------- | --------------------------- | ------------- |
| IC           | Power Rails (Exc. GND) | Input Voltage Range (Power) | I/O Bandwidth |
| TPS82084SILR | 5V, 3.3V, 1.2V         | 2.5V - 6V                   | N/A           |
| MC34063ADR   | 5V, -5V                | 3V - 40V                    | N/A           |


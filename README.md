# Handheld Oscilloscope

KiCAD Schematic/Layout for a custom 1 MHz Handheld Oscilloscope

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

# **2.0 AFE Design**<a id="h.klsdhedqoe3n"></a>

## 2.1 Parameters<a id="h.vm4m9o4791ki"></a>

|           |                        |                     |                               |
| --------- | ---------------------- | ------------------- | ----------------------------- |
| IC        | Power Rails (Exc. GND) | Input Voltage Range | I/O Bandwidth                 |
| OPA192IDR | -5V, 5V                | -5V - 5V            | 10 MHz (G = 1), 5 Mhz (G = 2) |
| MCP6002T  | 5V                     | 0V - 5V             | 1 MHz                         |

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

# **4.0 Display Design**<a id="h.1lvdcxvl1teg"></a>

## 4.1 Parameters<a id="h.uraphmqodrv4"></a>

|                 |                        |                                           |
| --------------- | ---------------------- | ----------------------------------------- |
| IC              | Power Rails (Exc. GND) | Description                               |
| ICE40HX1K-VQ100 | 1.2V                   | FPGA for display control and ADC clocking |
| HS12864-18-BU   | 5V                     | Scope display                             |

# **5.0 PSU Design**<a id="h.hxsjw45ve1gs"></a>

## 5.1 Parameters<a id="h.6b41es30y8it"></a>

|              |                        |                             |               |
| ------------ | ---------------------- | --------------------------- | ------------- |
| IC           | Power Rails (Exc. GND) | Input Voltage Range (Power) | I/O Bandwidth |
| TPS82084SILR | 5V, 3.3V, 1.2V         | 2.5V - 6V                   | N/A           |
| MC34063ADR   | 5V, -5V                | 3V - 40V                    | N/A           |

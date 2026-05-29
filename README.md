# Single Stage Common Gate Amplifier: Synthesis & Frequency Analysis

## Project Overview

This project, completed as part of a VLSI/Circuit Design course by **Group No. 18**, focuses on the **design, synthesis, and frequency analysis** of a single-stage **Common Gate (CG) amplifier**. The work includes schematic design, performance optimization, transient and frequency analysis, and layout generation using Cadence Virtuoso.

## Team Members

- Hariom Tiwari (2022194)
- Harsh (2022195)
- Nipun Kothari (2022325)

## Objective

Design and analyze a single-stage common gate amplifier circuit with the following key goals:

- **Synthesize** the amplifier circuit with optimal gain and stability characteristics.
- **Perform frequency analysis** to evaluate performance across signal frequencies.
- **Develop a layout** suitable for integration into an IC (Integrated Circuit).

## Circuit Description

### Common Gate Amplifier Basics

- **Input signal** is applied to the **source terminal** of the NMOS transistor.
- **DC bias signal** is applied to the **gate terminal**.
- **Output** is sensed at the **drain terminal**.
- **Key characteristics**:
  - Low input impedance
  - High output impedance

## Design & Optimization Process

### Initial Sizing (Low Gain)

- **W = 0.135 μm**
- **L = 0.060 μm**
- **Resulting voltage gain:** 3.174

### Optimized Sizing (Improved Gain)

To improve the gain, the transistor width was increased significantly:

- **W = 10 μm**
- **L = 0.060 μm**
- **Resulting voltage gain:** 9.2

### Additional Modifications for Gain Improvement

1.  **Revised NMOS transistor size** (as above).
2.  **Changed Rd (drain resistance)** from 10 kΩ to 6 kΩ.
3.  **Increased VDD** from 1.08V to 2V.
4.  **Adjusted gate voltage** from 1.08V to 1V.

## Analyses Performed

1.  **Transient Analysis** – To observe the time-domain response of the amplifier.
2.  **DC Analysis** – To verify biasing and operating point.
3.  **Frequency Analysis** – To evaluate amplifier performance at high frequencies (bandwidth, gain roll-off).

## Layout

A physical layout of the common gate amplifier was developed using Cadence Virtuoso, suitable for IC integration.  
*(Refer to original report page 5 for layout visualization)*

## Results Summary

| Parameter               | Initial Design | Optimized Design |
| :---------------------- | :------------: | :--------------: |
| Transistor Width (W)    |    0.135 μm    |     10 μm        |
| Transistor Length (L)   |    0.060 μm    |     0.060 μm     |
| Drain Resistance (Rd)   |     10 kΩ      |      6 kΩ        |
| Supply Voltage (VDD)    |     1.08V      |       2V         |
| Gate Bias Voltage       |     1.08V      |       1V         |
| **Voltage Gain**        |    **3.174**   |     **9.2**      |

## Learning Outcomes

Through this project, the team achieved the following:

- Successfully synthesized and analyzed a single-stage common-gate amplifier.
- Gained practical experience with **Cadence Virtuoso** for:
  - Schematic design
  - Transient and frequency analysis
  - Layout generation from schematic
- Enhanced **teamwork and collaboration** skills in a VLSI design project environment.

## Conclusion

The project successfully met its objectives. The common gate amplifier was synthesized, optimized for higher gain (from 3.174 to 9.2), and characterized through transient, DC, and frequency analyses. A layout suitable for IC integration was also developed. The team gained valuable hands-on experience with industry-standard EDA tools and design flows.

## Contributions

- **Schematic Design:** Hariom, Harsh, Nipun
- **Layout Design:** Hariom, Harsh, Nipun
- **Transient Analysis:** Hariom, Harsh, Nipun
- **DC Analysis:** Hariom, Harsh, Nipun
- **Frequency Response Analysis:** Hariom, Harsh, Nipun

All work was done mutually by all three team members.

## Thank You

For any questions or further information, please contact the team members.

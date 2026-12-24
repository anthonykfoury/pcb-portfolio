# Anthony Kfoury - Signal Integrity Portfolio

B.S. in Electrical Engineering, University of Florida, May 2027

[anthonykfoury@ufl.edu](mailto:anthonykfoury@ufl.edu) | [LinkedIn](https://www.linkedin.com/in/anthony-kfoury-b43811293/)

**Projects**

1. [FPGA and i.MX 8M Plus Object-Detection Camera Board](#1-fpga-and-imx-8m-plus-object-detection-camera-board)
2. [Electrostatic Potential Solver](#2-electrostatic-potential-solver)

## 1. FPGA and i.MX 8M Plus Object-Detection Camera Board

| | |
|---|---|
| Dates | Fall 2026 |
| Type | Independent project |
| Tools | KiCad, openEMS, Python |
| Status | Designed and simulated, not built yet |

12-layer board with an AMD Xilinx Artix-7 FPGA (676-ball), an NXP i.MX 8M Plus processor (548-ball), 1 GB of LPDDR4, and a PMIC. It is the hardware platform for real-time object detection. I used an LLM-assisted KiCad workflow for schematic capture, BOM, layout, and simulation. The final layout has no DRC violations.

![3D render of the board](images/board-render.jpg)

### Simulation

I simulated 87 high-speed channels for S-parameters, TDR, eye diagrams, and crosstalk. openEMS solved the trace cross-sections, the vias, and the full camera link in 3D. A Python 2D field solver was used for the rest of each route.

| Link | Data rate | Loss at Nyquist | Worst reflection | P-N skew | Eye height |
|---|---|---|---|---|---|
| SerDes TX | 6.25 Gb/s | -1.38 dB | -12.9 dB | 0.7 ps | 87.0% |
| SerDes RX | 6.25 Gb/s | -1.05 dB | -14.1 dB | 0.9 ps | 88.2% |
| GMSL2 camera link | 6 Gb/s | -0.46 dB | -15.1 dB | single-ended | 95.8% |
| PCIe Gen2, CPU to FPGA | 5 Gb/s | -0.91 dB | -14.9 dB | 0.2 ps | 88.0% |
| PCIe Gen2, FPGA to CPU | 5 Gb/s | -1.13 dB | -13.8 dB | 4.5 ps | 80.8% |
| USB 3.0 TX | 5 Gb/s | -1.16 dB | -11.5 dB | 4.0 ps | 84.6% |
| USB 3.0 RX | 5 Gb/s | -0.99 dB | -13.3 dB | 0.3 ps | 87.3% |

HDMI, MIPI CSI-2, and LPDDR4 results are in [link-plots](fpga-object-detection-camera-board/link-plots).

### Problems found and fixed

| Item | Before | After | Target |
|---|---|---|---|
| Camera link reflection | -4.3 dB | -15.1 dB | -10 dB |
| SerDes RX reflection | -3.6 dB | -14.1 dB | -10 dB |
| SerDes TX reflection | -6.3 dB | -12.9 dB | -10 dB |
| SerDes RX P-N skew | 47.8 ps | 0.9 ps | 5 ps |
| SerDes TX P-N skew | 41.8 ps | 0.7 ps | 5 ps |
| USB 3.0 RX P-N skew | 24.6 ps | 0.3 ps | 5 ps |
| LPDDR4 timing checks passed | 54 of 70 | 70 of 70 | all |

**Reflection:** the planes under the SMA connector pads made the impedance too low, so I opened them below the pads.

**Skew:** I added serpentines to match the lengths of each pair.

Before:

![Reflection, skew, and eye height before the fixes](images/links-before.png)

After:

![Reflection, skew, and eye height after the fixes](images/links-after.png)

### Camera link (GMSL2, 6 Gb/s)

openEMS model as first routed:

![Camera link model as first routed](images/camera-link-before.png)

openEMS model with the planes opened under the SMA pad:

![Camera link model with the planes opened under the SMA pad](images/camera-link-after.png)

Final result:

![Camera link S-parameters, TDR, and eye diagram](images/gmsl2-result.png)

### SerDes RX (6.25 Gb/s)

![SerDes RX S-parameters, TDR, and eye diagram](images/serdes-rx-result.png)

### PCIe Gen2 (5 Gb/s)

![PCIe S-parameters, TDR, eye diagram, and crosstalk](images/pcie-result.png)

### LPDDR4

One data line, with crosstalk from its neighbors:

![LPDDR4 DQ0 S-parameters, TDR, eye diagram, and crosstalk](images/lpddr4-dq0-result.png)

Delay matching, board plus package:

![LPDDR4 delay matching](images/lpddr4-timing.png)

### Still to fix

- LPDDR4 clock and strobe impedance peaks at 97 ohm. The limit is 94 ohm.
- Power rail impedance from 20 to 100 MHz is over target on VDD_SOC, VDD_ARM, and NVCC_DRAM.

### Limits of the simulation

- No measurements yet, because the board is not built.
- Drivers and receivers are ideal. No vendor IBIS models, jitter, or equalization.
- Connectors are modeled as pad capacitance only.

### Files

- [kicad](fpga-object-detection-camera-board/kicad) - schematics and layout
- [s-parameters](fpga-object-detection-camera-board/s-parameters) - Touchstone file for each of the 87 channels
- [link-plots](fpga-object-detection-camera-board/link-plots) - plots for each channel
- [lpddr4-timing.csv](fpga-object-detection-camera-board/lpddr4-timing.csv) - LPDDR4 timing checks

## 2. Electrostatic Potential Solver

| | |
|---|---|
| Dates | November 2026 - December 2026 |
| Type | Individual, Electromagnetic Fields and Applications, University of Florida |
| Tools | MATLAB |

3D finite-difference solver for the potential inside a conducting cube, given the wall voltages and the charges inside. The cube is divided into a grid of points and updated until the change between iterations is below a set threshold. Built on course code by Robert Moore.

With a 1 V top face and the other faces grounded, it converged to within 1% average error of the analytical solution.

![Analytical solution on top, numerical solution on the bottom](images/potential-analytical-vs-numerical.png)

With a 150 nC charge added at (0.25, 0.25, 0.25), it converged in 6,952 iterations.

![Potential with a 150 nC point charge](images/potential-point-charge.png)

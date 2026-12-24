# Anthony Kfoury

Signal Integrity and PCB Design

Electrical Engineering, University of Florida, May 2027

[anthonykfoury@ufl.edu](mailto:anthonykfoury@ufl.edu) | [LinkedIn](https://www.linkedin.com/in/anthony-kfoury-b43811293/)

- [FPGA Camera Board](#fpga-camera-board)
- [Voice Assistant PCB](#voice-assistant-pcb)
- [Solar Car Motor Controller](#solar-car-motor-controller)
- [Tunable Matching Network PCB](#tunable-matching-network-pcb)
- [Solar Panel Cleaner PCB](#solar-panel-cleaner-pcb)
- [Electrostatic Potential Solver](#electrostatic-potential-solver)

## FPGA Camera Board

Fall 2026, independent project. KiCad (LLM-assisted), openEMS, Python.

12-layer board with an Artix-7 FPGA, an i.MX 8M Plus processor, and 1 GB of LPDDR4 for real-time object detection. Designed and simulated.

![Board render](images/board-render.jpg)

Simulated S-parameters, TDR, eye diagram, and crosstalk for each trace:

### SerDes, 6.25 Gb/s

<table>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/SerDes/SerDes_TX.png"><img src="fpga-object-detection-camera-board/link-plots/SerDes/SerDes_TX.png" alt="TX"></a><br>TX</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/SerDes/SerDes_RX.png"><img src="fpga-object-detection-camera-board/link-plots/SerDes/SerDes_RX.png" alt="RX"></a><br>RX</td>
</tr>
</table>

### PCIe Gen2, 5 Gb/s

<table>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/PCIe/PCIe_CPU_to_FPGA.png"><img src="fpga-object-detection-camera-board/link-plots/PCIe/PCIe_CPU_to_FPGA.png" alt="CPU to FPGA"></a><br>CPU to FPGA</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/PCIe/PCIe_FPGA_to_CPU.png"><img src="fpga-object-detection-camera-board/link-plots/PCIe/PCIe_FPGA_to_CPU.png" alt="FPGA to CPU"></a><br>FPGA to CPU</td>
</tr>
</table>

### Camera link (GMSL2), 6 Gb/s

<table>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Camera/GMSL2_coax.png"><img src="fpga-object-detection-camera-board/link-plots/Camera/GMSL2_coax.png" alt="Coax"></a><br>Coax</td>
</tr>
</table>

### MIPI CSI-2, 1.5 Gb/s

<table>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Camera/CSI_CK.png"><img src="fpga-object-detection-camera-board/link-plots/Camera/CSI_CK.png" alt="Clock"></a><br>Clock</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Camera/CSI_D0.png"><img src="fpga-object-detection-camera-board/link-plots/Camera/CSI_D0.png" alt="Lane 0"></a><br>Lane 0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Camera/CSI_D1.png"><img src="fpga-object-detection-camera-board/link-plots/Camera/CSI_D1.png" alt="Lane 1"></a><br>Lane 1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Camera/CSI_D2.png"><img src="fpga-object-detection-camera-board/link-plots/Camera/CSI_D2.png" alt="Lane 2"></a><br>Lane 2</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Camera/CSI_D3.png"><img src="fpga-object-detection-camera-board/link-plots/Camera/CSI_D3.png" alt="Lane 3"></a><br>Lane 3</td>
</tr>
</table>

### USB

<table>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/USB/USB3_SSTX.png"><img src="fpga-object-detection-camera-board/link-plots/USB/USB3_SSTX.png" alt="USB 3.0 TX"></a><br>USB 3.0 TX</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/USB/USB3_SSRX.png"><img src="fpga-object-detection-camera-board/link-plots/USB/USB3_SSRX.png" alt="USB 3.0 RX"></a><br>USB 3.0 RX</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/USB/USB2_DP.png"><img src="fpga-object-detection-camera-board/link-plots/USB/USB2_DP.png" alt="USB 2.0"></a><br>USB 2.0</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/USB/USB_OTG.png"><img src="fpga-object-detection-camera-board/link-plots/USB/USB_OTG.png" alt="USB OTG"></a><br>USB OTG</td>
</tr>
</table>

### HDMI

<table>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/HDMI/HDMI_CK.png"><img src="fpga-object-detection-camera-board/link-plots/HDMI/HDMI_CK.png" alt="Clock"></a><br>Clock</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/HDMI/HDMI_D0.png"><img src="fpga-object-detection-camera-board/link-plots/HDMI/HDMI_D0.png" alt="Lane 0"></a><br>Lane 0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/HDMI/HDMI_D1.png"><img src="fpga-object-detection-camera-board/link-plots/HDMI/HDMI_D1.png" alt="Lane 1"></a><br>Lane 1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/HDMI/HDMI_D2.png"><img src="fpga-object-detection-camera-board/link-plots/HDMI/HDMI_D2.png" alt="Lane 2"></a><br>Lane 2</td>
</tr>
</table>

### Clocks, SD card, and flash

<details>
<summary>Show 11 traces</summary>

<table>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/CLK100.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/CLK100.png" alt="100 MHz clock"></a><br>100 MHz clock</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/CLK156.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/CLK156.png" alt="156.25 MHz clock"></a><br>156.25 MHz clock</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/PCIe_CLK_CPU.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/PCIe_CLK_CPU.png" alt="PCIe clock, CPU"></a><br>PCIe clock, CPU</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/PCIe_CLK_FPGA.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/PCIe_CLK_FPGA.png" alt="PCIe clock, FPGA"></a><br>PCIe clock, FPGA</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/QSPI_CLK.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/QSPI_CLK.png" alt="Flash clock"></a><br>Flash clock</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_CLK.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_CLK.png" alt="SD clock"></a><br>SD clock</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_CMD.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_CMD.png" alt="SD command"></a><br>SD command</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_D0.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_D0.png" alt="SD data 0"></a><br>SD data 0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_D1.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_D1.png" alt="SD data 1"></a><br>SD data 1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_D2.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_D2.png" alt="SD data 2"></a><br>SD data 2</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_D3.png"><img src="fpga-object-detection-camera-board/link-plots/Clocks_SD_Flash/SD_D3.png" alt="SD data 3"></a><br>SD data 3</td>
</tr>
</table>

</details>

### LPDDR4

<details>
<summary>Channel A, show 29 traces</summary>

<table>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CK_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CK_A.png" alt="CK"></a><br>CK</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CKE0_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CKE0_A.png" alt="CKE0"></a><br>CKE0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CS0n_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CS0n_A.png" alt="CS0n"></a><br>CS0n</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A0_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A0_A.png" alt="A0"></a><br>A0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A1_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A1_A.png" alt="A1"></a><br>A1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A2_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A2_A.png" alt="A2"></a><br>A2</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A3_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A3_A.png" alt="A3"></a><br>A3</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A4_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A4_A.png" alt="A4"></a><br>A4</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A5_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A5_A.png" alt="A5"></a><br>A5</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQS0_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQS0_A.png" alt="DQS0"></a><br>DQS0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQS1_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQS1_A.png" alt="DQS1"></a><br>DQS1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DM0_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DM0_A.png" alt="DM0"></a><br>DM0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DM1_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DM1_A.png" alt="DM1"></a><br>DM1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ0_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ0_A.png" alt="DQ0"></a><br>DQ0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ1_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ1_A.png" alt="DQ1"></a><br>DQ1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ2_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ2_A.png" alt="DQ2"></a><br>DQ2</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ3_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ3_A.png" alt="DQ3"></a><br>DQ3</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ4_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ4_A.png" alt="DQ4"></a><br>DQ4</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ5_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ5_A.png" alt="DQ5"></a><br>DQ5</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ6_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ6_A.png" alt="DQ6"></a><br>DQ6</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ7_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ7_A.png" alt="DQ7"></a><br>DQ7</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ8_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ8_A.png" alt="DQ8"></a><br>DQ8</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ9_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ9_A.png" alt="DQ9"></a><br>DQ9</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ10_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ10_A.png" alt="DQ10"></a><br>DQ10</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ11_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ11_A.png" alt="DQ11"></a><br>DQ11</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ12_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ12_A.png" alt="DQ12"></a><br>DQ12</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ13_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ13_A.png" alt="DQ13"></a><br>DQ13</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ14_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ14_A.png" alt="DQ14"></a><br>DQ14</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ15_A.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ15_A.png" alt="DQ15"></a><br>DQ15</td>
</tr>
</table>

</details>

<details>
<summary>Channel B, show 29 traces</summary>

<table>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CK_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CK_B.png" alt="CK"></a><br>CK</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CKE0_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CKE0_B.png" alt="CKE0"></a><br>CKE0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CS0n_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_CS0n_B.png" alt="CS0n"></a><br>CS0n</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A0_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A0_B.png" alt="A0"></a><br>A0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A1_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A1_B.png" alt="A1"></a><br>A1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A2_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A2_B.png" alt="A2"></a><br>A2</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A3_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A3_B.png" alt="A3"></a><br>A3</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A4_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A4_B.png" alt="A4"></a><br>A4</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A5_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_A5_B.png" alt="A5"></a><br>A5</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQS0_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQS0_B.png" alt="DQS0"></a><br>DQS0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQS1_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQS1_B.png" alt="DQS1"></a><br>DQS1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DM0_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DM0_B.png" alt="DM0"></a><br>DM0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DM1_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DM1_B.png" alt="DM1"></a><br>DM1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ0_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ0_B.png" alt="DQ0"></a><br>DQ0</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ1_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ1_B.png" alt="DQ1"></a><br>DQ1</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ2_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ2_B.png" alt="DQ2"></a><br>DQ2</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ3_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ3_B.png" alt="DQ3"></a><br>DQ3</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ4_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ4_B.png" alt="DQ4"></a><br>DQ4</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ5_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ5_B.png" alt="DQ5"></a><br>DQ5</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ6_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ6_B.png" alt="DQ6"></a><br>DQ6</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ7_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ7_B.png" alt="DQ7"></a><br>DQ7</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ8_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ8_B.png" alt="DQ8"></a><br>DQ8</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ9_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ9_B.png" alt="DQ9"></a><br>DQ9</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ10_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ10_B.png" alt="DQ10"></a><br>DQ10</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ11_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ11_B.png" alt="DQ11"></a><br>DQ11</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ12_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ12_B.png" alt="DQ12"></a><br>DQ12</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ13_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ13_B.png" alt="DQ13"></a><br>DQ13</td>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ14_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ14_B.png" alt="DQ14"></a><br>DQ14</td>
</tr>
<tr>
<td width="50%"><a href="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ15_B.png"><img src="fpga-object-detection-camera-board/link-plots/LPDDR4/DDR_DQ15_B.png" alt="DQ15"></a><br>DQ15</td>
</tr>
</table>

</details>

[KiCad files](fpga-object-detection-camera-board/kicad) | [S-parameter files](fpga-object-detection-camera-board/s-parameters)

## Voice Assistant PCB

November 2026 - December 2026, individual. Altium, LTspice, ESP32, C++, Python.

Responds to voice commands and plays music using the Spotify API.

![Final PCB](images/voice-assistant-photo.jpg)

![Altium layout](images/voice-assistant-layout.png)

[Altium files](voice-assistant-pcb/altium) | [Gerbers](voice-assistant-pcb/gerbers)

## Solar Car Motor Controller

August 2024 - August 2025, Solar Gators, team of 4. Altium.

6-layer board that converts the 120 V battery input into SPWM to control the speed of the car's motor. I designed the pre-charge circuit and worked on the routing and layout.

![Altium layout](images/motor-controller-layout.png)

## Tunable Matching Network PCB

August 2026 - Present, RF research at the University of Florida. Altium, LTspice, C++.

4-layer, 10-30 MHz board with a tunable matching network and RF power detector.

## Solar Panel Cleaner PCB

August 2026 - Present, Integrated Product and Process Design with NextEra Energy, team of 7. Altium.

Board with power conversion, motor drivers, sensors, and a microcontroller.

## Electrostatic Potential Solver

November 2026 - December 2026, individual. MATLAB, built on course code by Robert Moore.

Solves for the potential inside a conducting cube.

![Potential with a point charge inside the cube](images/potential-point-charge.png)

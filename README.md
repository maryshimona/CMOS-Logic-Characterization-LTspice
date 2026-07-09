# Comparative Characterization of Static CMOS and Pseudo-NMOS Logic Gates Using LTspice

## Overview

This project presents a comparative analysis of **Static CMOS** and **Pseudo-NMOS** logic families using **LTspice** simulations with the **PTM 65 nm technology model**. The objective is to evaluate the performance of both logic styles by analyzing important design metrics such as propagation delay, rise time, fall time, and average power consumption.

The study focuses on understanding the trade-offs between high-performance CMOS logic and the area-efficient Pseudo-NMOS logic, which are widely used in digital VLSI circuit design.

---

## Objectives

* Design and simulate Static CMOS and Pseudo-NMOS logic gates.
* Compare the electrical characteristics of different logic families.
* Measure timing and power parameters using LTspice.
* Analyze the advantages and limitations of each logic style.

---

## Logic Gates Implemented

### Static CMOS

* CMOS Inverter
* CMOS NOR Gate

### Pseudo-NMOS

* Pseudo-NMOS Inverter
* Pseudo-NMOS NOR Gate

---

## Technology Used

* **Technology Node:** PTM 65 nm
* **Simulation Tool:** LTspice
* **Logic Families:** Static CMOS and Pseudo-NMOS

---

## Performance Parameters Evaluated

* Propagation Delay (tpHL and tpLH)
* Rise Time
* Fall Time
* Average Power Consumption

---



## Simulation Results

Simulation waveforms, schematics, and measurement results are available in the repository.

Key observations include:

* Static CMOS provides lower static power consumption and full voltage swing.
* Pseudo-NMOS offers a simpler circuit structure with fewer transistors but consumes higher static power due to the always-on PMOS transistor.
* Timing characteristics vary depending on the logic family and gate implementation.

---

## Software Requirements

* LTspice
* PTM 65 nm transistor model

---

## Applications

* Digital CMOS Circuit Design
* VLSI Design Education
* Logic Family Performance Analysis
* Academic Research and Laboratory Experiments

---

## Future Improvements

* Include additional logic gates such as NAND, XOR, and XNOR.
* Compare multiple technology nodes.
* Perform temperature and supply voltage variation analysis.
* Extend the work to layout-level simulations.

---

## Author

**Mary Shimona**

Electronics Engineering (VLSI Design & Technology)

---

## License

This project is intended for educational and research purposes.

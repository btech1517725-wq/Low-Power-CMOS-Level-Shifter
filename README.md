# Low-Power CMOS Level Shifter Design and Performance Analysis using eSim
![Tool](https://shields.io)
![Simulator](https://shields.io)
![Domain](https://shields.io)
![Status](https://shields.io)
## 📌 Abstract
With the continuous scaling of CMOS technology, modern System-on-Chip (SoC) architectures employ multiple supply voltage domains (Multi-\(V_{DD}\)) to optimize power consumption and performance. Interfacing low-voltage digital core logic (\(1.2\text{ V}\)) with high-voltage I/O peripherals (\(3.3\text{ V}\)) requires efficient voltage level translation without introducing static short-circuit current. 

This project presents the schematic design, transient simulation, and quantitative performance characterization of a **Differential Cascode Voltage Switch Logic (DCVSL) CMOS Level Shifter** using **eSim** (an open-source EDA tool developed by FOSSEE, IIT Bombay) and **Ngspice**. The proposed design achieves full rail-to-rail voltage conversion from **\(0\text{ V}–1.2\text{ V}\) to \(0\text{ V}–3.3\text{ V}\)** with an ultra-low average propagation delay of **\(1.01\text{ ns}\)**, average power dissipation of **\(23.3\text{ pW}\)**, and a Power-Delay Product (PDP) of **\(2.3533 \times 10^{-20}\text{ J}\)**.

---

## 🎯 Motivation & Problem Statement
* **Direct Connection Issue:** Directly driving a high-voltage (\(3.3\text{ V}\)) CMOS gate with a low-voltage (\(1.2\text{ V}\)) logic high signal prevents the pull-up PMOS transistor (\(V_{DDH} = 3.3\text{ V}\)) from turning off completely (\(\vert{}V_{GS}\vert{} = 3.3\text{ V} - 1.2\text{ V} = 2.1\text{ V} > \vert{}V_{th,p}\vert{}\)). This causes continuous static leakage current and severe power dissipation.
* **Solution:** A cross-coupled DCVSL level shifter isolates the low-voltage domain from the high-voltage pull-up network using differential NMOS pull-down devices and positive feedback PMOS transistors, eliminating static current in steady states.

---

## ⚙️ Circuit Architecture & Working Principle

The designed circuit consists of **6 MOSFETs** divided into two functional stages:

### 1. Input Inverter Stage (\(V_{DDL} = 1.2\text{ V}\) Domain)
* **Components:** Complementary pair comprising PMOS (`M2`) and NMOS (`M1`) powered by \(V_{DDL} = 1.2\text{ V}\).
* **Function:** Receives the primary low-voltage pulse input (\(IN\)) and generates its logical complement (\(\overline{IN}\)) within the \(0\text{ V}–1.2\text{ V}\) domain to drive the differential pull-down network.

### 2. Cross-Coupled Level-Shifting Core (\(V_{DDH} = 3.3\text{ V}\) Domain)
* **Components:** Two pull-down NMOS transistors (`M5`, `M6`) and two cross-coupled pull-up PMOS transistors (`M3`, `M4`) powered by \(V_{DDH} = 3.3\text{ V}\).
* **Transistor Sizing / Strength Ratio:** To overcome the contention between the pull-up PMOS latch (\(3.3\text{ V}\)) and pull-down NMOS transistors driven by \(1.2\text{ V}\), the NMOS transconductance parameter (\(k'_n\)) is strengthened relative to PMOS (\(k'_p\)), ensuring reliable state switching without metastable latching.

### 3. State-by-State Operation
* **Case 1: Input \(IN = 0\text{ V}\) (\(\overline{IN} = 1.2\text{ V}\))**
  * Left NMOS (`M5`) is **OFF**; Right NMOS (`M6`) turns **ON**, pulling the output node (`net-_m3-pad1_`) down to **\(0\text{ V}\) (GND)**.
  * The \(0\text{ V}\) output turns **ON** the cross-coupled Left PMOS (`M3`), pulling the internal left node up to **\(3.3\text{ V}\) (\(V_{DDH}\))**.
  * This \(3.3\text{ V}\) potential turns **OFF** the Right PMOS (`M4`), eliminating any static current path from \(V_{DDH}\) to GND.
* **Case 2: Input \(IN = 1.2\text{ V}\) (\(\overline{IN} = 0\text{ V}\))**
  * Left NMOS (`M5`) turns **ON**, discharging the left node to **\(0\text{ V}\)**; Right NMOS (`M6`) turns **OFF**.
  * The \(0\text{ V}\) potential at the left node turns **ON** the Right PMOS (`M4`), charging the output node cleanly to **\(3.3\text{ V}\) (\(V_{DDH}\))**.
  * The \(3.3\text{ V}\) output turns **OFF** the Left PMOS (`M3`), locking the latch in a zero-static-current state.

---

## 🛠️ Tools, Models & Simulation Setup

* **EDA Suite:** eSim (KiCad Schematic Capture + Ngspice Circuit Simulator)
* **MOSFET Device Models:** Level-1 SPICE Models
  * `esim_mos_n`: `LEVEL=1, VTO=0.7V, KP=500uA/V²`
  * `esim_mos_p`: `LEVEL=1, VTO=-0.7V, KP=50uA/V²`
* **Simulation Configuration:**
  * **Analysis Type:** Transient Analysis (`0s` to `50µs`, Step Size: `0.1ns`)
  * **Low-Voltage Supply (\(V_{DDL}\) / `V1`):** \(1.2\text{ V}\) DC
  * **High-Voltage Supply (\(V_{DDH}\) / `V3`):** \(3.3\text{ V}\) DC
  * **Input Pulse (`V2`):** \(V_{low} = 0\text{ V}\), \(V_{high} = 1.2\text{ V}\), \(t_r = 1\text{ ns}\), \(t_f = 1\text{ ns}\), Pulse Width = \(10\,\mu\text{s}\), Period = \(20\,\mu\text{s}\)

---

## 📊 Performance Analysis & Measured Results

All timing and power metrics were extracted directly from Ngspice transient simulations using `.meas` directives:

| Parameter | Symbol / Formula | Measured Value |
| :--- | :--- | :--- |
| **Input Voltage Swing** | \(V_{IN}\) (`net-_m2-pad2_`) | **\(0\text{ V} – 1.2\text{ V}\)** |
| **Output Voltage Swing** | \(V_{OUT}\) (`net-_m3-pad1_`) | **\(0\text{ V} – 3.3\text{ V}\)** |
| **Output Rise Time (\(10\% \rightarrow 90\%\))** | \(t_r\) (\(0.33\text{ V} \rightarrow 2.97\text{ V}\)) | **\(0.26\text{ ns}\)** |
| **Output Fall Time (\(90\% \rightarrow 10\%\))** | \(t_f\) (\(2.97\text{ V} \rightarrow 0.33\text{ V}\)) | **\(0.14\text{ ns}\)** |
| **Low-to-High Propagation Delay** | \(t_{PLH}\) (\(50\% \text{ IN} \rightarrow 50\% \text{ OUT}\)) | **\(1.02\text{ ns}\)** |
| **High-to-Low Propagation Delay** | \(t_{PHL}\) (\(50\% \text{ IN} \rightarrow 50\% \text{ OUT}\)) | **\(1.00\text{ ns}\)** |
| **Average Propagation Delay** | \(t_{pd} = \frac{t_{PLH} + t_{PHL}}{2}\) | **\(1.01\text{ ns}\)** |
| **Average Power Consumption** | \(P_{avg} = \frac{1}{T}\int_0^T P(t)\,dt\) | **\(23.3\text{ pW}\)** |
| **Power-Delay Product (PDP)** | \(\text{PDP} = P_{avg} \times t_{pd}\) | **\(2.3533 \times 10^{-20}\text{ J}\)** |

### Mathematical Calculations
1. **Average Propagation Delay (\(t_{pd}\)):**
   \[t_{pd} = \frac{t_{PLH} + t_{PHL}}{2} = \frac{1.02\text{ ns} + 1.00\text{ ns}}{2} = 1.01\text{ ns}\]
2. **Power-Delay Product (\(\text{PDP}\)):**
   \[\text{PDP} = P_{avg} \times t_{pd} = (23.3 \times 10^{-12}\text{ W}) \times (1.01 \times 10^{-9}\text{ s}) = 2.3533 \times 10^{-20}\text{ J}\]

---

## 📈 Schematic & Waveforms

### 1. KiCad Schematic Diagram
![Circuit Schematic](schematic.png)

### 2. Ngspice Transient Output Waveform
* **Green Trace (`net-_m2-pad2_`):** Low-voltage input pulse (\(0\text{ V}\) to \(1.2\text{ V}\)).
* **Red Trace (`net-_m3-pad1_`):** Level-shifted full-swing output (\(0\text{ V}\) to \(3.3\text{ V}\)).

![Output Waveform](waveform.png)

---
### 3. Ngspice Simulation & `.meas` Console Output
![Simulation Results](Screenshot%202026-12-08%20003046.png)
## 💡 Key Advantages & Applications

### Advantages
* **Zero Static Short-Circuit Power:** Cross-coupled PMOS feedback completely cuts off pull-up current during steady logic states.
* **Full Rail-to-Rail Swing:** Restores output voltage cleanly up to \(V_{DDH}\) (\(3.3\text{ V}\)) without threshold voltage drop.
* **Fast Switching Speed:** Sub-nanosecond rise (\(0.26\text{ ns}\)) and fall (\(0.14\text{ ns}\)) transitions with \(1.01\text{ ns}\) propagation delay.

### Real-World VLSI Applications
* **Multi-\(V_{DD}\) SoCs & Microprocessors:** Bridging ultra-low-power CPU cores (\(1.0\text{ V}–1.2\text{ V}\)) with standard I/O interfaces (\(3.3\text{ V}\)).
* **IoT & Biomedical Wearable Devices:** Interfacing sub-threshold sensor front-ends with wireless transceiver modules.
* **Memory Peripheral Circuits:** Driving high-voltage word-lines and sense amplifiers in SRAM/Flash architectures.

---

## 📂 Repository Structure
```text
├── cmoslevelshifter.kicad_sch   # eSim/KiCad schematic design file
├── cmoslevelshifter.pro         # Project configuration file
├── cmoslevelshifter.cir.out     # Ngspice netlist with MOSFET models & .meas script
├── schematic.png                # Complete circuit schematic screenshot
├── waveform.png                 # Transient simulation waveform plot
└── README.md                    # Project documentation and performance analysis
```

---

## 🚀 How to Reproduce the Simulation
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Open the project folder in **eSim** or launch a terminal in the directory.
3. Run Ngspice on the netlist file:
   ```bash
   ngspice cmoslevelshifter.cir.out
   ```
4. Plot the input and shifted output waveforms:
   ```spice
   plot v("net-_m2-pad2_") v("net-_m3-pad1_")
   ```

---

## 🔮 Future Scope
* Extending the topology to **sub-threshold voltage translation** ($0.4\text{ V} \rightarrow 3.3\text{ V}$) using current-mirror-assisted level shifters.
* Layout design and post-layout parasitic extraction (PEX) using **Magic VLSI** and **Netgen** (LVS verification).
* Monte Carlo process-voltage-temperature (PVT) corner analysis across `FF`, `SS`, `FS`, and `SF` corners.
*
## 🧩 Key Engineering Challenges & Solutions

| Challenge Faced | Root Cause | Engineering Solution Applied |
| :--- | :--- | :--- |
| **Metastable Latching at $1.65\text{ V}$** | Pull-up PMOS ($3.3\text{ V}$) overpowered pull-down NMOS ($1.2\text{ V}$ gate drive) during state transitions. | Tuned NMOS transconductance ratio ($k'_n = 500\,\mu\text{A/V}^2$ vs. $k'_p = 50\,\mu\text{A/V}^2$) to ensure strong pull-down capability. |
| **Static Short-Circuit Current** | Direct connection of $1.2\text{ V}$ logic to $3.3\text{ V}$ CMOS gate prevents full PMOS turn-off. | Implemented a cross-coupled DCVSL positive-feedback latch to completely isolate $V_{DDH}$ in steady states. |
| **Automated Metric Extraction** | Manual cursor measurement on waveforms introduces human error. | Wrote embedded Ngspice `.meas` scripts to extract exact $t_r$, $t_f$, $t_{PLH}$, $t_{PHL}$, and average power. |
## 🔌 Component & Pin Mapping

| Component | Type | Gate Connection | Drain Connection | Source / Bulk | Role in Circuit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **M1** | NMOS | `IN` (`V2`) | $\overline{IN}$ | `GND` | Input inverter pull-down |
| **M2** | PMOS | `IN` (`V2`) | $\overline{IN}$ | $V_{DDL}$ ($1.2\text{ V}$) | Input inverter pull-up |
| **M3** | PMOS | $V_{OUT}$ | Internal Node A | $V_{DDH}$ ($3.3\text{ V}$) | Cross-coupled feedback latch |
| **M4** | PMOS | Internal Node A | $V_{OUT}$ | $V_{DDH}$ ($3.3\text{ V}$) | Output pull-up driver |
| **M5** | NMOS | `IN` (`V2`) | Internal Node A | `GND` | Differential pull-down (Left) |
| **M6** | NMOS | $\overline{IN}$ | $V_{OUT}$ | `GND` | Differential pull-down (Right) |
## 🙏 Acknowledgement
* Circuit design and simulation performed using **eSim**, an open-source EDA tool 
* Guided by standard VLSI low-power multi-$V_{DD}$ design methodologies.

## 👤 Author
* **GitHub:** [@btech1517725-wq](https://github.com)
*

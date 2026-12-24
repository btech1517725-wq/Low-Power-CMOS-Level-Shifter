# Low-Power CMOS Level Shifter Design and Performance Analysis using eSim

## 📌 Abstract

With the continuous scaling of CMOS technology, modern System-on-Chip (SoC) architectures employ multiple supply voltage domains (Multi-VDD) to optimize power consumption and performance. Interfacing low-voltage digital core logic (1.2V) with high-voltage I/O peripherals (3.3V) requires efficient voltage level translation without introducing static short-circuit current.

This project presents the schematic design, transient simulation, and quantitative performance characterization of a **Differential Cascode Voltage Switch Logic (DCVSL) CMOS Level Shifter** using **eSim** (an open-source EDA tool developed by FOSSEE, IIT Bombay) and **Ngspice**. The proposed design achieves full rail-to-rail voltage conversion from **0V–1.2V to 0V–3.3V** with an ultra-low average propagation delay of **1.01 ns**, average power dissipation of **23.3 pW**, and a Power-Delay Product (PDP) of **2.3533 x 10^-20 J**.

---

## 🎯 Motivation & Problem Statement

- **Direct Connection Issue:** Directly driving a high-voltage (3.3V) CMOS gate with a low-voltage (1.2V) logic high signal prevents the pull-up PMOS transistor (VDDH = 3.3V) from turning off completely (|VGS| = 3.3V - 1.2V = 2.1V > |Vth,p|). This causes continuous static leakage current and severe power dissipation.

- **Solution:** A cross-coupled DCVSL level shifter isolates the low-voltage domain from the high-voltage pull-up network using differential NMOS pull-down devices and positive feedback PMOS transistors, eliminating static current in steady states.

---

## ⚙️ Circuit Architecture & Working Principle

The designed circuit consists of **6 MOSFETs** divided into two functional stages:

### 1. Input Inverter Stage (VDDL = 1.2V Domain)

- **Components:** Complementary pair comprising PMOS (M2) and NMOS (M1) powered by VDDL = 1.2V.
- **Function:** Receives the primary low-voltage pulse input (IN) and generates its logical complement (IN_bar) within the 0V–1.2V domain to drive the differential pull-down network.

### 2. Cross-Coupled Level-Shifting Core (VDDH = 3.3V Domain)

- **Components:** Two pull-down NMOS transistors (M5, M6) and two cross-coupled pull-up PMOS transistors (M3, M4) powered by VDDH = 3.3V.
- **Transistor Sizing / Strength Ratio:** To overcome the contention between the pull-up PMOS latch (3.3V) and pull-down NMOS transistors driven by 1.2V, the NMOS transconductance parameter (k'n) is strengthened relative to PMOS (k'p), ensuring reliable state switching without metastable latching.

### 3. State-by-State Operation

- **Case 1: Input IN = 0V (IN_bar = 1.2V)**
    - Left NMOS (M5) is **OFF**; Right NMOS (M6) turns **ON**, pulling the output node down to **0V (GND)**.
    - The 0V output turns **ON** the cross-coupled Left PMOS (M3), pulling the internal left node up to **3.3V (VDDH)**.
    - This 3.3V potential turns **OFF** the Right PMOS (M4), eliminating any static current path from VDDH to GND.

- **Case 2: Input IN = 1.2V (IN_bar = 0V)**
    - Left NMOS (M5) turns **ON**, discharging the left node to **0V**; Right NMOS (M6) turns **OFF**.
    - The 0V potential at the left node turns **ON** the Right PMOS (M4), charging the output node cleanly to **3.3V (VDDH)**.
    - The 3.3V output turns **OFF** the Left PMOS (M3), locking the latch in a zero-static-current state.

---

## 🛠️ Tools, Models & Simulation Setup

- **EDA Suite:** eSim (KiCad Schematic Capture + Ngspice Circuit Simulator)
- **MOSFET Device Models:** Level-1 SPICE Models
    - `esim_mos_n`: LEVEL=1, VTO=0.7V, KP=500uA/V²
    - `esim_mos_p`: LEVEL=1, VTO=-0.7V, KP=50uA/V²
- **Simulation Configuration:**
    - **Analysis Type:** Transient Analysis (0s to 50us, Step Size: 0.1ns)
    - **Low-Voltage Supply (VDDL / V1):** 1.2V DC
    - **High-Voltage Supply (VDDH / V3):** 3.3V DC
    - **Input Pulse (V2):** Vlow = 0V, Vhigh = 1.2V, tr = 1ns, tf = 1ns, Pulse Width = 10us, Period = 20us

---

## 📊 Performance Analysis & Measured Results

All timing and power metrics were extracted directly from Ngspice transient simulations using `.meas` directives:

| Parameter | Symbol / Formula | Measured Value |
|---|---|---|
| **Input Voltage Swing** | VIN | **0V – 1.2V** |
| **Output Voltage Swing** | VOUT | **0V – 3.3V** |
| **Output Rise Time (10% to 90%)** | tr (0.33V to 2.97V) | **0.26 ns** |
| **Output Fall Time (90% to 10%)** | tf (2.97V to 0.33V) | **0.14 ns** |
| **Low-to-High Propagation Delay** | tPLH (50% IN to 50% OUT) | **1.02 ns** |
| **High-to-Low Propagation Delay** | tPHL (50% IN to 50% OUT) | **1.00 ns** |
| **Average Propagation Delay** | tpd = (tPLH + tPHL) / 2 | **1.01 ns** |
| **Average Power Consumption** | Pavg | **23.3 pW** |
| **Power-Delay Product (PDP)** | PDP = Pavg x tpd | **2.3533 x 10^-20 J** |

### Mathematical Calculations

1. **Average Propagation Delay (tpd):** tpd = (1.02 ns + 1.00 ns) / 2 = 1.01 ns
2. **Power-Delay Product (PDP):** PDP = 23.3 x 10^-12 W x 1.01 x 10^-9 s = 2.3533 x 10^-20 J

---

## 📈 Schematic & Waveforms

### 1. KiCad Schematic Diagram

![Circuit Schematic](schematic.png)

### 2. Ngspice Transient Output Waveform

- **Green Trace:** Low-voltage input pulse (0V to 1.2V).
- **Red Trace:** Level-shifted full-swing output (0V to 3.3V).

![Output Waveform](waveform.png)

---
### 3. Ngspice .meas Console Output

![Simulation Results](meas_output.png)
## 💡 Key Advantages & Applications

### Advantages

- **Zero Static Short-Circuit Power:** Cross-coupled PMOS feedback completely cuts off pull-up current during steady logic states.
- **Full Rail-to-Rail Swing:** Restores output voltage cleanly up to VDDH (3.3V) without threshold voltage drop.
- **Fast Switching Speed:** Sub-nanosecond rise (0.26 ns) and fall (0.14 ns) transitions with 1.01 ns propagation delay.

### Real-World VLSI Applications

- **Multi-VDD SoCs & Microprocessors:** Bridging ultra-low-power CPU cores (1.0V–1.2V) with standard I/O interfaces (3.3V).
- **IoT & Biomedical Wearable Devices:** Interfacing sub-threshold sensor front-ends with wireless transceiver modules.
- **Memory Peripheral Circuits:** Driving high-voltage word-lines and sense amplifiers in SRAM/Flash architectures.

---

## 📂 Repository Structure

```
├── cmoslevelshifter.kicad_sch   # eSim/KiCad schematic design file
├── cmoslevelshifter.cir         # Generated circuit netlist
├── cmoslevelshifter.cir.out     # Ngspice netlist with MOSFET models & .meas script
├── schematic.png                # Complete circuit schematic screenshot
├── waveform.png                 # Transient simulation waveform plot
├── meas_output.png              # Ngspice .meas measurement results 
└── README.md                    # Project documentation and performance analysis
```

---

## 🚀 How to Reproduce the Simulation

1. Clone this repository:
   ```bash
   git clone https://github.com/btech1517725-wq/Low-Power-CMOS-Level-Shifter.git
   ```
2. Open the project folder in **eSim** or launch a terminal in the directory.
3. Run Ngspice on the netlist file:
   ```bash
   ngspice cmoslevelshifter.cir.out
   ```
4. Plot the input and shifted output waveforms:
   ```
   plot v("net-_m2-pad2_") v("net-_m3-pad1_")
   ```

---

## 🔮 Future Scope

- Extending the topology to **sub-threshold voltage translation (0.4V to 3.3V)** using current-mirror-assisted level shifters.
- Layout design and post-layout parasitic extraction (PEX) using **Magic VLSI** and **Netgen** (LVS verification).
- Monte Carlo process-voltage-temperature (PVT) corner analysis across FF, SS, FS, and SF corners.

---

## 🧩 Key Engineering Challenges & Solutions

| Challenge Faced | Root Cause | Engineering Solution Applied |
|---|---|---|
| **Metastable Latching at 1.65V** | Pull-up PMOS (3.3V) overpowered pull-down NMOS (1.2V gate drive) during state transitions. | Tuned NMOS transconductance ratio (k'n = 500 uA/V² vs. k'p = 50 uA/V²) to ensure strong pull-down capability. |
| **Static Short-Circuit Current** | Direct connection of 1.2V logic to 3.3V CMOS gate prevents full PMOS turn-off. | Implemented a cross-coupled DCVSL positive-feedback latch to completely isolate VDDH in steady states. |
| **Automated Metric Extraction** | Manual cursor measurement on waveforms introduces human error. | Wrote embedded Ngspice `.meas` scripts to extract exact tr, tf, tPLH, tPHL, and average power. |

---

## 🔌 Component & Pin Mapping

| Component | Type | Gate Connection | Drain Connection | Source / Bulk | Role in Circuit |
|---|---|---|---|---|---|
| **M1** | NMOS | IN (V2) | IN_bar | GND | Input inverter pull-down |
| **M2** | PMOS | IN (V2) | IN_bar | VDDL (1.2V) | Input inverter pull-up |
| **M3** | PMOS | VOUT | Internal Node A | VDDH (3.3V) | Cross-coupled feedback latch |
| **M4** | PMOS | Internal Node A | VOUT | VDDH (3.3V) | Output pull-up driver |
| **M5** | NMOS | IN (V2) | Internal Node A | GND | Differential pull-down (Left) |
| **M6** | NMOS | IN_bar | VOUT | GND | Differential pull-down (Right) |

---

## 🙏 Acknowledgement

- Circuit design and simulation performed using **eSim**, an open-source EDA tool developed by FOSSEE, IIT Bombay.
- Guided by standard VLSI low-power multi-VDD design methodologies.

---

## 👤 Author

**Raunak**

B.Tech – Electronics and Communication Engineering
Birla Institute of Technology, Mesra

- **GitHub:** https://github.com/btech1517725-wq
- **LinkedIn:** https://linkedin.com/in/raunak-dubey-21b695351

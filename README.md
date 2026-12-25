# LM358 Dual Op-Amp Breakout Board

This repository contains the complete schematic and PCB design for the **LM358 Dual Operational Amplifier IC**, created using KiCad as part of the weekly electronics assignment.

---

## 1. Component Overview & Datasheet Parameter Analysis

The LM358 consists of two independent, high-gain, internally frequency-compensated operational amplifiers designed specifically to operate from a single power supply over a wide range of voltages.

### Key Datasheet Parameters:
| Parameter | Specification | Notes / Significance |
| :--- | :--- | :--- |
| **Supply Voltage ($V_{CC}$)** | $3\text{ V}$ to $32\text{ V}$ (Single) / $\pm 1.5\text{ V}$ to $\pm 16\text{ V}$ (Dual) | Wide supply voltage range allows flexible usage. |
| **Supply Current** | $\sim 0.7\text{ mA}$ | Drain is essentially independent of the magnitude of supply voltage. |
| **Unity Gain Bandwidth** | $1\text{ MHz}$ | Frequency limit for unity voltage gain. |
| **Input Offset Voltage** | $2\text{ mV}$ (typical), $7\text{ mV}$ (max) | Measures intrinsic DC input voltage mismatch. |
| **Common-Mode Input Range** | Includes Ground ($0\text{ V}$) | Can directly sense ground-level signals on a single supply. |
| **Package** | 8-Pin DIP (`DIP-8_W7.62mm`) | Standard through-hole form factor for easy prototyping. |

---

## 2. Schematic Diagram

![LM358 Breakout Schematic](schematic.png)

---

## 3. PCB Layout & 3D View

### 2D PCB Layout
![LM358 PCB Layout](pcb_layout.png)

### 3D Board Render
![LM358 3D View](pcb_3d.png)

---

## 4. Breakout Board Design Features

- **DIP-8 Pin Breakout:** All 8 pins of the LM358 are broken out onto two standard 4-pin 2.54 mm pitch headers (`J1` and `J2`) for seamless breadboard prototyping.
- **Power Decoupling:** Includes a $100\text{ nF}$ ($0.1\ \mu\text{F}$) ceramic bypass capacitor (`C1`) between $V_{CC}$ and $GND$ to suppress power supply transients and high-frequency noise.
- **Visual Power Indicator:** An on-board 5 mm LED (`D1`) in series with a $1\text{ k}\Omega$ current-limiting resistor (`R1`) indicates active power rail status.
- **Compact 2-Layer PCB:** Tight `Edge.Cuts` board outline, clean `F.Cu` copper routing, and a bottom-layer (`B.Cu`) `GND` filled zone (copper pour) for low-noise ground return paths.
- **ERC & DRC Verified:** Passed both **Electrical Rules Check (ERC)** and **Design Rules Check (DRC)** with **0 Errors**.

---

## 5. Repository Structure
- `LM358.kicad_pro` - KiCad project file.
- `LM358.kicad_sch` - KiCad schematic file (with assigned footprints).
- `LM358.kicad_pcb` - KiCad PCB layout file.
- `schematic.png` - Exported schematic diagram.
- `pcb_layout.png` - 2D PCB layout with copper routing and GND filled zone.
- `pcb_3d.png` - 3D render of the final breakout board.

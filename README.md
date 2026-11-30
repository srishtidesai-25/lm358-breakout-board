# LM358 Dual Op-Amp Breakout Board

This repository contains the schematic and breakout board design for the **LM358 Dual Operational Amplifier IC**, created using KiCad as part of the weekly electronics assignment.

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
| **Package** | 8-Pin DIP / SOIC | Standard compact form-factor. |

---

## 2. Schematic Diagram

![LM358 Breakout Schematic](schematic.png)

---

## 3. Breakout Board Design Features

- **DIP-8 Pin Breakout:** All 8 pins of the LM358 are broken out onto two standard 4-pin 2.54mm pitch headers (`J1` and `J2`) for seamless breadboard prototyping.
- **Power Decoupling:** Includes a $100\text{ nF}$ ($0.1\ \mu\text{F}$) ceramic bypass capacitor (`C1`) between $V_{CC}$ and $GND$ to suppress power supply transients and high-frequency noise.
- **Visual Power Indicator:** An on-board LED (`D1`) in series with a $1\text{ k}\Omega$ current-limiting resistor (`R1`) indicates active power rail status.
- **ERC Verified:** Electrical Rules Check (ERC) was executed and passed with **0 Errors and 0 Warnings** using proper `PWR_FLAG` power driving annotations.

---

## 4. Repository Structure
- `LM358_Breakout.kicad_sch` - KiCad schematic file.
- `schematic.png` - Exported schematic diagram.

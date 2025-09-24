# 7.4 V Lithium Battery Charger with Arduino

This repository contains the schematic and PCB design files for a **two-stage Li-ion charger**.  
The circuit charges a 2-cell (7.4 V nominal) lithium battery pack using **constant-current (CC)** first and then **constant-voltage (CV)** control.

## Features
- **Automatic CC/CV mode switching** using a 12 V SPDT relay controlled by an Arduino.
- **Current and voltage sensing** through a precision shunt resistor for safe charging.
- **LCD display** to show battery voltage, charge current, and mode.
- Powered from a 12 V DC input.

## Hardware Overview
- **LM317** regulator configured for constant current.
- **LM317** regulator configured for constant voltage.
- **Atmega328p-AU** for monitoring and relay control.
- **SPDT relay** to switch between CC and CV stages.
- **Shunt resistor** for current measurement.

## Folder Structure
├─ Schematic/ # Circuit schematic files (EasyEDA or PDF export)
├─ PCB/ # PCB design files (Gerber, EasyEDA project)
├─ Firmware/ # Arduino sketch for monitoring and relay control (if provided)
└─ README.md


## Getting Started
1. Open the design files in **EasyEDA** (or your preferred EDA tool) to view or modify.
2. Generate **Gerber files** for fabrication if you want to manufacture the PCB.
3. Upload the Arduino firmware (if included) to your microcontroller.

## Safety Notice
Lithium-ion batteries can be hazardous if overcharged or short-circuited.  
Double-check all connections and ensure proper fusing and thermal management before use.

## License
Specify your chosen license here (e.g., MIT, CC-BY-SA).

---

**Author:** Your Name  
**Date:** Initial release YYYY-MM-DD

# AI-Based Industrial Motor Health Monitoring — Week 2

This repository contains the Week 2 electronic schematic design and simulation-planning package.

## Project scope
A low-voltage educational prototype that monitors motor vibration, current and surface temperature. An ESP32-S3 collects sensor data for feature extraction and later predictive-maintenance development.

## Contents
- `Documentation/Week2_Electronic_Schematic_and_Simulation_Report.docx` — main report.
- `Hardware/System_Architecture.png` — system-level block architecture.
- `Hardware/Preliminary_Schematic_Concept.png` — conceptual sensor-interface overview.
- `Hardware/Annotated_Interface_Schematic.png` — annotated connection-level wiring reference.
- `Simulation/LTspice/Week2_Sensor_Interface.cir` — simplified SPICE netlist for analogue interface studies.
- `Documentation/Bill_of_Materials.csv` — preliminary component list.

## Important engineering limitations
1. The schematic is a preliminary design proposal, not a production-certified industrial controller.
2. The SPICE file is a simplified interface model. It does not model the internal transistor-level behaviour of the ADXL335, ACS712, ESP32-S3, or DS18B20.
3. The report distinguishes datasheet specifications, calculations, and simulation targets. No physical prototype measurements are claimed.
4. Do not connect this student prototype directly to mains wiring. Use an isolated, low-voltage motor test setup and qualified supervision.

## Suggested tools
- KiCad: schematic capture and ERC.
- LTspice: analogue interface transient and AC analysis.
- ESP-IDF / Arduino framework: later firmware stage.

## How to use the SPICE netlist
Open `Week2_Sensor_Interface.cir` in LTspice (File > Open), click Run, and inspect `V(adc_in)` and `V(acc_in)`. For AC analysis, comment out `.tran`, uncomment `.ac`, and set the independent sources' AC amplitude to 1. Record screenshots and measured values only after running the simulation.

## Revision status
Week 2 — preliminary schematic and simulation plan. Replace this status with measured/simulated evidence as the design is actually validated.

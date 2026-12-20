# AI-Based Industrial Motor Health Monitoring and Predictive Maintenance System

## Current status
**Week 1 – Product Conceptualization and Requirement Analysis**

This repository contains the Week 1 product concept, requirements and proposed architecture for a multi-sensor motor condition-monitoring prototype.

> This is a proposal. Hardware integration, data collection, AI training and dashboard testing are planned activities, not completed results.

## Problem
Unexpected motor abnormalities can interrupt operations and increase maintenance effort. This project explores whether vibration, surface temperature and DC current measurements can be combined to identify deviations from normal operating behaviour.

## Proposed solution
An ESP32 is proposed for sensor acquisition and Wi-Fi communication. Preliminary sensors are ADXL345 (three-axis vibration), DS18B20 (temperature) and INA219 (DC current/voltage in a suitable low-voltage circuit). Python-based analysis will calculate signal features and evaluate a baseline anomaly-detection approach. A dashboard is planned for readings, trends and condition status.

## Week 1 deliverables
- `Documentation/Week1_Project_Proposal.docx` – full concept and requirements report.
- `Documentation/Project_Description_200_Words.txt` – portal description.
- `Hardware/System_Block_Diagram.png` – conceptual architecture.

## Planned repository structure
- `Documentation/` – proposal and future reports.
- `Hardware/` – block diagram, circuit design and component information.
- `Firmware/` – ESP32 firmware, to be developed later.
- `Dataset/` – labelled motor readings, to be collected later.
- `AI_Model/` – notebooks and model evaluation, later stage.
- `Dashboard/` – visualization code, later stage.
- `Results/` – genuine test evidence, later stage.

## Safety and limitations
The initial demonstrator is intended for a low-voltage DC motor. Do not connect a motor or mains supply directly to an ESP32. Use suitable drivers, current limits, isolation and supervision. This student prototype is not a certified industrial safety or protection device. An anomaly alert is not proof of a specific mechanical fault.

## Week 1 scope
Product conceptualization, market analysis, user requirements, functional and non-functional requirements, architecture, feasibility, risk analysis and a four-week roadmap.

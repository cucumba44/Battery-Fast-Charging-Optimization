# Battery-Fast-Charging-Optimization
# Lithium-Ion Fast Charging Optimization via Single Particle Model (SPM)

## Overview
This project simulates and optimizes fast-charging strategies for Lithium-ion batteries using the Simscape Battery Single Particle Model in MATLAB/Simulink. It compares a standard Constant Current-Constant Voltage (CC-CV) baseline against a custom multi-stage step-down charging profile designed to minimize charge time while preventing physical lithium surface depletion (mass transport limits).

## Control Architecture
![Simulink Model](images/simulink_block_diagram.png)

## Methodology
1. **Electrochemical Modeling:** Utilized the Simscape SPM to capture internal cell dynamics and physical constraints.
2. **Baseline Establishment:** Ran a 1.0A CC-CV charge on a 2.31Ah cell geometry to determine baseline charge time and physical lithium diffusion limits.
3. **Control Strategy:** Engineered a feedback-based Battery Management System (BMS) logic using a Coulomb counter to execute a 4-stage current profile: 
   * Stage 1: 2.0A (until 40% SOC)
   * Stage 2: 1.5A (until 60% SOC)
   * Stage 3: 1.0A (until 70% SOC)
   * Stage 4: 0.5A (until 80% SOC cutoff)

## Results
* The baseline trickle charge safely reached maximum capacity without violating mass transport limits, establishing the 2.31Ah capacity.
* The custom multi-stage profile successfully drove the cell from 20% to 80% SOC in approximately **70 minutes** (4200 seconds) while staying within safe solid-phase concentration thresholds. 

## Repository Structure
* `models/`: Contains the Simulink (`.slx`) block diagrams for the baseline and optimized closed-loop circuits.
* `images/`: Contains exported graphs of Current, Voltage, and State of Charge (SOC) results.

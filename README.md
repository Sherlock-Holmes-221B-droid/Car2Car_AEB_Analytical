# Car-to-Car Autonomous Emergency Braking (AEB) System

## Overview

This project implements a **Car-to-Car Autonomous Emergency Braking (AEB)** system using MATLAB/Simulink. The model continuously monitors the distance and relative velocity between an ego vehicle and a target vehicle to predict potential collision risks and automatically apply braking when necessary.

The system also incorporates **Forward Collision Warning (FCW)** functionality to alert the driver before emergency braking interventions are triggered.

---

## System Architecture

![Car2Car_AEB](Car2Car_AEB.png)

---

## Features

- Forward Collision Warning (FCW)
- Time-To-Collision (TTC) calculation
- Multi-stage braking strategy
- Automatic Emergency Braking (AEB)
- Distance and relative velocity monitoring
- Vehicle dynamics simulation
- Ego and target vehicle interaction modeling
- Stopping distance calculation
- Deceleration command generation

---

## Model Description

The Simulink model consists of the following major subsystems:

### 1. Vehicle Dynamics

The vehicle dynamics block simulates the motion of both:

- Ego Vehicle
- Target Vehicle

Inputs:
- Initial speed
- Deceleration command
- Vehicle positions

Outputs:
- Vehicle positions
- Vehicle velocities
- Relative position
- Distance between vehicles

---

### 2. Distance Calculation

The distance between the ego vehicle and target vehicle is continuously calculated.

```text
Distance = Target Position - Ego Position
```

This distance is used as the primary parameter for collision assessment.

---

### 3. Time-To-Collision (TTC) Calculation

The TTC block estimates the remaining time before a collision occurs based on:

- Relative distance
- Relative velocity

```text
TTC = Distance / Relative Velocity
```

The TTC value is used to determine the warning and braking levels.

---

### 4. Stopping Time Calculation

Different braking levels are evaluated using predefined deceleration values.

Example deceleration levels:

- PB1 = 0.4 m/s²
- PB2 = 0.6 m/s²
- Full Brake = 9.81 m/s²

The stopping time for each braking stage is calculated and forwarded to the AEB logic.

---

### 5. Forward Collision Warning (FCW)

The FCW module generates warning signals when the TTC falls below a predefined threshold.

Output:

- FCW Activate = 1 → Warning Active
- FCW Activate = 0 → No Warning

---

### 6. Autonomous Emergency Braking (AEB) Logic

The AEB controller continuously compares:

- TTC
- FCW thresholds
- Partial braking thresholds
- Full braking thresholds

Based on these conditions, the system activates:

| Stage | Action |
|---------|---------|
| FCW | Driver Warning |
| PB1 | Partial Braking Level 1 |
| PB2 | Partial Braking Level 2 |
| FB | Full Emergency Braking |
| STOP | Vehicle Stop Command |

Outputs:

- AEB Status
- Deceleration Command
- FCW Status

---

## Inputs

| Signal | Description |
|----------|-------------|
| Initial Ego Speed | Initial speed of ego vehicle |
| Initial Target Speed | Initial speed of target vehicle |
| Initial Distance | Distance between vehicles |
| Deceleration Command | Brake request from AEB controller |

---

## Outputs

| Signal | Description |
|----------|-------------|
| TTC | Time To Collision |
| FCW Activate | Warning status |
| AEB Status | Brake intervention status |
| Deceleration | Requested braking |
| Ego Velocity | Current ego vehicle speed |

---

## Simulation Workflow

1. Initialize ego and target vehicle speeds.
2. Compute the relative distance.
3. Calculate TTC.
4. Generate FCW alert if collision risk exists.
5. Evaluate braking thresholds.
6. Apply partial braking if required.
7. Apply full emergency braking when collision becomes imminent.
8. Stop the vehicle safely before impact.

---

## Applications

- Advanced Driver Assistance Systems (ADAS)
- Forward Collision Warning Systems
- Autonomous Emergency Braking Systems
- Functional Safety Validation
- Automotive Control Algorithm Development
- Model-Based Design (MBD)

---

## Requirements

- MATLAB R2022a (or later)
- Simulink
- Stateflow
---

## Author

**Amal Nambiar**  


---

## License

This project is intended for educational, research, and development purposes.

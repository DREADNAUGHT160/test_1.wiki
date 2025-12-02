# 2. System Architecture

The system contains three main components:

### 1. Radar Sensor (Infineon BGT60TR13C)
Captures motion through FMCW sweeps.

### 2. Raspberry Pi
- Interfaces with the radar via Infineon SDK
- Performs preprocessing:
  - Range–Doppler cube
  - Range–Time map
  - Doppler–Time map
- Sends processed frames to the Zukimo board via Ethernet

### 3. Zukimo Board
- Runs the TVM-compiled CNN model
- Executes C++ inference application
- Outputs predicted gestures

---

## Data Flow Diagram

![Flowchart](images/flowchart.png)

---

## Setup Photo (from original project)

![Radar Setup](images/radar_setup.png)

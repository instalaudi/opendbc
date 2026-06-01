# Guide: Porting Ford TRON Platform Vehicles for the $10k Bounty

## 1. Overview

This document outlines the engineering plan to add openpilot support for the Ford F-150 (2026+) and other vehicles based on Ford's new "TRON" electronics platform. Successful completion of this port is eligible for a bounty of up to $10,000.

### Bounty Requirements:

*   **$10,000 (Full Support):**
    *   A complete, tested, and documented harness design (schematic).
    *   High-quality, stable lateral control (steering).
    *   A proof-of-concept for longitudinal control (acceleration/braking).
    *   A seamless user experience: plug-and-play after hardware installation.
    *   Clean, well-documented code submitted as a Pull Request.

*   **$2,000 (Partial Support):**
    *   Working lateral control.
    *   Support that requires manual user configuration (e.g., setting params) to enable.
    *   Does not require a final harness design or longitudinal control.

---

## 2. Hardware: The Harness

The TRON platform utilizes a modern, gateway-centric vehicle architecture. A custom harness is required to intercept the necessary CAN buses.

### 2.1. Architecture and Connection Point

Unlike previous generations, simply intercepting the front camera is likely insufficient. The primary control commands are likely routed through a central ADAS/Gateway module. The main harness connection point will be at this module.

**Your Tasks:**
1.  Locate the primary ADAS module in the vehicle. It's often located behind the glove box or in the driver-side footwell.
2.  Identify the main connectors to this module.
3.  Using a multimeter and wiring diagrams, determine the pinout for Power, Ground, and the critical CAN buses.

### 2.2. Required CAN Buses

You will need to intercept at least two CAN buses:
*   **Powertrain/Chassis CAN:** Carries messages for vehicle speed, steering angle, pedal inputs, and cruise control state. This is for *reading* vehicle state.
*   **ADAS Control CAN:** The bus used by the ADAS module to send control commands to the Power Steering (EPAS) and Powertrain/Brake controllers. This is for *sending* openpilot commands.

### 2.3. Harness Schematic

A successful port requires a professional schematic for the harness. It must include:
*   Vehicle-specific connectors (part numbers for male and female ends).
*   A comma power connector.
*   Connections to the intercepted CAN buses.
*   Safety relays to ensure that when openpilot is off or disconnected, the stock ADAS module is reconnected, restoring all factory functionality. The harness must "fail silent" and not interfere with the car's operation.

---

## 3. Software Implementation

This section details the steps for the software port, which should be developed in a fork of the `openpilot` repository.

### 3.1. Fingerprinting

The first step is to uniquely identify the TRON F-150.
1.  Connect to the vehicle's OBD-II port and use `tools/CAN_probe.py` to find ECU firmware versions.
2.  Alternatively, use cabana to log traffic on the Powertrain CAN bus and identify a set of message IDs unique to this platform.
3.  Add a new `CarFingerprint` entry to `selfdrive/car/ford/values.py`. If the TRON platform is significantly different, you may need to create a new `selfdrive/car/ford_tron` directory. For now, assume extending the existing `ford` car port.

```python
# In selfdrive/car/ford/values.py
class CAR(Platforms):
    # ... existing platforms
    F150_TRON = "FORD F-150 TRON 2026"
    # ...
    
# ... in FINGERPRINTS dict
CAR.F150_TRON: [
    {
        # Fingerprint based on CAN message signatures
    },
],
```

### 3.2. Car State Parsing (`carstate.py`)

With the car identified, you must parse its state from CAN messages.
1.  Log CAN data while driving the car manually.
2.  Use cabana to find signals for:
    *   `WHEEL_SPEEDS`
    *   `STEER_ANGLE_SENSOR`
    *   `ACC_STATUS` (Cruise control state, set speed)
    *   `GAS_PEDAL`
    *   `BRAKE_PEDAL`
    *   `GEAR_SHIFTER`
    *   Blinker/light status
3.  Define these messages and signals in `opendbc/ford_f150_tron_2026.dbc`.
4.  Update `selfdrive/car/ford/can.py` with the message names and parsing logic.
5.  In `selfdrive/car/ford/carstate.py`, update the `update` method to read these signals and populate the `carState` capnp struct. Verify that all values in `ui` appear correct.

### 3.3. Lateral Control (Steering)

This is critical for the bounty.
1.  **Reverse Engineering:** Drive the car with the stock Lane Keeping Assist active. Log CAN traffic on the ADAS Control CAN bus.
2.  Isolate the message being sent to the EPAS (Electronic Power Assisted Steering) module. It will likely be sent at 50Hz or 100Hz and change rapidly as the car steers.
3.  Analyze this message's structure. You need to identify:
    *   The steering angle or torque request value.
    *   A flag or bit to enable/activate control.
    *   A rolling counter.
    *   A checksum. The checksum algorithm must be reverse-engineered. Check against known Ford CRC8 implementations first.
4.  **Implementation:**
    *   In `selfdrive/car/ford/can.py`, create a `create_lka_command` function that builds this CAN message, including the rolling counter and correctly calculated checksum.
    *   In `selfdrive/car/ford/carcontroller.py`, call this function within the `update` method to send steering commands based on the `actuators` input from `laterald`.
5.  **Tuning:**
    *   Start with conservative steering limits.
    *   Tune the PID or INDI controller gains for the `F150_TRON` platform in `selfdrive/car/ford/interface.py` to achieve smooth, responsive, and stable lane keeping.

### 3.4. Longitudinal Control (Proof-of-Concept)

1.  **Reverse Engineering:** This is complex. Drive the car with stock ACC engaged, creating various scenarios (following a car, car cuts in, etc.). Log traffic on the ADAS Control CAN bus.
2.  Isolate messages sent from the stock ADAS module to the Powertrain and Brake controllers.
3.  Identify signals corresponding to:
    *   Target acceleration or "set-point".
    *   ACC state commands (e.g., `ENABLE`, `CANCEL`, `RESUME`).
    *   Lead vehicle information if it's being passed through.
4.  **Implementation:**
    *   Create packer functions for these ACC commands in `can.py`.
    *   In `carcontroller.py`, implement the logic to send these messages based on the `actuators` and `cruiseState` from `longitudinald`. This may require spoofing other messages to convince the vehicle controllers to accept your commands.
    *   The goal for the bounty is a PoC: demonstrate that openpilot can control speed to follow a lead car and hold a set speed.

### 3.5. Stock Radar Integration

To enable longitudinal control, openpilot needs radar data.
1.  Tap into the CAN bus that carries traffic from the front radar sensor.
2.  Reverse engineer the radar track messages. Identify which messages contain data for lead vehicle distance (`X`), velocity (`V`), and track ID.
3.  Implement a parser in `selfdrive/car/ford/radard_interface.py` to read these messages and populate the `radarState` capnp struct.

---

## 4. Submission and Claiming the Bounty

1.  **Code Quality:** Ensure your code is clean, commented, and follows openpilot's style guidelines.
2.  **Pull Request:** Submit a PR to the `commaai/openpilot` repository. The PR description should detail the work done, link to the bounty issue, and include a video of the port working on the specified vehicle.
3.  **Demonstration:** The video should clearly show:
    *   Stable lane centering in various conditions (straight roads, curves).
    *   (For full bounty) openpilot successfully controlling speed and following a lead vehicle.
    *   A seamless engagement/disengagement experience.
4.  **Hardware:** Include the final harness schematic (e.g., as a PDF or KiCad file) and detailed connection instructions in your PR or a linked document.

Good luck!
# PLC Input and Output List

## 1. Introduction

The PLC Input and Output (I/O) system connects sensors, control devices, and machine actuators to the central controller. It helps coordinate the automated cable specimen preparation process.

## 2. Digital and Sensor Inputs

| Input Device | Function |
|---|---|
| Diameter Sensor | Detects the cable diameter. |
| Encoder | Measures cable feeding length. |
| Clamp Position Sensor | Confirms the clamping position. |
| Cutter Position Sensor | Monitors cutter position. |
| Emergency Stop | Detects emergency stop activation. |
| Door Interlock | Monitors enclosure door status. |
| Vision System | Provides specimen inspection results. |

## 3. Control Outputs

| Output Device | Function |
|---|---|
| Cable Feeding Motor | Controls cable movement. |
| Pneumatic Clamp | Holds the cable during preparation. |
| Straightening Mechanism | Straightens the cable. |
| Cutting Unit | Cuts the cable to the required length. |
| Stripping Unit | Removes cable insulation. |
| Dumbbell Shaping Unit | Prepares dumbbell-shaped specimens when required. |
| Ejector Mechanism | Moves specimens to the appropriate tray. |
| Alarm Indicator | Alerts the operator about faults. |

## 4. PLC Monitoring

The PLC continuously monitors input signals and controls the output devices according to the programmed sequence. It checks sensor feedback before allowing the next operation.

## 5. Safety Requirements

- Emergency stop activation must stop machine operation.
- The enclosure door must be closed before automatic operation.
- Unexpected sensor conditions must generate an alarm.
- Machine restart must be permitted only after the fault is cleared and the system is safely reset.

## 6. HMI Integration

The HMI displays machine status, operating parameters, alarms, specimen counts, and inspection results. Operators can use it to select settings and control the machine.

## 7. Conclusion

The proposed PLC I/O system provides communication between sensors, actuators, and the controller. It supports coordinated machine operation, monitoring, and safety.

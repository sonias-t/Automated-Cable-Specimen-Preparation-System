# PLC Control Logic

## 1. Introduction

The Programmable Logic Controller (PLC) acts as the central control unit of the Automated Cable Specimen Preparation System. It coordinates the different machine operations and ensures that specimen preparation follows the selected test standard.

## 2. PLC Configuration

- PLC: Siemens S7-1200
- Programming Environment: TIA Portal
- Operator Interface: WinCC HMI
- Control Method: Automatic sequence control

## 3. Input Signals

The PLC receives signals from the following devices:

- Diameter sensor – detects cable diameter.
- Encoder – measures cable feeding length.
- Clamp position sensor – confirms clamping.
- Cutter position sensor – monitors cutter position.
- Vision system – checks specimen dimensions.
- Emergency stop – detects emergency conditions.
- Door interlock – checks enclosure safety.

## 4. Output Signals

The PLC controls the following devices:

- Cable feeding motor.
- Pneumatic clamping mechanism.
- Straightening mechanism.
- Cutting and stripping units.
- Dumbbell specimen shaping unit.
- Specimen sorting and ejector mechanism.
- Alarm indicators.

## 5. Operating Sequence

1. **System Initialization:** The PLC checks the machine status and sensor signals.
2. **Standard Selection:** The operator selects the required test standard through the HMI.
3. **Cable Feeding:** The feeding motor moves the cable into the preparation unit.
4. **Diameter Detection:** The sensor measures the cable diameter.
5. **Clamping:** The pneumatic mechanism holds the cable securely.
6. **Straightening:** The cable passes through the straightening rollers.
7. **Cutting and Stripping:** The system performs cutting and insulation stripping according to the selected parameters.
8. **Specimen Shaping:** The dumbbell shaping unit prepares the required specimen when applicable.
9. **Dimension Verification:** The vision or laser measurement system checks the specimen dimensions.
10. **Sorting:** The PLC directs accepted specimens to the PASS tray and rejected specimens to the FAIL tray.
11. **Data Recording:** The system records the batch details and inspection results.

## 6. Safety Interlocks

- The machine must not start when the emergency stop is active.
- The enclosure door must be closed before automatic operation.
- The system must stop if an unsafe condition is detected.
- Actuators must remain disabled during an emergency condition.
- Restart must require the safety condition to be cleared and a deliberate reset.

## 7. Fault Handling

The PLC monitors sensor feedback and machine conditions. If a sensor failure, incorrect position, or abnormal operation is detected, the system should stop the affected operation and display an alarm on the HMI.

## 8. HMI Monitoring

The HMI provides:

- Start, Stop, and Reset controls.
- Standard and parameter selection.
- Machine operating status.
- Alarm and fault messages.
- Specimen count.
- PASS and FAIL results.
- Batch and inspection records.

## 9. Conclusion

The proposed PLC control logic coordinates cable feeding, preparation, inspection, and sorting. It supports consistent operation, safety monitoring, and traceability throughout the specimen preparation process.

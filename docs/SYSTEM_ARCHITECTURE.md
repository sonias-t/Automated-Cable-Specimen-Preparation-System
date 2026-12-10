# System Architecture

## Overview

The Automated Cable Specimen Preparation System follows a PLC-based control architecture. The HMI is used for operator interaction, while the PLC controls the machine modules and processes sensor feedback.

## Main Architecture Components

### 1. HMI – Operator Interface
- Select IS standard and test type.
- Enter cable diameter, cut length, and strip length.
- Start, stop, and reset operations.
- Display alarms and production count.
- Store and view process data.

### 2. PLC – Central Control
- Controls all machine modules.
- Executes standard-based sequence logic.
- Processes sensor signals.
- Handles fault detection and safety interlocks.
- Controls motors, cylinders, and other actuators.

### 3. Cable Feeding and Straightening
- Cable reel loading.
- Automatic feeding with controlled tension.
- Pneumatic or servo clamping.
- Multi-roller straightening mechanism.

### 4. Cutting and Specimen Preparation
- Diameter-based automatic cutting.
- Automatic stripping.
- Specimen shaping according to the selected standard.

### 5. Dimension Verification
- Uses sensors or a vision system.
- Measures specimen dimensions.
- Checks measurements against tolerance limits.

### 6. Sorting and Data Logging
- Separates PASS and FAIL specimens.
- Collects accepted specimens in a designated tray.
- Diverts failed specimens to a reject bin.
- Records production and verification data.

## Overall Process Flow

HMI Selection → Recipe Lookup → Cable Feeding → Clamping → Straightening → Diameter Sensing → Cutting and Stripping → Specimen Shaping → Dimension Verification → PASS/FAIL Sorting.

## Safety Architecture

The system includes an enclosure, door interlock, light curtain, safety relays, and emergency stop. These safety components monitor the machine and stop actuator operation when a fault is detected.

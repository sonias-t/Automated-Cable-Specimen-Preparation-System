# Process Workflow

## Automated Cable Specimen Preparation System

The proposed system follows a PLC-controlled sequence to prepare cable specimens.

### Step 1: Standard and Test Selection
The operator selects the required IS standard, cable type, and test type through the HMI.

### Step 2: Recipe Selection
The PLC loads the corresponding preparation parameters, such as cut length, cut type, and strip depth.

### Step 3: Cable Feeding
The motor-driven rollers feed the cable from the reel with controlled tension.

### Step 4: Clamping
The pneumatic clamp holds the cable securely in position.

### Step 5: Straightening
A multi-roller mechanism removes cable bends to improve alignment.

### Step 6: Diameter Measurement
The laser diameter sensor measures the cable diameter and provides continuous feedback to the PLC.

### Step 7: Cutting and Stripping
The cutting module performs the required cutting and stripping operations using controlled blade movement.

### Step 8: Specimen Shaping
For applicable tensile and elongation tests, the dumbbell module prepares the specimen using a standard die.

### Step 9: Dimension Verification
A vision or laser-based system measures specimen dimensions and checks them against the selected tolerance limits.

### Step 10: PASS/FAIL Sorting
Accepted specimens are collected in the PASS tray, while failed specimens are diverted to the reject bin.

### Step 11: Data Logging
The system records batch number, timestamp, standard used, measured dimensions, and PASS/FAIL status.

## Overall Workflow

HMI Selection → Recipe Lookup → Cable Feeding → Clamping → Straightening → Diameter Sensing → Cutting and Stripping → Specimen Shaping → Dimension Verification → PASS/FAIL Sorting → Data Logging.

# SWYNEX VLSI DESIGN INTERNSHIP
## TASK 02 – WRITE VERILOG

### 1. Project Overview
Implementation of a small synthesizable digital controller using Verilog HDL.

### 2. Objective
To implement and validate combinational logic using reset, enable, input_a and input_b.

### 3. Input Data
Original input: practice-data.csv

Number of records: 16

Fields:
- case_id
- reset
- enable
- input_a
- input_b
- expected_output

All supplied records are fictional practice data.

### 4. Design Implementation

Module name: digital_controller

Boolean expression:

output_y = (~reset) & enable & input_a & input_b

The design uses a continuous assignment statement.

### 5. Tools Used
- EDA Playground
- Icarus Verilog
- Verilog HDL
- Windows Notepad

### 6. Testing
The design was tested using:
- Normal input
- Missing or unknown input
- Constraint violation
- 16 supplied practice records

### 7. Assumptions
- Hardware inputs are one bit wide.
- Valid binary inputs are 0 and 1.
- Reset is active high.
- Unknown inputs are not silently replaced.
- Invalid values are rejected before simulation.

### 8. Validation Evidence
Evidence files are stored in the evidence folder.
Validation records are stored in the validation folder.

### 9. Limitations
This project implements a small combinational logic module. It is not a complete sequential controller or physical chip implementation.

### 10. Conclusion
The project demonstrates Verilog design implementation, simulation and validation using fictional practice data.

Final acceptance is subject to Swynex review.
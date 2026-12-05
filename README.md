## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |GOKUL K | **Reg. No.:**| 26017366|
|---|---|---|---|
| **Date:** |4-12-2026 | **Batch / Section:** |26ODJ084 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="380" height="412" alt="image" src="https://github.com/user-attachments/assets/f1f923ca-4121-46f4-924c-fe2d313d50d6" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="651" height="728" alt="image" src="https://github.com/user-attachments/assets/1965cdd8-3dde-415d-88f5-6e8bd7436283" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="533" height="395" alt="image" src="https://github.com/user-attachments/assets/107714f8-dcbe-459c-93ee-2ad62f5f1eab" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1912" height="1065" alt="Screenshot 2026-10-08 154946" src="https://github.com/user-attachments/assets/a50179df-d4c6-4c9b-b84a-69cbd56e3e60" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="882" height="137" alt="image" src="https://github.com/user-attachments/assets/63cff8dc-6d80-4503-8f89-03744ba04fe6" />


### B. KCL – Current measurements
<img width="900" height="547" alt="image" src="https://github.com/user-attachments/assets/8a021106-d1a6-4a03-aeb6-9f488c4daf30" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="445" height="726" alt="image" src="https://github.com/user-attachments/assets/7148fbb1-1111-43fc-9e40-30ebde5b2534" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="441" height="737" alt="image" src="https://github.com/user-attachments/assets/946ce10b-707c-48de-b83b-ed3acb6d45d5" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.

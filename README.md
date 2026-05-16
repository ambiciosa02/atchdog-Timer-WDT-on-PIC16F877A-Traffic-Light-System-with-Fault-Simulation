# Watchdog Timer (WDT) on PIC16F877A – Traffic Light System with Fault Simulation

## 🎯 1. TP Objective

The objective of this practical work is to introduce students to the **Watchdog Timer (WDT)** of the **PIC16F877A** microcontroller using the **mikroC** environment and **Proteus** simulation.

### Key Learning Goals:
- ✅ Understand the role of the Watchdog Timer in monitoring embedded system integrity
- ✅ Correctly configure the WDT on the PIC16F877A
- ✅ Build a simple **traffic light system** running in an infinite loop
- ✅ Simulate a **software fault** causing a deliberate program freeze
- ✅ Verify that the WDT automatically restores system operation by resetting the microcontroller

---

## 🚦 2. Project Structure

The project is divided into three main parts:

### 🔷 Part A – Traffic Light System with WDT

**Objective:** Create a functional traffic light system that works normally with WDT enabled.

**Traffic Light Sequence:**
RED → YELLOW → GREEN → YELLOW → RED ...

**Timing (Example used in this TP):**
- Red light: 2 seconds
- Yellow light: 1 second
- Green light: 2 seconds

**Tasks:**
1. Build the circuit in Proteus (PIC16F877A + 3 LEDs + resistors)
2. Write the program to control the traffic light sequence
3. Enable the Watchdog Timer in the microcontroller configuration
4. Choose a WDT setting compatible with normal system operation
5. Organize the program to regularly reset the WDT (CLRWDT) during normal operation
6. Verify by simulation that the cycle repeats indefinitely without unexpected resets


<img width="446" height="330" alt="image" src="https://github.com/user-attachments/assets/b4d6fdf7-56b1-4fe5-846c-7bb3284bc157" />
<br>
<br>
<img width="385" height="205" alt="image" src="https://github.com/user-attachments/assets/762d9d17-3609-4618-a202-6736b5530cc3" />
<br>

<img width="277" height="200" alt="image" src="https://github.com/user-attachments/assets/43d0eb07-90bc-4f79-8a85-c2dea4fd0be3" />

<br>
<img width="275" height="199" alt="image" src="https://github.com/user-attachments/assets/6bb68076-8214-469f-8d29-5ca359896bc4" />

### 🔷 Part B – Software Fault Simulation & WDT Action

**Objective:** Demonstrate the usefulness of the Watchdog Timer when a software fault occurs.

**Fault Simulation:**
- A push button is added to the system
- When pressed, the program enters a **deliberate infinite loop** (simulating a software crash)
- In this state:
  - The traffic light sequence stops
  - The program no longer resets the WDT (CLRWDT is not executed)
  - After the WDT timeout period, the WDT forces a **microcontroller reset**
  - After reset, the system returns to normal operation from the initial state

**Key Question Answered:**
> Why does the reset occur when the button is pressed?
> - The infinite loop contains no CLRWDT instruction
> - The WDT is no longer cleared and continues counting
> - When the WDT reaches its timeout (2.3 seconds), it forces a hardware reset

**Reliability Improvement with WDT:**
- Automatic recovery without human intervention
- Prevents the system from remaining indefinitely in a dangerous or non-functional state
- Critical for safety applications (e.g., traffic lights stuck on one color)

<img width="448" height="352" alt="image" src="https://github.com/user-attachments/assets/cb7fa718-1fd9-475b-9c02-1139aa835aac" />

<br>

<img width="322" height="200" alt="image" src="https://github.com/user-attachments/assets/9ad30c60-8192-4eb9-ab6d-582e93b6490a" />
<br>

<img width="332" height="226" alt="image" src="https://github.com/user-attachments/assets/a7aefa24-3ac1-4758-9c6b-fcdd0d373624" />


### 🔷 Part C – Comparative Verification (With vs Without WDT)

**Objective:** Compare system behavior with and without the Watchdog Timer.

**Steps:**
1. Keep the same program from Part B
2. Remove the CLRWDT instruction from the code
3. Disable the Watchdog Timer in the microcontroller configuration
4. Recompile to generate a new .hex file
5. Load the new .hex file in Proteus
6. Verify that during normal operation, the traffic light sequence still works
7. Press the button to trigger the deliberate software freeze
8. Observe that **without WDT, the system remains permanently frozen** and does not restart automatically
9. Compare this behavior with Part B (WDT enabled → automatic recovery)

<img width="328" height="304" alt="image" src="https://github.com/user-attachments/assets/9f4de8bc-c066-4318-afaa-7b4ef3ad1067" />
<br>
<img width="328" height="212" alt="image" src="https://github.com/user-attachments/assets/13a0b2a9-9662-4a13-be82-d9927889e466" />
<br>
**Conclusion:** The WDT is essential for fault-tolerant, reliable embedded systems.

---

## 📐 3. Watchdog Timer Configuration & Calculations

### WDT Parameters (PIC16F877A)

| Parameter | Value |
|-----------|-------|
| WDT base timeout | ~18 ms |
| Prescaler options | 1:1 to 1:128 |
| Max WDT timeout (1:128) | ~2.3 seconds |

### WDT Setting Choice

| Factor | Value |
|--------|-------|
| Longest delay in traffic cycle | 2 seconds (red light) |
| Chosen prescaler | 1:128 |
| Resulting WDT timeout | ≈ 2.3 seconds |
| Condition met? | ✅ 2.3s > 2s (no unexpected reset in normal mode) |

### WDT Reset Strategy
The CLRWDT instruction is placed **before or after each delay function** to ensure the Watchdog counter is reset at every step of the traffic light cycle.

---

## 🧰 4. Components Used

| Component | Reference / Details |
|-----------|---------------------|
| Microcontroller | PIC16F877A |
| IDE | mikroC Pro for PIC |
| Simulator | Proteus ISIS |
| LEDs | Red, Yellow, Green |
| Push button | Normally open (for fault simulation) |
| Resistors | 220Ω (for LEDs), 10kΩ (pull-up/down) |
| Clock frequency | 20 MHz |
| Watchdog Timer | Enabled with prescaler 1:128 |

---

## 📊 5. Key Registers and Instructions

| Register / Instruction | Purpose |
|------------------------|---------|
| WDTE (Configuration bit) | Enables/disables Watchdog Timer |
| WDTPS (Configuration bit) | Sets WDT prescaler value |
| OPTION_REG | Controls prescaler assignment |
| CLRWDT | Clears Watchdog Timer counter (resets WDT) |
| SLEEP | Puts microcontroller to sleep mode |

---

## 🖥️ 6. Simulation Results

| Part | Configuration | Button Pressed? | System Behavior | Status |
|------|---------------|-----------------|-----------------|--------|
| A | WDT ON + CLRWDT | No | Traffic light cycles normally | ✅ Success |
| B | WDT ON + CLRWDT | Yes | WDT resets PIC after 2.3s → auto-recovery | ✅ Success |
| C | WDT OFF or no CLRWDT | Yes | System frozen permanently | ✅ Expected |
| Comparison | – | – | WDT enables fault tolerance | ✅ Demonstrated |

---

## 📊 7. Comparison: With WDT vs Without WDT

| Scenario | With WDT (+ CLRWDT) | Without WDT (or no CLRWDT) |
|----------|---------------------|-----------------------------|
| Normal operation | ✅ Works fine | ✅ Works fine |
| Software freeze (infinite loop) | 🔄 Auto-reset after ~2.3s | ❌ Permanently frozen |
| Manual intervention needed | ❌ No | ✅ Yes (must press reset) |
| Safety critical systems | ✅ Recommended | ❌ Not recommended |
| Recovery time | ~2.3 seconds | Never recovers |

---

## 🚀 8. How to Run the Project

### 📍 In mikroC:
1. Open the project file (.mcppi)
2. Verify configuration: Device PIC16F877A, Clock 20 MHz
3. Enable WDTE (Watchdog Timer Enabled)
4. Set WDTPS to 1:128 (or appropriate prescaler)
5. Compile (F9) to generate the .hex file

### 📍 In Proteus:
1. Open the circuit schematic (.pdsprj)
2. Double-click the PIC16F877A component
3. Browse and load the generated .hex file
4. Click Play ▶️ to start simulation
5. Press the button to simulate software fault
6. Observe WDT reset and system recovery


## 🙏 12. Acknowledgments

Special thanks to **Pr. Abdelilah ET-TALEBY** for supervision and guidance.

---

## ⚖️ 13. License

📚 This project is for **educational purposes only**.

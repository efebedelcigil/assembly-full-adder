# 4-Bit Full Adder Using ATmega16

![Full adder at gate level and the 4-bit ripple-carry chain](images/full_adder_gates.png)

This project implements a **4-bit Full Adder** using the **ATmega16 microcontroller**. It computes the sum and carry-out for two 4-bit binary inputs along with a carry-in signal. The results are displayed using LEDs connected to the microcontroller. The circuit was built and tested in **Proteus simulation only**; it was not built on hardware.

---

## ✨ Features
- **4-bit Binary Addition**:
  - Adds two 4-bit numbers (A and B) with a carry-in (Cin).
  - Outputs the Sum and Carry-out (Cout) on LEDs.
- **Input Handling**:
  - Reads A from PINA (PA0–PA3), B from PINB (PB0–PB3) and Cin from bit 5 of PINB (PB5).
- **Assembly Language Implementation**:
  - 30 instructions (60 bytes of flash), a simple polling loop with no interrupts or timers.

---

## 📋 Table of Contents
1. [Overview](#overview)
2. [Requirements](#requirements)
3. [Setup Instructions](#setup-instructions)
4. [How It Works](#how-it-works)
5. [Project Diagrams](#project-diagrams)
6. [References](#references)
7. [License](#license)

---

## 🛠️ Requirements

### Hardware (simulated in Proteus; for a physical build you would need):
- **ATmega16 Microcontroller** //1MHz clock used here
- LEDs (5) with 330 Ω resistors
- Push buttons (for binary inputs)
- Breadboard and jumper wires
- 5V Power Supply

### Software:
- [AVR Studio](https://www.microchip.com/mplab/avr-support/atmel-studio-7) (for compiling the code)
- [Proteus](https://www.labcenter.com/) (for circuit simulation)

---

## 🚀 Setup Instructions

1. **Assemble the Circuit**:
   - Connect A to **PA0–PA3**, B to **PB0–PB3** and Cin to **PB5**.
   - Connect the LEDs to **PC0–PC4**: PC0–PC3 show the sum, PC4 the carry-out.
   - Use pull-down resistors with input buttons for stable signals.

2. **Load the Assembly Code**:
   - Open `main.asm` in AVR Studio.
   - Compile the file to generate the `.hex` file.

3. **Program the Microcontroller** (optional, for a hardware build):
   - Use a suitable programmer (e.g., USBasp) to flash the `.hex` file to the ATmega16.

4. **Run the Simulation**:
   - Simulate the circuit using Proteus to validate functionality.
   - Test the hardware circuit with various input combinations.

---

## ⚙️ How It Works

1. **Initialization**:
   - PORTA and PORTB are configured as inputs (DDRA = DDRB = 0, internal pull-ups off).
   - Output port (PORTC) is configured to drive LEDs.

2. **Input Handling**:
   - Binary values for A and B are read from PINA and PINB.
   - Cin is taken from bit 5 of PINB (PB5) with the `SBRC` and `SBRS` instructions.

3. **Calculation**:
   - A, B, and Cin are added using the `ADD` instruction.
   - The carry-out is bit 4 of the sum (the largest result is 15 + 15 + 1 = 31); it is checked with `AND 0x10`.

4. **Output Display**:
   - The sum is written to PORTC: PC0–PC3 show the sum and PC4 the carry-out.

5. **Known limitation**:
   - A and B are not masked to 4 bits (no `ANDI 0x0F`), so PB5 (Cin) is also added into B and lights PC5. The result on PC0–PC4 is still correct. The `CARRY` register is computed but not used, since PC4 already shows the carry.

---

## 📊 Project Diagrams

### Circuit Diagram
   - Example: A = 6 , B = 4, Cin = 1 (in decimal) || Sum = 11, Cout = 0 (in decimal)
  
![Circuit Diagram](images/circuit_diagram.png)

### Flowchart
![Flowchart](images/flowchart.jpg)

### Pinout
See the pin configuration on page 2 of the [ATmega16 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/doc2466.pdf). The LEDs read left to right as D1 = Cout (PC4), D2 to D5 = S3 to S0 (PC3 to PC0).

---

## 🔗 References
- [ATmega16 Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/doc2466.pdf)
- [AVR Assembly Language Tutorial](https://www.avr-asm-tutorial.net/avr_en/)
- [Proteus Circuit Simulation Tool](https://www.labcenter.com/) //version 8.10 used in this project.


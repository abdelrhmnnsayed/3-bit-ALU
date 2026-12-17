# 3-Bit Arithmetic Logic Unit (ALU)

A hardware implementation of a 3-bit Arithmetic Logic Unit (ALU), developed as part of the **CMPS118 Logic Design** project.

The ALU accepts two signed inputs, **A** and **B**, and performs arithmetic operations using a digital logic circuit built from individual ICs and physical components.

## Operations

| Operation | Output width | Description |
|---|---:|---|
| Addition | 4 bits | Signed result |
| Subtraction | 4 bits | Signed result |
| Multiplication | 5 bits | Signed result |
| Remainder (`A % B`) | 3 bits | Signed remainder; divide-by-zero flag is asserted when `B = 0` |

The stated output widths include the sign bit as described in the project specification.

## Output Flags

- **Sign Flag (SF):** Indicates that the result is negative.
- **Zero Flag (ZF):** Indicates that the result is zero.
- **Divide-by-Zero Flag (DZF):** Asserted during the remainder operation when `B = 0`.

## Hardware Output

- The computed result is shown on a **7-segment display**.
- Status flags are shown using **LEDs**.
- Inputs and operation selection are controlled manually using **DIP switches**.

## Physical Implementation

The circuit was assembled and tested using:
- Breadboards
- Digital logic ICs
- DIP switches
- LEDs
- 7-segment display
- Jumper wires

The project was built from the ground up, involving hands-on circuit assembly, wiring, and testing.

## Logisim Circuit Files

The editable Logisim circuit files are available in the [`schematics/` folder](schematics/):

- [Full Integrated Circuit](schematics/ALU%20-%20Full%20Integrated%20Circuit.circ)
- [Addition and Subtraction](schematics/ADD%26SUB.circ)
- [Multiplication](schematics/Multipliction.circ)
- [Remainder](schematics/Remainder.circ)

Open these `.circ` files with Logisim Evolution or a compatible Logisim version.

## Project Photos

### Physical Hardware

![Physical hardware implementation](images/Hardware.jpg)

### Logic Circuit Simulation

![Logic circuit in Logisim](images/Circuit-on-LOGISIM.jpg)

### Integrated Circuit Details

![Integrated circuit details](images/Integrated-Circuit-Details.jpg)

## Course

**CMPS118 — Logic Design**

This project demonstrates digital logic design, arithmetic circuit implementation, status-flag handling, and integration of hardware inputs and visual outputs.

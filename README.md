# 8086 Memory and Register Visualizer

An educational hardware-software project designed to demonstrate the internal memory organisation and register operations of the Intel 8086 microprocessor through a visual hardware interface.

**Project Status:** Under Development 🚧

## 1. Introduction

The 8086 Memory and Register Visualizer aims to provide an interactive way to understand how the Intel 8086 microprocessor handles memory segments, registers and instruction execution.

Instead of learning these concepts only through theoretical diagrams, this project proposes a physical LED-based interface that helps learners visualise changes within the microprocessor.

The system is being developed using an ESP32-C3 microcontroller, 74HC595 shift registers and a custom-designed PCB.

## 2. Problem Statement

Understanding memory segmentation, registers and instruction execution in the 8086 microprocessor can be challenging for beginners.

Traditional learning methods often rely on theoretical explanations and static diagrams, making it difficult to visualise how information is organised and updated during execution.

This project aims to address this challenge through an interactive hardware-based learning platform.

## 3. Project Objectives

- Visualise the four 8086 memory segments: CS, DS, SS and ES.
- Demonstrate register and memory-related operations.
- Provide an interactive learning experience through LED indicators.
- Explore communication between laptop software and embedded hardware.
- Develop a practical educational tool for microprocessor concepts.

## 4. Proposed System

The proposed system consists of two main parts:

**Hardware:**
- ESP32-C3-DevKitM-1 microcontroller.
- 74HC595 shift registers for digital output expansion.
- LED indicators for visual representation.
- Supporting resistors and capacitors.
- Custom PCB designed using KiCad.

**Software:**
- A laptop-based interface for interacting with the system.
- Logic for processing user inputs and representing 8086-related information.
- Communication between the laptop and ESP32-C3.

The planned system will support two interaction methods:
1. Address selection through the laptop.
2. Input through physical buttons on the device.

## 5. Hardware Design

The initial circuit schematic has been developed using KiCad.

The current schematic includes:

| Component | Quantity |
|---|---:|
| ESP32-C3-DevKitM-1 | 1 |
| 74HC595 Shift Register | 4 |
| LEDs | 32 |
| Resistors | 32 |
| 100 nF Capacitors | 4 |

The four shift registers provide 32 digital output channels for the planned LED-based visualisation.

## 6. Current Development Progress

### Completed / Developed
- Project concept and objectives defined.
- System architecture and interaction approach planned.
- ESP32-C3 selected as the main controller.
- Initial KiCad hardware schematic developed.
- Four 74HC595 shift registers included in the circuit design.
- Initial circuit connections and LED output sections designed.

### In Progress
- Schematic verification and refinement.
- PCB layout development.
- Hardware-software architecture.

### Planned
- Complete PCB design and fabrication.
- Hardware assembly and testing.
- ESP32-C3 firmware development.
- Laptop interface development.
- Implementation of 8086 visualisation features.
- System integration and validation.

## 7. Circuit Design

The initial hardware schematic is available in the `images/progress/` directory.

Further schematic and PCB design updates will be documented as development progresses.

## 8. Technologies Used

- ESP32-C3
- KiCad
- 74HC595 Shift Register
- Embedded C / C++
- Electronics and PCB Design

## 9. Future Improvements

- Implement interactive memory visualisation.
- Display register and segment-related information.
- Develop laptop-to-device communication.
- Add physical input controls.
- Test and improve the complete system.

## 10. Project Status

This project is currently under active development. The initial hardware schematic is available, while PCB implementation, firmware development and system integration are planned for future stages.

More updates, design screenshots and implementation details will be added as the project progresses.

---

**Developed by:** Poojitha B.  
**Project Type:** Embedded Systems | Microprocessor Education | Hardware-Software Integration

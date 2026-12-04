## 6gend-dbg-db-1

USB-to-UART Debug Daughter Board for the END Platform  
Part of the **AMBIENT-6G Energy Neutral Device (END) Platform**:  
https://github.com/AMBIENT-6G/END-Platform

### Overview

The **6gend-dbg-db-1** is a USB-to-UART debug daughter board for the END Platform based on the **WCH CH340C** USB serial converter. The board provides a simple and reliable interface between a host computer and a target motherboard, enabling serial communication, debugging, firmware development, and system monitoring through a standard USB connection.

A **USB Type-C** connector provides connectivity to the host system and allows both communication and power delivery. The board includes an **STLQ015M33R** low-dropout regulator (LDO) that can generate a regulated 3.3 V supply from the USB bus voltage, allowing the motherboard to be powered directly from the USB connection during development and testing.

For improved robustness, the USB data lines are protected against electrostatic discharge (ESD) by a **USBLC6-2SC6** protection device.

### Features

- **CH340C** USB-to-UART bridge
- USB Type-C connector
- USB 2.0 Full-Speed communication
- UART interface for motherboard communication
- Integrated **STLQ015M33R** 3.3 V low-power LDO
- Optional motherboard power supply from USB
- **USBLC6-2SC6** ESD protection for USB data lines
- Dedicated UART transmit and receive signals
- Test points for debugging and measurements
- Compact daughter board form factor
- END Platform compatible connector interface
- Simple plug-and-play operation

### Board Image

![Picture of the PCB design in KiCAD](6gend-dbg-db-1.png)

### Purpose

The primary purpose of this board is to support:

- Embedded firmware development
- UART-based system debugging
- Serial console access
- Bootloader communication
- System bring-up and validation
- Hardware debugging
- Manufacturing testing
- Laboratory characterization
- Field diagnostics

Typical use cases include:

- Monitoring debug output from a microcontroller
- Sending commands from a PC terminal application
- Firmware flashing through a UART bootloader
- Automated test and validation setups
- Communication with prototype END Platform motherboards

### Hardware Architecture

#### CH340C USB-to-UART Bridge

The board is built around the **WCH CH340C**, a widely used USB-to-UART converter.

The CH340C translates USB communications from the host computer into standard UART transmit and receive signals that can be connected directly to the target motherboard.

### Connector Pinout

The board interfaces to the END Platform motherboard through a 12-pin connector.

| Pin | Function |
|------|----------|
| 1 | NC |
| 2 | TxD |
| 3 | RxD |
| 4 | NC |
| 5 | VCC |
| 6 | GND |
| 7 | NC |
| 8 | NC |
| 9 | NC |
| 10 | NC |
| 11 | GND |
| 12 | VBAT |

### MCU Interface

Communication with the host computer is performed through a UART interface.

Required signals:

- TXD
- RXD
- GND

The connected microcontroller can use the interface to:

- Output debug messages
- Receive configuration commands
- Access serial consoles
- Support firmware updates
- Exchange data with development tools

### Power Configuration

The motherboard can optionally be supplied from the USB connection through the onboard 3.3 V regulator.

Available supply sources:

- External motherboard supply
- USB-powered 3.3 V supply through the STLQ015M33R

A dedicated supply header allows selection and monitoring of the development power source.

### Design Status

**Status: Under Debug**

The hardware has been:

- Designed
- Manufactured
- Assembled

Current activities:

- Hardware validation
- Signal integrity verification
- Driver compatibility testing
- System integration testing

The board is operational but still undergoing verification and debugging.

### License

#### CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0)

This project is released under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal**.

You may:

- Study the design
- Modify the design
- Manufacture the design
- Distribute the design

provided that derivative hardware designs remain available under the same license.

A copy of the license can be obtained from:

https://cern-ohl.web.cern.ch/

### Citation

If you use this design in academic work, please cite:

6gend-dbg-db-1: USB-to-UART Debug Daughter Board for the END Platform,  
DRAMCO Research Group, KU Leuven.

### Contact

**DRAMCO Research Group**  
KU Leuven – Ghent Campus  
Gebroeders De Smetstraat 1  
9000 Ghent  
Belgium

END Platform Repository:  
https://github.com/AMBIENT-6G/END-Platform

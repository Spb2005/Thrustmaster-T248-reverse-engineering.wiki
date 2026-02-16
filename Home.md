# T248 Reverse Engineering – Wiki

This Wiki documents the reverse engineering of the Thrustmaster T248 steering wheel
and the development of a fully functional wheel emulator for custom steering wheels.

The objective is to understand the hardware architecture, communication protocol,
and firmware behavior well enough to electronically emulate the original wheel
on a stock T248 wheelbase.

---

# Project Status (December 2025)

Current state of the research:

- UART communication protocol largely decoded
- Startup and keep-alive mechanism fully understood
- Button and encoder transmission working reliably
- RP2040-based wheel emulator (V2.0) fully operational
- Custom wheels confirmed working on stock wheelbase
- Display data decoding still incomplete
- Firmware update mechanism partially understood

---

# System Architecture (High-Level)

The T248 system consists of:

- Wheelbase (main MCU + motor control)
- Steering wheel (secondary MCU + inputs + display)
- UART communication link between wheel and base
- Firmware update mechanism via PC software

The emulator replaces the original steering wheel electronics
while preserving electrical and protocol compatibility.

---

# Wiki Structure

## [1. Project Overview](https://github.com/Spb2005/Thrustmaster-T248-reverse-engineering/wiki/1.-Project-Overview)
System architecture, communication concept, and design philosophy.

## [2. Hardware Analysis](https://github.com/Spb2005/Thrustmaster-T248-reverse-engineering/wiki/2.--Hardware-Analysis)
Physical and electrical reverse engineering:
- Wheel disassembly  
- PCB analysis  
- Wheel connector pinout  
- Encoders  
- Display module  
- Pedal set  
- Wheelbase internals  

## [3. Communication Protocol](https://github.com/Spb2005/Thrustmaster-T248-reverse-engineering/wiki/3.-Communication-Protocol)
Complete UART protocol documentation:
- UART configuration  
- Startup sequence  
- Normal operation  
  - Keep-alive frames  
  - Button frames (B0 / B1)  
  - General data frames (F3)  
  - Display data frames  
- Shutdown sequence  

## [4. Wheel Emulator](https://github.com/Spb2005/Thrustmaster-T248-reverse-engineering/wiki/4.-Wheel-Emulator)
Implementation details:
- Emulator architecture  
- Development history (V1.x evolution)  
- V2.0 stable implementation  
- DIY schematic  

## [5. Firmware Analysis](https://github.com/Spb2005/Thrustmaster-T248-reverse-engineering/wiki/5.-Firmware-Analysis)
Low-level firmware investigation:
- SWD debug interface  
- Firmware structure  
- Firmware update mechanism  

## [6. Research Status](https://github.com/Spb2005/Thrustmaster-T248-reverse-engineering/wiki/6.-Research-Status)
- Resolved questions  
- Open questions  
- Future work roadmap  

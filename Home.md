# Thrustmaster T248 Reverse Engineering

This project documents the reverse engineering of the Thrustmaster T248 steering wheel  
and the development of a working wheel emulator for custom steering wheels.

The goal is to allow fully custom-built steering wheels  
to operate with a stock T248 wheelbase.

---

## Current Status (December 2025)

- Communication protocol largely understood  
- Fully working wheel emulator (RP2040-based)  
- Custom wheels operate reliably on stock hardware  
- Display data decoding still incomplete  

---

## Wiki Structure

### 1. Project Overview
General architecture and system explanation.

### 2. Hardware Analysis
- Wheel disassembly  
- PCB reverse engineering  
- Pin mapping  
- Encoders  
- Screen  
- Wheel connector  
- Pedal interface  

### 3. Communication Protocol
- UART configuration  
- Keep-alive frames  
- Button frames (B0 / B1)  
- General data frames (F3)  
- Encoder data decoding  
- Startup sequence  
- Shutdown sequence  
- Screen data frames  

### 4. Wheel Emulator
- Emulator architecture  
- Development history (V1.x)  
- V2.0 stable version  
- Hardware setup  
- Known limitations  

### 5. Firmware Analysis
- SWD investigation  
- STM32 pin conflicts  
- Firmware update mechanism    

### 6. Research Status
- Resolved questions  
- Open questions  
- Future work  

---

## Repository

The repository contains:

- Emulator source code  
- PCB documentation  
- Logic analyzer captures    
- Encoder analysis files  
- Firmware notes  

---

This Wiki contains the full technical documentation.
The README only contains a high-level overview and emulator usage information.

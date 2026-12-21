# 🔐 SecureEntry OTP – GSM-Based Two-Step Time-Limited Door Access System

## 📌 Table of Contents

- Project Overview
- Objectives
- Block Diagram
- System Architecture
- Hardware Requirements
- Software Requirements
- Working Principle
- Features
- Repository Structure
- Applications
- Future Enhancements
- Author

## 📖 Project Overview

**SecureEntry OTP** is a GSM-based two-step authentication door access control system designed to provide secure and time-limited access to authorized users.

The system uses GSM communication to send a One-Time Password (OTP) to the registered mobile number. The user must enter the received OTP through a keypad to gain access to the door.

The OTP is valid only for a limited period, providing an additional layer of security.

The system integrates an LPC2148 ARM7 microcontroller, GSM module, LCD display, keypad, Real-Time Clock (RTC), EEPROM, and door control mechanism to provide reliable and controlled access.

## 🎯 Objectives

- To develop a secure door access control system using Embedded C.
- To implement two-step authentication for door security.
- To generate and verify One-Time Passwords (OTP).
- To send OTP messages through GSM communication.
- To provide time-limited OTP validation using RTC.
- To prevent unauthorized access through OTP verification.
- To improve security and reliability in door access systems.


## 🏗️ Block Diagram


![GSM Based Two-Step Time-Limited Door Access System](https://github.com/Kunku03/GSM-Based-Two-Step-Time-Limited-Door-Access-System/blob/main/Screenshot_20261221_141937.jpg)
## ⚙️ System Architecture

The system consists of the following components:

**1. LPC2148 ARM7 Microcontroller**
- Acts as the main controller of the system.
- Processes user inputs and manages authentication.
- Controls LCD, GSM, EEPROM, and door motor.

**2. 4×4 Matrix Keypad**
- Used to enter passwords and OTPs.
- Allows users to select menu options.
- Supports Enter, Clear, and Backspace operations.

**3. External Interrupt Switch (EINT1)**
- Connected to the EINT1 pin of the LPC2148.
- Generates an external interrupt when pressed.
- Triggers the assigned system operation.

**4. RTC (Real-Time Clock)**
- Maintains the current date and time.
- Provides accurate time information.
- Supports time-based OTP validation.

**5. LCD Display**
- Displays system messages and instructions.
- Shows authentication status.
- Displays door opening and closing status.

**6. GSM Module (A7662)**
- Provides wireless communication.
- Communicates with the microcontroller through UART.
- Supports sending and receiving messages.

**7. EEPROM (AT25LC512)**
- Stores important system data permanently.
- Retains stored data even when power is OFF.
- Communicates with the microcontroller using SPI.

**8. L293D Motor Driver**
- Acts as an interface between the microcontroller and DC motor.
- Controls the direction of motor rotation.
- Receives control signals from the LPC2148.

**9. DC Motor**
- Performs the physical door opening operation.
- Closes the door based on control signals.
- Operates through the L293D motor driver.

## 🔌 Hardware Requirements

| Component | Purpose |
|---|---|
| LPC2148 ARM7 Microcontroller | Main control unit |
| GSM Module (A7662) | OTP message communication |
| 4×4 Keypad | OTP input |
| LCD Display | User interaction |
| RTC Module | Time management |
| SPI EEPROM (AT25LC512) | Non-volatile storage |
| External Interrupt Switch | User trigger |
| L293D Motor Driver | Motor control |
| DC Motor | Door operation |
| Power Supply | System power |

## 💻 Software Requirements

| Software | Purpose |
|---|---|
| Embedded C | Programming language |
| Keil µVision | Code development and compilation |
| Flash Magic | Microcontroller programming |
| UART Communication | Serial communication with GSM |
| SPI Communication | EEPROM communication |

## 🔄 Working Principle

1. The user initiates the door access process.
2. The LPC2148 microcontroller manages the authentication process.
3. The GSM module sends an OTP to the registered mobile number.
4. The user enters the received OTP through the 4×4 keypad.
5. The microcontroller verifies the entered OTP.
6. The RTC checks the OTP validity period.
7. If authentication is successful, the microcontroller sends control signals to the L293D motor driver.
8. The DC motor operates the door mechanism.
9. The LCD displays the corresponding access status.

## ✨ Features

- GSM-based OTP authentication.
- Two-step authentication.
- Time-limited OTP validation.
- Keypad-based password entry.
- LCD-based user interaction.
- RTC-based time management.
- EEPROM data storage.
- Controlled door locking and unlocking.
- Protection against unauthorized access.

## 📂 Repository Structure

```text
SecureEntry-OTP/
├── delay.c
├── delay.h
├── gsm.c
├── gsm.h
├── keypad.c
├── keypad.h
├── lcd.c
├── lcd.h
├── uart.c
├── uart.h
├── spi.c
├── spi.h
├── spi_eeprom.c
├── spi_eeprom.h
├── rtc.c
├── rtc.h
├── otp.c
├── otp.h
├── user.c
├── user.h
├── door.c
├── door.h
├── switch.c
├── switch.h
├── eint.c
├── eint.h
├── defines.h
├── types.h
├── projectmain.c
├── SecureEntry_OTP_Block_Diagram.png
└── README.md
```

## 🌍 Applications

- Residential door security systems.
- Office access control systems.
- Restricted-area security.
- Laboratories and institutional access control.
- Electronic security systems.

## 🚀 Future Enhancements

- Integration with IoT-based remote monitoring.
- Mobile application for access management.
- Biometric authentication.
- Access attempt logging and monitoring.
- Enhanced OTP generation and security mechanisms.

## 👩‍💻 Author

**Kunku Anusha**

Electronics and Communication Engineering (ECE)

**Technologies:** Embedded C | ARM7 LPC2148 | GSM | UART | RTC | SPI EEPROM (AT25LC512) | LCD Interfacing | 4×4 Keypad Interfacing | External Interrupts | GSM AT Commands | OTP Authentication | L293D Motor Driver | DC Motor Control****

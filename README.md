# 🔐 SecureEntry OTP – GSM-Based Two-Step Time-Limited Door Access System

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Block Diagram](#-block-diagram)
- [System Architecture](#-system-architecture)
- [Hardware Requirements](#-hardware-requirements)
- [Software Requirements](#-software-requirements)
- [Working Principle](#-working-principle)
- [Features](#-features)
- [Repository Structure](#-repository-structure)
- [Applications](#-applications)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

## 📖 Project Overview

**SecureEntry OTP** is a GSM-based, two-step authentication door access control system designed to provide secure and time-limited access to authorized users.

The system sends a One-Time Password (OTP) to a registered mobile number through a GSM module. The user enters the received OTP using a 4×4 matrix keypad. The LPC2148 ARM7 microcontroller verifies the entered OTP and checks its validity period using the Real-Time Clock (RTC).

After successful verification, the controller operates the door mechanism through an L293D motor driver. An LCD displays prompts and system status. The RTC provides time information, while SPI EEPROM is used for data storage.

## 🎯 Objectives

- Develop a secure door access control system using Embedded C.
- Implement two-step authentication for door security.
- Generate and verify One-Time Passwords (OTPs).
- Send OTP messages through GSM communication.
- Provide time-limited OTP validation using an RTC module.
- Control the door mechanism only after successful authentication.
- Reduce unauthorized access through OTP-based verification.

## 🏗️ Block Diagram

The following diagram uses a different layout from the reference diagram while representing the same system components and signal flow.

![SecureEntry OTP System Block Diagram](SecureEntry_OTP_Block_Diagram.png)

## ⚙️ System Architecture

The **LPC2148 ARM7 microcontroller** acts as the central controller and coordinates the input, communication, storage, display, and door-control units.

1. **4×4 Matrix Keypad:** Accepts password/OTP input and user selections.
2. **EINT1 Switch:** Provides an external interrupt input to trigger the assigned operation.
3. **RTC Module:** Supplies current date and time information for OTP time-limit checking.
4. **SPI EEPROM:** Stores the required system data/configuration.
5. **GSM Module (A7662):** Communicates with the controller through UART and sends the OTP to the registered mobile number.
6. **16×2 LCD:** Displays prompts, instructions, and authentication status.
7. **L293D Motor Driver:** Interfaces the microcontroller control signals with the door motor.
8. **DC Motor / Door Mechanism:** Performs the lock/unlock movement after the controller authorizes access.

## 🔌 Hardware Requirements

- LPC2148 ARM7 Microcontroller
- 4×4 Matrix Keypad
- GSM Module (A7662)
- RTC Module
- SPI EEPROM
- 16×2 LCD Display
- External Interrupt Switch (EINT1)
- L293D Motor Driver
- DC Motor / Door Mechanism
- Regulated Power Supply
- Connecting Wires

## 💻 Software Requirements

- Embedded C
- Keil µVision IDE
- Flash Magic (for programming the LPC2148, if used in the setup)

## 🔄 Working Principle

1. The system starts and initializes the microcontroller peripherals and connected modules.
2. The user provides the required input through the keypad or the configured interrupt-based operation.
3. The controller initiates OTP-based authentication and communicates with the GSM module through UART.
4. The GSM module sends the OTP message to the registered mobile number.
5. The user enters the received OTP through the keypad.
6. The LPC2148 compares the entered OTP with the generated OTP.
7. The RTC is used to check whether the OTP is still within its allowed validity period.
8. If the OTP is correct and valid, the controller sends control signals to the L293D motor driver to operate the door mechanism.
9. If the OTP is incorrect or expired, access is denied and the status is shown on the LCD.

## ✨ Features

- GSM-based OTP delivery to a registered mobile number.
- Two-step authentication for door access.
- Time-limited OTP validation using an RTC.
- Keypad-based password and OTP entry.
- LCD-based prompts and status messages.
- Motor-controlled door operation.
- External interrupt input for the assigned system operation.
- SPI EEPROM interface for data storage.

## 📁 Repository Structure

Update the file names below to match the source files in your actual repository.

```text
SecureEntry-OTP/
├── README.md
├── SecureEntry_OTP_Block_Diagram.png
├── source/
│   ├── main.c
│   ├── keypad.c
│   ├── lcd.c
│   ├── gsm.c
│   ├── rtc.c
│   ├── eeprom.c
│   └── motor.c
└── include/
    ├── keypad.h
    ├── lcd.h
    ├── gsm.h
    ├── rtc.h
    ├── eeprom.h
    └── motor.h
```

## 🌍 Applications

- Restricted-entry rooms and laboratories.
- Office and workplace access control.
- Storage rooms and equipment areas.
- Small facilities requiring OTP-based door access.

## 🚀 Future Enhancements

- Add a mobile application for access management.
- Maintain an access log with date and time.
- Add an alert for repeated invalid OTP attempts.
- Support multiple authorized users.
- Add remote monitoring and configuration.

## 👤 Author

Kunku Anusha

Embedded Systems / Electronics Engineering

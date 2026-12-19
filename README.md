🔋 Power Supply	System power
💻 Software Requirements
Software	Purpose
💻 Embedded C	Programming language
🛠️ Keil µVision	Code development and compilation
⚡ Flash Magic	Microcontroller programming
🔄 UART Communication	Serial communication with GSM
✨ Features
🔐 GSM-based OTP authentication.
📱 Two-step authentication.
⏳ Time-limited OTP validation.
🔢 Keypad-based password entry.
🖥️ LCD-based user interaction.
⏰ RTC-based time management.
💾 EEPROM data storage.
🚪 Controlled door locking and unlocking.
🛡️ Protection against unauthorized access.
📂 Repository Structure
SecureEntry-OTP/
│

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
├── Block_diagram-system.png
└── README.md
🌍 Applications
🏠 Residential door security systems.
🏢 Office access control systems.
🔬 Restricted-area security.
🏫 Laboratories and institutional access control.
🔒 Electronic security systems.
🚀 Future Enhancements
🌐 Integration with IoT-based remote monitoring.
📲 Mobile application for access management.
👆 Biometric authentication.
📊 Access attempt logging and monitoring.
🔐 Enhanced OTP generation and security mechanisms.
👤 Author
Kunku Anusha

Electronics and Communication Engineering (ECE)

Technologies: Embedded C | ARM7 | GSM | UART | RTC | SPI EEPROM (AT25LC512) | LCD Interfacing | 4×4 Keypad Interfacing | External Interrupts | GSM AT Commands | OTP Authentication | L293D Motor Driver | DC Motor Control

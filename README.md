# RFID-Smart-Access-Control-System
ESP32-based RFID Access Control System with Servo Gate, LCD Display, Firebase Realtime Database and Live Web Dashboard.
# RFID-Based Smart Access Control System

## Project Overview

The RFID-Based Smart Access Control System is an IoT-based project designed to automate access control and attendance tracking using the ESP32 microcontroller.

The system uses RFID cards to identify registered users, control a servo-based gate, and record entry and exit activities in real time through Google Firebase Realtime Database.

It also provides a web dashboard that allows administrators to monitor users, track attendance, and view access logs remotely.

## Features

- RFID-based user identification using the RC522 module.
- Real-time user authentication through Firebase.
- Automatic entry and exit tracking (IN/OUT).
- Servo motor control for automatic gate operation.
- 16x2 LCD for displaying user information and system status.
- Green LED indicator for authorized access.
- Red LED indicator for unauthorized access.
- Automatic date and time synchronization using NTP.
- Cloud-based logging of every access event.
- Live web dashboard for monitoring attendance and access records.
- Ability to add or remove registered users through Firebase without modifying the ESP32 firmware.

## Hardware Components

- ESP32 Development Board
- RC522 RFID Reader
- RFID Cards (MIFARE Classic 1K)
- SG90 / MG90S Servo Motor
- 16x2 LCD with I2C Module
- Green LED
- Red LED
- 220Ω Resistors
- Connecting Wires
- 5V Power Supply

## Pin Configuration

| Component | ESP32 Pin |
|---|---|
| RC522 SS (SDA) | GPIO 5 |
| RC522 SCK | GPIO 18 |
| RC522 MISO | GPIO 19 |
| RC522 MOSI | GPIO 23 |
| RC522 RST | GPIO 22 |
| Servo Motor | GPIO 13 |
| LCD SDA | GPIO 32 |
| LCD SCL | GPIO 33 |
| Green LED | GPIO 25 |
| Red LED | GPIO 26 |

## Software & Technologies

- Arduino IDE
- Embedded C++
- ESP32 Microcontroller
- Firebase Realtime Database
- HTML, CSS and JavaScript (Web Dashboard)
- Wi-Fi Communication
- SPI Communication
- I2C Communication
- PWM Servo Control
- NTP Time Synchronization

## System Operation

1. The ESP32 connects to the Wi-Fi network and initializes Firebase.
2. The RC522 RFID reader scans the presented card.
3. The ESP32 reads the card UID and checks it against the Firebase database.
4. If the card is registered:
   - The user's attendance status changes between IN and OUT.
   - The LCD displays a welcome or goodbye message.
   - The green LED turns ON.
   - The servo motor opens the gate for two seconds.
   - The access event is saved in Firebase with the date and time.
5. If the card is not registered:
   - Access is denied.
   - The LCD displays "Card not found".
   - The red LED turns ON.
   - The gate remains closed.
6. The web dashboard displays registered users, current attendance status, and access logs in real time.

## Firebase Integration

Google Firebase Realtime Database is used to:

- Store registered users and their RFID card information.
- Track whether each user is currently inside or outside.
- Record every entry and exit event.
- Synchronize data with the web dashboard in real time.

## Web Dashboard

The project includes a live web dashboard that provides:

- Number of currently active users inside.
- Total number of registered RFID cards.
- Number of checked-out users.
- Total number of recorded events.
- Live access and attendance logs.
- Search and filtering by user name, UID, or access type.
- Log export functionality.

## Project Report

The complete technical documentation, including hardware connections, firmware implementation, Firebase integration, dashboard design, and testing results, is available in the repository.

## Future Improvements

- Add a buzzer for audio notifications.
- Add an exit button.
- Improve database authentication and security rules.
- Add offline access functionality.
- Introduce advanced administrator controls.

## Academic Information

**Institute:** Higher Technological Institute (H.T.I.)

**Department:** Electronics & Electrical Communications Engineering

**Course:** Microprocessors

**Supervisor:** Prof. Mohamed Torad

## Project Team

- Youssif Ayman
- El-Sayed Hamada
- Mohamed Hassan
- Samy Adel

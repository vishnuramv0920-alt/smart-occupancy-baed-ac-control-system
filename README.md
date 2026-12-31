# Smart Occupancy-Based AC Control System

An ESP32 project that detects room occupancy and monitors temperature and humidity, as the sensing stage of an energy-saving AC control system.

## Components and connections

| Component | ESP32 pin |
|---|---|
| PIR sensor OUT | GPIO 27 |
| mmWave sensor OUT | GPIO 26 |
| DHT22 data | GPIO 4 |
| 16x2 I2C LCD SDA / SCL | GPIO 21 / 22 |

## Libraries

- DHT sensor library for ESPx (`DHTesp`)
- `hd44780`

## Upload

Open `Smart_AC_System.ino` in Arduino IDE, select your ESP32 board, install the libraries and upload. Serial Monitor baud rate: 115200.

## Current status

The room status and readings are shown on the LCD and Serial Monitor. AC switching (relay or IR control) is not yet implemented.

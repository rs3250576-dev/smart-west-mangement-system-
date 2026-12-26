# smart-west-mangement-system-
# Smart Waste Management System

**Institution:** Greater Noida Institute of Technology (GNIOT)  
**Project Type:** B.Tech 1st Semester Hardware Prototype

An Arduino Uno-based Smart Waste Management System prototype designed to monitor waste bin fill levels in real time using an ultrasonic sensor (HC-SR04) and alert users via a buzzer when the bin is full.

## Group Members
- **Ghanshyam Singh**
- **Khzier Iman**
- **Frahad Alam**
- **Shabaj Ansari**
- **Thohid Ansari**

## Hardware Components
- Arduino Uno
- Breadboard
- Ultrasonic Sensor (HC-SR04)
- Buzzer
- Resistor
- Jumper Wires

## Circuit Connections
| Component Pin | Arduino Uno Pin |
|---|---|
| Ultrasonic VCC | 5V |
| Ultrasonic GND | GND |
| Ultrasonic Trig | Digital Pin 9 *(apne wiring ke hisaab se change kar lena)* |
| Ultrasonic Echo | Digital Pin 10 *(apne wiring ke hisaab se change kar lena)* |
| Buzzer (+) | Digital Pin 8 *(with resistor)* |
| Buzzer (-) | GND |

## How It Works
1. The **ultrasonic sensor** continuously sends out sound waves and measures the distance to the waste inside the bin using the Trig and Echo pins.
2. When the garbage level rises and the distance drops below a set threshold (bin is almost full), the **Arduino Uno** processes the signal.
3. The Arduino triggers the **buzzer** to give an audible alert so the bin can be emptied on time.

## Features
- Automated fill-level detection using ultrasonic distance measurement.
- Real-time audible alert via buzzer when the bin reaches capacity.
- Compact, low-cost prototype suitable for smart city and campus waste management.

## Future Scope
- Adding a **Wi-Fi/IoT module (ESP8266/ESP32)** to send alerts directly to a mobile app or dashboard.
- Integrating a **servo motor** for automatic touchless lid opening.
- Using **solar panels** for self-sustaining power outdoors.

## Documentation & Files
- **Arduino Code:** Upload your `.ino` file to this repository.
- **Project Report:** Upload your PDF report to this repository.

Project Guide

Dr. Firasat Husain


Project Documentation

The complete project report and project photographs are available in this repository.
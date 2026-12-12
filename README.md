# -Parking-Slot-Counter
# 🚗 Parking Slot Counter

## 📌 Project Overview
The Parking Slot Counter is a digital electronics project designed to automate vehicle counting in a parking area. It uses separate entry and exit sensors to detect vehicles and automatically update the parking count. The system displays the current number of parked vehicles on a 7-segment display and indicates when the parking area is FULL or EMPTY using LEDs and a buzzer.

## ⚙️ Working Principle
The system uses a 74192 Up/Down Decade Counter to increase the count when a vehicle enters and decrease it when a vehicle exits. A 7447 BCD-to-7-Segment Decoder converts the counter output into a readable decimal display. Logic gates are used to detect FULL and EMPTY conditions and prevent invalid counting beyond the parking capacity.

## 🔧 Components Used
- 74192 Up/Down Decade Counter
- 7447 BCD-to-7-Segment Decoder
- 7-Segment Display
- Entry and Exit Sensors (simulated using buttons)
- Logic Gates (AND gates)
- Red and Green LEDs
- Buzzer

## ✨ Features
- Automatic vehicle entry and exit counting
- Real-time parking count display
- FULL and EMPTY status indication
- Entry and exit protection logic
- Buzzer alert when parking is full
- Auto traffic simulation

## 🧠 Concepts Implemented
- Digital Electronics
- Up/Down Counters
- BCD Conversion
- 7-Segment Display Interfacing
- Boolean Algebra
- Karnaugh Map (K-Map) Simplification
- Don't-Care Conditions
- Logic Gate Design

## 🚀 Future Scope
- Two-digit parking capacity
- Multi-floor parking management
- Real IR sensor integration
- Automated parking gate control
- Smart parking monitoring system

## 🎯 Objective
The main objective of this project is to demonstrate how digital logic circuits can be used to develop a simple and efficient automated parking management system.

**Developed as an academic project to explore practical applications of digital electronics and logic design.**

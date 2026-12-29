# 🅿️ Smart Parking Slot Counter

A Digital Electronics and Logic Design (DELD) project that counts cars entering and leaving a car park and shows the parking status without manual counting.

## Hardware Model
- Arduino Uno
- 2 × IR sensors (entry and exit)
- SG90 micro servo as the gate barrier
- 16×2 LCD showing the slots left
- Breadboard and jumper wires

The IR sensors detect vehicles, the servo operates the barrier and the LCD updates the number of free slots. The model has 4 parking slots.

![Hardware model](model.jpeg)

## Web Simulation
`Smart_parking_slot_counter.html` simulates a 9-bay car park built with digital logic ICs:
- 74LS192 up/down counter
- 74LS47 seven-segment decoder
- Logic gates that stop the count going above 9 or below 0
- FULL indicator and buzzer

It includes a live car park view, event log, K-map and logic equations. Download the file and open it in a browser.

## Demo
[Watch the video](demo.mp4)

## Team
- Kunal Gandhakte
- Omkar Parekar
- Yash Kalmegh
- Kiran Patil

First year, Software Engineering, MIT AOE, Pune
<img width="5712" height="4284" alt="IMG_4310" src="https://github.com/user-attachments/assets/8fb979ff-3dfb-47d3-ad2d-df8fa214cc93" />

<img width="5712" height="4284" alt="IMG_4309" src="https://github.com/user-attachments/assets/a5033df6-80c0-4ed1-913f-d60010060d28" />

<img width="5712" height="4284" alt="IMG_4305" src="https://github.com/user-attachments/assets/f7d2737f-6d51-4b26-a6cc-e36fd6ff1f74" />
<img width="4000" height="3000" alt="20261229_214630 jpg" src="https://github.com/user-attachments/assets/1b6af865-f280-4a43-944f-b4f2cb8847c9" />

/assets/f7d2737f-6d51-4b26-a6cc-e36fd6ff1f74" />

**Developed as an academic project to explore practical applications of digital electronics and logic design.**

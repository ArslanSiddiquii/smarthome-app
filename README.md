# Smart Home IoT System — [Add Subtitle, e.g. Automated Light & Fan Control]

**Course:** B.Tech 1st Year — Computer Science & Engineering (Section [B04])
**Lab:** Innovation & Design Thinking Lab (AID151) | **Session:** 2026–2027
**Institution:** Greater Noida Institute of Technology (GNOIT), Greater Noida (Affiliated to AKTU, Lucknow)
**Project Mentor:** [Mr Naveen kumar] (Assistant Professor, CSE Department)

---

## Live Demo

- **Web Dashboard / Demo:** [https://1drv.ms/u/c/62448AECD91CAEC8/IQDkLnrnEz9ARqU4GtFFE9o5Af_-DvvFt7o-QOrDAud1FJw?e=cjkxlz]
- **Demo Video:** [https://1drv.ms/u/c/62448AECD91CAEC8/IQDM1wL8a-AgQY_ErZnELyNdAXhHktAUu6MnA1q_oPUEATE?e=qSxdYo]

---

## Project Overview

[2–3 lines on the problem.] Lights and fans are often left running in empty rooms, wasting electricity every day. Manual switching is inconvenient and easy to forget.

This project uses an **ESP32 microcontroller**, a **PIR motion sensor**, an **LDR light sensor module** and a **2-channel relay module** to automatically switch a **light** and a **fan** based on room occupancy and ambient light, cutting idle power use without manual effort.

---

## Features

- Automatic light control using PIR motion + LDR ambient light reading
- Automatic fan control through the second relay channel
- Relay-based switching of the load (5V LED lamp and 5V fan in the prototype)
- ESP32 firmware (`esp32_smarthome_v3_1.ino`)
- [Add: manual override / Wi-Fi dashboard / timer, if implemented]

---

## Components Used

| Component | Purpose |
|---|---|
| ESP32 (30-pin, USB-C) | Main controller |
| 2-Channel Relay Module | Switches light and fan |
| PIR Motion Sensor | Detects presence/motion |
| LDR Module | Measures ambient light |
| 5V Fan | Fan load |
| 5V LED Lamp | Light load |
| Jumper Wires | Connections |

---

## Hardware Pin Mapping

| Component | Module Pin | ESP32 Pin |
|---|---|---|
| PIR Sensor | VCC / GND | [5V or 3.3V] / GND |
| PIR Sensor | OUT | GPIO [__] (INPUT) |
| LDR Module | VCC / GND | 3.3V / GND |
| LDR Module | DO / AO | GPIO [__] (INPUT) |
| Relay Module | VCC / GND | [5V] / GND |
| Relay Module | IN1 (Light) | GPIO [__] (OUTPUT) |
| Relay Module | IN2 (Fan) | GPIO [__] (OUTPUT) |
| Light Load | + / − | Relay 1 (COM / NO) |
| Fan Load | + / − | Relay 2 (COM / NO) |

> Fill in the GPIO numbers from your firmware.

---

## How It Works

1. PIR sensor checks for motion in the room.
2. LDR module checks whether the room is dark.
3. ESP32 decides: if someone is present *and* it is dark, light relay turns ON; fan follows occupancy.
4. After no motion for a set timeout, the relays turn OFF automatically.

---

## Getting Started

1. Wire the circuit as per the pin mapping above.
2. Open `esp32_smarthome_v3_1.ino` in Arduino IDE.
3. Select the board (**ESP32 Dev Module**) and the correct COM port.
4. Upload the sketch and open Serial Monitor at `115200` baud.

---

## Team Members (CSE Section [B04])

1. [MOHD ARSLAN] ([Section:B04-Roll No.31], [University Roll No.2602137])
2. [PARIDHI BARNWAL] ([Section:B04-Roll No.33], [University Roll No.2602112])
3. [PIYUSH HASWANI] ([Section:B04-Roll No.34], [University Roll No.2601900])
4. [PRATYUSH KUMAR] ([Section:B04-Roll No.36], [University Roll No.2601881])
5. [ADYA BHAWANI] ([Section:B04-Roll No.13], [University Roll No.2601643])
6. [SHABAHAT ALI] ([Section:B04-Roll No.49], [University Roll No.2601664])

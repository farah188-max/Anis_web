# 🤖 ANIS: A Smart Companion Robot for Alzheimer's Patients

> "We may not bring back the past, but we protect the present and give the caregiver room to breathe."

A project by team **Visionaries**, AI and Robotics Club, Faculty of Electrical and Electronic Engineering, Damascus University (2026–2027).

## 📌 Problem

Memory decline leads Alzheimer's patients to forget medications, become disoriented and struggle to recognize some relatives, while caregivers carry the burden of constant monitoring.

## 💡 Solution

An assistive system combining a stationary robot (to avoid distracting the patient), a face recognition unit and an Arabic web interface for the caregiver.

## ✨ Features

- **Medication organization:** three drawers (morning, noon, evening), each with an LED that lights up for 5 minutes at medication time.
- **Audio and visual reminders:** recorded voice messages and simple facial expressions.
- **Face recognition:** runs locally and logs known visitors.
- **Automatic door opening:** a servo motor opens the door automatically for recognized relatives.
- **Arabic web interface (RTL):** for managing schedules and reminders and reviewing visitors.

## 🧩 System Components

| Component | Role |
|---|---|
| ESP32 (Wi-Fi) | Control and server communication |
| SSD1306 OLED display | Facial expressions |
| DFPlayer Mini | Voice message playback |
| 3 LEDs | Drawer indicators |
| Servo motor | Opening the door |
| Python + OpenCV (YuNet + LBPH) | Face detection and recognition |
| React 19 + Node.js/Express | Web interface and API server |

## ⚙️ How It Works

1. The caregiver sets schedules through the web interface.
2. The ESP32 periodically syncs with the server, plays the alert, animates the face and lights the drawer indicator.
3. The vision unit recognizes faces and sends known visitors to the visitor log. For recognized relatives, the servo opens the door automatically.

## 🚀 Getting Started

```
anees-web/
├── backend/           # server.js, data.json
├── frontend/          # React + Vite
└── face_recognition/  # Python + OpenCV
```

**1. Server**

```bash
cd backend
npm install
node server.js
```

**2. Web interface**

```bash
cd frontend
npm install
npm run dev
```

**3. Face recognition**

```bash
cd face_recognition
pip install opencv-contrib-python numpy
python capture_faces.py
```

## 🎨 Design

A rectangular body in lavender and cream, with 3D-printed parts.

## 🧪 Test Plan

Each module is tested individually, followed by integration tests: receiving reminders from the server, lighting the correct LED, logging visitors and reconnecting after a Wi-Fi outage.

## ⚠️ Current Limitations

- ANIS is a support tool for early to moderate stages, not a medical or therapeutic substitute.
- Data is stored only in server memory.
- There is no documented user authentication.

## 🔮 Future Work

- Persistent database, login and secure communication.
- Speech recognition and improved face recognition accuracy.
- Automatically locking drawers with weight sensors.
- A memory library with family voices.
- Vital sign monitoring and monthly medical reports.
- Battery monitoring and backup power.

## 👩‍💻 Team

| Name | Major |
|---|---|
| Raghad Saleem | Computer and Automation Engineering |
| Sidra Rihan | Computer and Automation Engineering |
| Farah Alaftarisi | Computer and Automation Engineering |
| Roaa Alhamrawi | Computer and Automation Engineering |
| Aya Alimam | Computer and Automation Engineering |
| Maya Mousa | Biomedical Engineering |

**Supervisor:** Eng. Lujain Alosairi

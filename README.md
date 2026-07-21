# 🏠 SmartNest - IoT Home Automation Dashboard

A modern IoT-based Smart Home Automation Dashboard that enables real-time monitoring and control of home appliances using MQTT communication and ESP8266 microcontrollers. The system features an interactive web dashboard with smart automation presets, device control, energy monitoring, and accessibility options.

---

## 📌 Project Overview

SmartNest is an intelligent home automation system designed to provide seamless control of connected devices over the internet. The project leverages MQTT protocol and HiveMQ Cloud for reliable real-time communication between the dashboard and IoT hardware.

The dashboard allows users to:

- Control home appliances remotely.
- Monitor device status in real time.
- Manage smart home presets.
- Control servo motors for automated window blinds.
- Track energy consumption metrics.
- Enjoy a responsive and modern user interface.

---

## 🚀 Features

### Device Control

- LED 1 Control
- LED 2 Control
- AC Bulb Control
- DC Motor Control
- Servo Motor Angle Control (0° – 180°)

---

### Smart Automation Modes

- All Lights ON
- Morning Mode
- Night Mode
- Goodbye Mode

These presets allow multiple devices to be controlled simultaneously.

---

### MQTT Communication

- HiveMQ Cloud MQTT Broker
- Real-time device communication
- Publish and Subscribe mechanism
- Secure MQTT over WebSockets

---

### Smart Dashboard Features

- Real-time device status updates
- Activity logs
- Energy consumption monitoring
- Automatic reconnection support
- Offline command queue
- Export device settings

---

### Accessibility Features

- Dark Mode
- High Contrast Mode
- Responsive Design
- Keyboard Accessibility Support
- Mobile-Friendly Interface

---

## 🛠 Technologies Used

| Technology | Purpose |
|-----------|-----------|
| HTML5 | Webpage structure |
| CSS3 | Styling and animations |
| JavaScript | Application logic |
| MQTT | IoT communication |
| HiveMQ Cloud | MQTT Broker |
| ESP8266 / NodeMCU | IoT Hardware |
| WebSockets | MQTT communication |
| Local Storage | State persistence |

---

## 📂 Project Structure

```
SmartNest/
│
├── index.html
├── style.css (if separated)
├── script.js (if separated)
├── README.md
```

---

## 🔌 Hardware Components Used

The project can be implemented using:

- ESP8266 NodeMCU
- LEDs
- AC Bulb with Relay Module
- DC Motor
- Servo Motor
- Jumper Wires
- Breadboard
- Power Supply

---

## 🌐 MQTT Topics Used

| Device | MQTT Topic |
|-------|---------|
| LED 1 | home/led1 |
| LED 2 | home/led2 |
| Bulb | home/bulb |
| Motor | home/motor |
| Servo | home/servo |

---

## ⚙ MQTT Configuration

```javascript
Broker:
wss://<HiveMQ-Cloud>.s1.eu.hivemq.cloud:8884/mqtt

Protocol:
MQTT over WebSockets
```

Authentication:

```
Username:
sarthak

Password:
Configured securely on HiveMQ Cloud.
```

---

## 🎯 Functionalities

The system supports:

- Device ON/OFF control.
- Servo angle control.
- MQTT message publishing.
- MQTT subscription handling.
- Connection status monitoring.
- Automatic reconnect mechanism.
- Offline command handling.
- Energy monitoring simulation.
- Settings export functionality.

---

## 📊 Smart Home Workflow

```
User Dashboard
        ↓
HTML + JavaScript
        ↓
MQTT Client
        ↓
HiveMQ Cloud Broker
        ↓
ESP8266 NodeMCU
        ↓
Connected Devices
        ↓
Real-time Status Update
        ↓
Dashboard Visualization
```

---

## 🔄 Working Principle

1. User interacts with the SmartNest Dashboard.

2. Commands are published to MQTT topics.

3. HiveMQ Cloud receives the MQTT messages.

4. ESP8266 subscribes to the topics.

5. Connected devices perform the required actions.

6. Device status is updated in real time.

7. Dashboard displays updated information.

---

## 🛠 How to Run the Project

### Step 1

Clone the repository.

```bash
git clone <repository-link>
```

---

### Step 2

Open the project.

```bash
Open index.html
```

or

Use:

```
VS Code
↓
Live Server Extension
↓
Open with Live Server
```

---

### Step 3

Configure MQTT Credentials

Update:

```javascript
Broker URL

Username

Password
```

with your HiveMQ Cloud account credentials.

---

### Step 4

Connect Hardware

Connect:

- ESP8266
- LEDs
- Servo Motor
- Relay Module
- DC Motor

and subscribe to the required MQTT topics.

---

## 📈 Energy Monitoring

The dashboard provides:

- Daily Energy Consumption
- Weekly Consumption
- Estimated Energy Savings

These metrics can be further integrated with:

- Voltage Sensors
- Current Sensors
- Smart Energy Meter

---

## 🎨 User Interface Highlights

- Glassmorphism UI
- Modern Gradient Theme
- Animated Cards
- Responsive Design
- Dark Mode Support
- Accessibility Features
- Real-time Device Monitoring

---

## 🔥 Future Enhancements

The following features can be added:

- Voice Assistant Integration
- Google Assistant Support
- Alexa Integration
- Mobile Application
- Camera Surveillance
- AI-Based Automation
- Motion Detection
- Smart Security System
- Cloud Database Integration
- IoT Analytics Dashboard
- Sensor-Based Automation
- Real-Time Energy Metering
- Multi-User Authentication

---

## 📚 Learning Outcomes

Through this project, the following concepts were implemented:

- IoT System Design
- MQTT Protocol
- Embedded Systems
- ESP8266 Programming
- Smart Home Automation
- Real-Time Communication
- Web Development
- State Management
- Accessibility Design
- Cloud-Based IoT Communication

---

## 🌍 Applications

The project can be used in:

- Smart Homes
- Industrial Automation
- Home Security Systems
- IoT Learning Projects
- Embedded Systems Projects
- Energy Management Systems
- Academic Demonstrations

---

## 📸 Screenshots

Add screenshots of:

```
Dashboard
Device Control Panel
Energy Monitoring Section
Dark Mode
Servo Control Interface
```

Example:

```
/screenshots/dashboard.png
/screenshots/device_control.png
```

---

## 👨‍💻 Author

Developed by:

### Sarthak Arbat

- B.Tech Electronics and Telecommunication Engineering
- MIT Academy of Engineering, Pune

---

## ⭐ GitHub Repository

If you like this project:

- Star the repository.
- Fork the project.
- Share your feedback.

---

## 📜 License

This project has been developed for educational and learning purposes.

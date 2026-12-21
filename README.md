# 🚗 IoT Vehicle Tracking & Theft Prevention System

An IoT-based vehicle tracking and theft prevention project developed as a college project. The system demonstrates vehicle location tracking, live telemetry, MQTT communication, and theft alerts through a web-based dashboard.

## 📌 Project Overview

The IoT Vehicle Tracking & Theft Prevention System is designed to demonstrate how Internet of Things (IoT) technology can be used to monitor vehicle movement and improve vehicle security.

The project uses a simulated vehicle and GPS data to demonstrate real-time tracking and security features through a Node-RED dashboard.

## ✨ Features

- **Live Vehicle Tracking:** Displays the vehicle's simulated location on an OpenStreetMap.
- **GPS Simulation:** Automatically updates the vehicle's latitude and longitude.
- **Live Telemetry:** Displays speed, vehicle status, and other simulated data.
- **MQTT Communication:** Uses the MQTT protocol for vehicle telemetry.
- **Theft Detection:** Demonstrates unauthorized movement alerts.
- **Security Controls:** Includes arm, disarm, lock, and unlock demonstration controls.
- **Dark Dashboard:** Provides a dark-themed monitoring interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Node-RED | Dashboard and flow-based application |
| MQTT | Vehicle telemetry communication |
| Mosquitto | MQTT broker |
| JavaScript | Dashboard and Node-RED logic |
| Python | Simulation and supporting scripts |
| OpenStreetMap | Map visualization |
| Leaflet | Interactive map |

## 🏗️ Project Architecture

```text
Simulated Vehicle
       |
       v
GPS & Telemetry Data
       |
       v
   MQTT Broker
   (Mosquitto)
       |
       v
    Node-RED
       |
       v
 Web Dashboard
       |
       v
Vehicle Monitoring
 & Theft Alerts
```

## 📂 Project Structure

```text
IoT_Vehicle_Tracking/
│
├── firmware/
│
├── dashboard/
│
├── simulation/
│
├── documentation/
│
├── tests/
│
├── README.md
└── .gitignore
```

## ⚙️ Requirements

- Windows 10 or Windows 11
- Node.js and npm
- Node-RED
- Mosquitto MQTT Broker
- Python 3
- Web browser

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/IoT_Vehicle_Tracking.git
```

### 2. Open the project folder

```bash
cd IoT_Vehicle_Tracking
```

### 3. Start the MQTT Broker

Make sure the Mosquitto MQTT broker is running on:

```text
localhost:1883
```

### 4. Start Node-RED

```bash
node-red
```

Open the Node-RED editor:

```text
http://127.0.0.1:1880
```

### 5. Import the dashboard flow

1. Open Node-RED.
2. Select the menu in the top-right corner.
3. Select **Import**.
4. Choose your exported Node-RED flow JSON file.
5. Import the flow.
6. Click **Deploy**.

### 6. Open the dashboard

Visit:

```text
http://127.0.0.1:1880/vehicle-dashboard
```

## 🧪 Current Testing

The following features have been tested in the software prototype:

- Vehicle marker movement: Passed
- Simulated speed updates: Passed
- Theft alert demonstration: Passed
- MQTT telemetry reception: Passed

## 🔮 Future Improvements

- ESP32-based hardware integration.
- Physical GPS module integration.
- Real-time vehicle location tracking.
- Configurable circular and rectangular geofencing.
- Improved theft detection.
- Mobile-friendly monitoring.
- Trip history and analytics.
- Real vehicle security hardware integration.

## ⚠️ Important Note

This repository currently contains a software demonstration prototype.

Vehicle location, movement, and telemetry are simulated. Lock/unlock controls are demonstration features and do not control a real vehicle immobilizer.

Hardware integration and real-world vehicle tracking are future development goals.


## 📸 Dashboard Screenshots

### Dashboard Overview

![Dashboard Overview](https://raw.githubusercontent.com/SAEE510/IoT-Based-Vehicle-Tracker/main/screenshots/gps-tracker-d1.png)

### Security Alerts

![Security Alerts](https://raw.githubusercontent.com/SAEE510/IoT-Based-Vehicle-Tracker/main/screenshots/gps-tracker-d2.png)

### Recent GPS History

![GPS History](https://raw.githubusercontent.com/SAEE510/IoT-Based-Vehicle-Tracker/main/screenshots/gps-tracker-d3.png)

## 📜 License

This project is intended for educational and academic purposes.

# 🩺 Wearable Health Monitor – IoT Project

An IoT-based wearable health monitoring system designed for **patients with walking disabilities undergoing rehabilitation**.  
The system tracks daily steps, detects falls, sends real-time alerts, and visualizes data on a web dashboard.

---

## Project Overview

This project uses an **ESP32** microcontroller and an **MPU6050 accelerometer & gyroscope** to continuously monitor patient movement.

The device functions as:
- A **pedometer** (step counter)
- A **fall detection system**
- A **remote monitoring solution** using cloud services

When a fall is detected, the system:
- Publishes an alert to **Adafruit IO** via MQTT
- Sends an **email notification** to a responsible person using SMTP

---

## Objectives
- Count daily steps taken by patients
- Detect falls using accelerometer data
- Notify caregivers immediately in emergency situations
- Display data on a real-time **web dashboard**

---
## System Architecture
ESP32 + MPU6050 ---> Wi-Fi ---> Adafruit IO (MQTT) ---> Node-RED Dashboard ---> Email Alerts (SMTP)

---

## Features

### 🚶 Step Counting
- Uses **gyroscope X-axis data**
- Zero-crossing detection to identify steps
- Publishes step count to Adafruit IO via MQTT

### 🚨 Fall Detection
- Uses **accelerometer data (X, Y, Z)**
- Calculates total acceleration magnitude
- Detects sudden impact followed by low acceleration
- Sends alerts via:
  - MQTT (Adafruit IO)
  - Email (SMTP)

### 📊 Web Dashboard
- Built using **Node-RED**
- Displays:
  - Step count
  - Fall detection alerts
- Real-time visualization

---

## Hardware Components
ESP32 - Microcontroller with low power consumption, Wi-Fi capability, and processing power

MPU6050 - Combines both a 3-axis accelerometer + gyroscope, providing the necessary sensors for step counting and fall detection.

Wearable casing - For patient use

---

## Technologies Used

### Platforms & Tools
- **Adafruit IO** – Provides an easy-to-use platform for MQTT communication(MQTT broker) and secure data storage(cloud data visualization).
- **Node-RED** – Selected for its visual flow-based interface, making it easier to design and customize the dashboard.

### Protocols
- **MQTT(MQ Telemetry Transport)** – Real-time data communication
- **SMTP(Simple Mail Transfer Protocol)** – Email notification service

### Libraries
- `WiFi.h`
- `Adafruit_MQTT.h`
- `Adafruit_MQTT_Client.h`
- `ESP_Mail_Client.h`
- `MPU6050.h`
- `Wire.h`

---

## Data Captured
- **Gyroscope X-axis data** – Step counting
- **Accelerometer (X, Y, Z)** – Fall detection
- **Total acceleration** – Fall confirmation logic


## Configuration and Setup

Before running this project, users must configure their own Wi-Fi, Adafruit IO, and email credentials. The repository does not include personal credentials or API keys.

### 1. Wi-Fi Configuration

Update the Wi-Fi settings in the source code with your own network details:

```cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";
```

- `YOUR_WIFI_NAME` – Enter your Wi-Fi network name (SSID).
- `YOUR_WIFI_PASSWORD` – Enter your Wi-Fi password.

### 2. Adafruit IO Configuration

Create an account at [Adafruit IO](https://io.adafruit.com/) and obtain your Adafruit IO username and API key.

Update the following settings:

```cpp
#define AIO_USERNAME "YOUR_ADAFRUIT_IO_USERNAME"
#define AIO_KEY "YOUR_ADAFRUIT_IO_KEY"
```

Replace the placeholders with your own Adafruit IO credentials.

### 3. Email Notification Configuration

Configure your Gmail account for sending email notifications.

Update the following settings with your own Gmail details:

```cpp
emailSession.login.email = "YOUR_GMAIL_ADDRESS";
emailSession.login.password = "YOUR_GMAIL_APP_PASSWORD";
```

**Important:** Use a Gmail App Password instead of your regular Gmail password.

### 4. Recipient Email Configuration

Specify the email address that should receive health monitoring alerts:

```cpp
emailMessage.addRecipient("Recipient", "YOUR_RECIPIENT_EMAIL");
```

Replace `YOUR_RECIPIENT_EMAIL` with the recipient's actual email address.

### Important Notes

- All placeholder values must be replaced with valid personal credentials before running the project.
- Never upload actual Wi-Fi passwords, API keys, or email passwords to GitHub.
- Keep personal configuration files private and exclude them from version control using `.gitignore`.
- The example values provided in the source code are placeholders and will not connect to the services until valid credentials are configured.
---


## Group Members

| Name | Student ID | Email |
|------|-----------|-------|
| Senadheera W.D.N.D. | IT21220388 | it21220388@my.sliit.lk |
| D.R. Manditha | IT21289484 | it21289484@my.sliit.lk |
| Nanayakkara A.R.R.R.R | IT21700156 | it21700156@my.sliit.lk |


---
## Screenshots and demo video are available in the media folder.

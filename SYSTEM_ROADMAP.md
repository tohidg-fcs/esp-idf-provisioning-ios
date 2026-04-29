# IoT System Roadmap — Washing Machine (ESP32 + AWS + iOS + Web)

## System Overview

```
ESP32 Device (Washing Machine)
    │
    ├── BLE ──────────────────► iOS App  (setup + local control)
    │
    └── Wi-Fi ──► AWS IoT Core ──► iOS App    (remote control + live data)
                              └──► Web App    (dashboard + history + admin)
```

---

## What's Already Done ✓

- [x] ESP32 firmware developed
- [x] MQTT connection to AWS IoT Core established
- [x] BLE provisioning tested using ESPProvision iOS library

---

## Phase 1 — iOS App (Current Focus)

### 1.1 Project Setup
- [ ] Fork and clean up this ESPProvision repo as the iOS app base
- [ ] Add AWS iOS SDK via Swift Package Manager (`amplify-swift` or `aws-sdk-ios`)
- [ ] Configure AWS credentials and IoT endpoint in app config
- [ ] Set up signing, bundle ID, and capabilities in Xcode

### 1.2 BLE Provisioning (Already Working — Polish)
- [ ] Wrap ESPProvision BLE flow into a clean onboarding UI
- [ ] QR code scanning for device discovery
- [ ] Show provisioning progress and success/failure feedback
- [ ] Store provisioned device info locally (Keychain / UserDefaults)

### 1.3 AWS IoT MQTT Integration
- [ ] Connect to AWS IoT Core via WebSocket (Cognito auth)
- [ ] Subscribe to device telemetry topic:  `devices/{deviceId}/telemetry`
- [ ] Subscribe to device status topic:     `devices/{deviceId}/status`
- [ ] Publish commands to topic:            `devices/{deviceId}/commands`
- [ ] Handle AWS IoT Device Shadow for state sync (desired vs reported)

### 1.4 Live Data Screen
- [ ] Real-time display of sensor/status data from MQTT
- [ ] Washing machine state: idle / running / paused / done / error
- [ ] Current program, time remaining, cycle step
- [ ] Error/fault codes with human-readable descriptions

### 1.5 Device Control Screen
- [ ] Start / Stop / Pause commands
- [ ] Select wash program (cotton, synthetic, delicate, etc.)
- [ ] Set temperature and spin speed
- [ ] Delay start / schedule

### 1.6 Notifications
- [ ] Push notifications via AWS SNS → APNs
- [ ] Notify when: cycle complete, error detected, door left open

### 1.7 Device Management
- [ ] List of paired devices (support multiple machines)
- [ ] Rename device
- [ ] Remove / unpair device
- [ ] OTA firmware update trigger

---

## Phase 2 — Backend API Layer

> Build this before the web app. Both mobile and web share the same backend.

### 2.1 AWS Infrastructure
- [ ] AWS Cognito — user authentication (sign up, sign in, tokens)
- [ ] AWS IoT Core — device communication (already done on firmware side)
- [ ] AWS API Gateway + Lambda — REST API for app and web
- [ ] AWS DynamoDB — store device registry and user-device associations
- [ ] AWS Timestream or DynamoDB — store historical telemetry data
- [ ] AWS SNS — push notifications

### 2.2 REST API Endpoints
```
POST   /auth/signup              → create user account
POST   /auth/login               → get tokens
GET    /devices                  → list user's devices
POST   /devices                  → register a new device
GET    /devices/{id}             → get device info + shadow state
POST   /devices/{id}/command     → send command via MQTT
GET    /devices/{id}/history     → get historical telemetry
DELETE /devices/{id}             → unpair device
POST   /devices/{id}/ota         → trigger OTA update
```

### 2.3 IoT Rules Engine
- [ ] AWS IoT Rule: on telemetry → write to Timestream
- [ ] AWS IoT Rule: on error event → trigger SNS notification
- [ ] AWS IoT Rule: on cycle complete → trigger SNS notification

---

## Phase 3 — Web App

> Reuses the Phase 2 backend entirely via REST APIs.

### 3.1 Tech Stack (Recommended)
- React or Next.js frontend
- AWS Amplify hosting
- Calls same API Gateway endpoints as the mobile app

### 3.2 Features
- [ ] User login / logout
- [ ] Device dashboard — live status of all machines
- [ ] Historical usage charts (cycles per day, energy, errors)
- [ ] Send commands (start, stop, schedule)
- [ ] User management (admin: view all customers and their devices)
- [ ] Firmware OTA management
- [ ] Alert history and logs

---

## MQTT Topic Structure (ESP32 ↔ AWS)

```
devices/{deviceId}/telemetry     → ESP32 publishes sensor data (QoS 1)
devices/{deviceId}/status        → ESP32 publishes state changes (QoS 1)
devices/{deviceId}/commands      → App/backend publishes commands (QoS 1)
devices/{deviceId}/commands/ack  → ESP32 acknowledges commands (QoS 1)
$aws/things/{deviceId}/shadow/update         → Device Shadow updates
$aws/things/{deviceId}/shadow/update/delta   → Shadow delta (desired≠reported)
```

### Example Telemetry Payload (ESP32 → AWS)
```json
{
  "deviceId": "washer-001",
  "timestamp": 1714300000,
  "state": "running",
  "program": "cotton",
  "temperature": 60,
  "spinSpeed": 1200,
  "timeRemaining": 2340,
  "waterLevel": "high",
  "doorLocked": true
}
```

### Example Command Payload (App → ESP32)
```json
{
  "command": "start",
  "program": "cotton",
  "temperature": 60,
  "spinSpeed": 1200,
  "delayStart": 0
}
```

---

## iOS App Architecture (Swift)

```
ESPProvisionSample/
├── AppDelegate.swift
├── SceneDelegate.swift
│
├── Onboarding/
│   ├── WelcomeViewController.swift
│   ├── BLEScanViewController.swift        ← uses ESPProvision
│   ├── QRScanViewController.swift         ← uses ESPProvision
│   └── ProvisioningViewController.swift   ← uses ESPProvision
│
├── Home/
│   ├── DeviceListViewController.swift
│   └── DeviceListViewModel.swift
│
├── Dashboard/
│   ├── DashboardViewController.swift      ← live MQTT data
│   ├── DashboardViewModel.swift
│   └── Views/
│       ├── StatusCardView.swift
│       ├── ProgramSelectorView.swift
│       └── TimerView.swift
│
├── Control/
│   ├── ControlViewController.swift        ← send MQTT commands
│   └── ControlViewModel.swift
│
├── History/
│   ├── HistoryViewController.swift
│   └── HistoryViewModel.swift
│
├── Services/
│   ├── AWSIoTService.swift                ← MQTT connect/sub/pub
│   ├── DeviceShadowService.swift          ← AWS IoT Shadow
│   ├── APIService.swift                   ← REST API calls
│   ├── AuthService.swift                  ← Cognito auth
│   └── NotificationService.swift          ← APNs registration
│
└── Models/
    ├── Device.swift
    ├── TelemetryPayload.swift
    └── Command.swift
```

---

## Development Order (Step by Step)

| Step | Task | Status |
|------|------|--------|
| 1 | ESP32 firmware + MQTT | ✓ Done |
| 2 | BLE provisioning via ESPProvision | ✓ Done |
| 3 | iOS app project setup + Xcode config | Next |
| 4 | Onboarding UI (BLE scan + provision) | → |
| 5 | AWS Cognito auth in iOS app | → |
| 6 | AWS IoT MQTT service in iOS app | → |
| 7 | Live dashboard screen | → |
| 8 | Device control screen | → |
| 9 | Push notifications | → |
| 10 | Backend API Layer (Lambda + DynamoDB) | → |
| 11 | IoT Rules → Timestream history | → |
| 12 | Web app (React + Amplify) | → |
| 13 | OTA firmware update support | → |
| 14 | Multi-device support | → |

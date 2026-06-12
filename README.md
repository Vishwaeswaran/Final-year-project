# Cyber Threat Detection System Using Real-Time Monitoring

### FastAPI + SQLite + Interactive Cyber Security Dashboard

---

## Project Overview

The Cyber Threat Detection System is a real-time monitoring platform designed to detect, classify, and visualize cyber security events. The system continuously monitors simulated network activities, identifies suspicious behavior using rule-based detection, and provides an interactive dashboard for real-time threat analysis.

The platform includes live threat statistics, attack visualization, terminal monitoring, timeline charts, geographical attack mapping, and automated email alerts to improve cyber security awareness and incident response.

---

## Project Structure

```text
cyber-threat-detection/
├── main.py                ← FastAPI backend
├── threat_logs.db         ← SQLite database
├── requirements.txt       ← Python dependencies
├── README.md              ← Project documentation
└── static/
    ├── index.html         ← Dashboard UI
    ├── style.css          ← Cyber dashboard styling
    └── script.js          ← Frontend functionality
```

---

## Key Features

### Real-Time Monitoring

* Continuous monitoring of cyber activities
* Live threat detection and classification
* Dynamic dashboard updates

### Threat Detection

* SQL Injection Detection
* Cross-Site Scripting (XSS) Detection
* Port Scan Detection
* Brute Force Detection
* Suspicious Activity Identification

### Interactive Dashboard

* Total Event Statistics
* Threat Count
* Normal Activity Count
* Threat Rate Percentage
* Timeline Visualization
* Terminal Log Monitoring

### Attack Visualization

* Live Cyber Attack Map
* City-based Threat Locations
* Radar Effects and Attack Indicators
* Interactive Geographical Display

### Alert Mechanism

* Email Notifications
* Sound Alerts
* Real-Time Threat Warnings

---

## Quick Start

### Step 1 – Open Project Folder

```bash
cd cyber-threat-detection
```

### Step 2 – Create Virtual Environment

```bash
python -m venv venv
```

### Step 3 – Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### Step 4 – Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5 – Run Application

```bash
python -m uvicorn main:app --reload
```

---

## Access Dashboard

Open:

```text
http://127.0.0.1:8000/dashboard
```

For mobile testing:

```text
http://YOUR_IP:8000/dashboard
```

---

## Email Configuration

To enable email alerts:

```python
EMAIL_SENDER   = "your_email@gmail.com"
EMAIL_PASSWORD = "your_app_password"
EMAIL_RECEIVER = "receiver@gmail.com"
SEND_EMAILS    = True
```

---

## API Endpoints

| Method | Endpoint        | Description              |
| ------ | --------------- | ------------------------ |
| GET    | /               | Home Route               |
| GET    | /dashboard      | Cyber Dashboard          |
| GET    | /simulate       | Generate Event           |
| GET    | /simulate/burst | Generate Multiple Events |
| GET    | /logs           | View Logs                |
| GET    | /stats          | Dashboard Statistics     |
| GET    | /graph          | Generate Trend Graph     |
| GET    | /login          | Test Threat Detection    |
| DELETE | /logs/clear     | Clear Database Logs      |

---

## System Workflow

1. User generates or triggers an event.
2. Backend receives event request.
3. Threat detection engine analyzes activity.
4. Event classified as NORMAL or THREAT.
5. Log stored in SQLite database.
6. Dashboard updated instantly.
7. Email alert sent for threats.
8. Visualization components refreshed.

---

## Technologies Used

| Layer                | Technology         |
| -------------------- | ------------------ |
| Backend              | FastAPI            |
| Programming Language | Python             |
| Database             | SQLite             |
| Frontend             | HTML               |
| Styling              | CSS                |
| Client Logic         | JavaScript         |
| Charts               | Chart.js           |
| Attack Map           | Leaflet.js         |
| Email Alerts         | SMTP               |
| API Documentation    | FastAPI Swagger UI |
| Server               | Uvicorn            |

---

## Dashboard Components

### Statistics Panel

* Total Events
* Threat Events
* Normal Events
* Threat Percentage

### Timeline Analysis

* Live Event Tracking
* Threat Threshold Indicator
* Event Trend Visualization

### Live Attack Map

* Real-Time Threat Locations
* Interactive World Map
* Radar Visualization

### Terminal Monitoring

* Live Log Streaming
* Event Classification
* Timestamp Monitoring

---

## Future Enhancements

* Machine Learning Based Threat Detection
* Real Network Traffic Integration
* Cloud Deployment
* Mobile Application Support
* Advanced Threat Analytics
* Heatmap-Based Visualization

---

## Developed For

Academic Project – Cyber Security and Real-Time Monitoring

Department of Artificial Intelligence and Data Science

RVS College of Engineering and Technology

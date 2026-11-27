# LAN Insider Threat Detector

## About the Project

LAN Insider Threat Detector is an intelligent network monitoring system designed to monitor activities within an organization's internal network and identify potentially suspicious behaviour.

The system collects system and network activity from Windows machines and sends the collected information to a central backend server. It analyses these activities using a risk-based approach to help identify unusual or potentially harmful actions.

The main goal of this project is to improve internal network security by helping organizations monitor user activities and detect possible insider threats.

## Features

- **System Monitoring:** Collects system-related activity from Windows machines.
- **Network Monitoring:** Tracks network connections and their destination IP addresses.
- **Activity Logging:** Stores collected activities in a central database.
- **Risk Score Calculation:** Assigns risk scores to activities based on predefined rules.
- **Suspicious Activity Detection:** Identifies activities that cross a defined risk threshold.
- **Centralized Backend:** Uses a Django REST API to receive and manage monitoring data.
- **Database Management:** Stores monitoring records using PostgreSQL.

## Tech Stack

**Backend**
- Python
- Django
- Django REST Framework

**Agent**
- Python
- Psutil
- Requests

**Database**
- PostgreSQL

**Tools**
- VS Code
- Git
- GitHub
- Postman

## Project Architecture

The project is divided into three main parts:

### 1. Agent Module

The agent runs on a Windows system and collects system and network-related information. It uses Python libraries such as Psutil to monitor activities and Requests to send the collected data to the backend server.

### 2. Backend Module

The backend is developed using Django and Django REST Framework. It receives activity data through REST APIs, processes the information, calculates risk scores, and stores the records in PostgreSQL.

### 3. Database Module

PostgreSQL is used to store monitoring records, including usernames, event types, source IP addresses, destination IP addresses, timestamps, risk scores, and suspicious activity status.

## Risk Detection Logic

The system uses predefined rules to calculate the risk score of an activity.

Some examples of the current scoring rules are:

| Activity | Risk Score |
|---|---:|
| System monitoring event | 10 |
| Network connection | 20 |
| Connection to a non-private destination | +30 |
| Invalid destination address | +20 |
| Other activity | 30 |

An activity is marked as suspicious when its total risk score reaches **50 or above**.

These rules provide a basic approach to identifying potentially unusual activities.

## Database Structure

The monitoring system uses a `UserActivity` model to store activity records.

Some of its main fields include:

- `username` – Name of the monitored user.
- `event_type` – Type of activity recorded.
- `source_ip` – IP address of the source system.
- `destination_ip` – IP address of the destination.
- `timestamp` – Time when the activity was recorded.
- `risk_score` – Calculated risk score.
- `is_suspicious` – Indicates whether the activity is suspicious.

## API Endpoint

The backend provides a REST API to receive and retrieve monitoring activities.

**Activities API:**

`/api/activities/`

This endpoint is used to manage activity records between the agent and the backend.

## Future Improvements

- Develop a web dashboard for viewing monitoring activities.
- Add real-time suspicious activity alerts.
- Improve risk detection using advanced analysis techniques.
- Add user-wise activity reports.
- Improve monitoring and reporting capabilities.
- Add more security checks for detecting unusual network behaviour.

## Learning Outcomes

While working on this project, I gained practical experience with:

- Building REST APIs using Django REST Framework.
- Working with PostgreSQL databases.
- Monitoring system and network activities using Python.
- Connecting a Python agent with a backend server.
- Implementing basic risk scoring and suspicious activity detection.
- Managing project code using Git and GitHub.

## Project Status

This project is under development. The backend, database integration, and initial system and network monitoring functionality have been implemented. Further improvements and additional features are planned.

---

**Developed by Yash Raj and Vivek Kumar Sharma**

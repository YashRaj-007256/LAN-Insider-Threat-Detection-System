LAN Insider Threat Detector is a network monitoring and security project designed to monitor activities within a Local Area Network (LAN) and identify potentially suspicious behaviour.

The system uses a Windows-based monitoring agent to collect system and network activity. The collected information is sent to a centralized Django backend, where it is processed and stored in a PostgreSQL database.

The main objective is to help organizations monitor internal network activities and improve visibility into potential insider threats.
- System Activity Monitoring: Collects information about system activities on Windows machines.
- Network Activity Monitoring: Tracks network connections and related activity.
- Centralized Monitoring: Sends collected information to a centralized backend.
- Risk Score Calculation: Assigns risk scores using predefined detection rules.
- Suspicious Activity Identification: Flags activities that cross the configured risk threshold.
- Database Management: Stores monitoring records in PostgreSQL.
- REST API: Uses Django REST Framework for communication between the monitoring agent and backend.
Component	Technology
Backend	Python, Django
API	Django REST Framework
Database	PostgreSQL
Monitoring Agent	Python
System Monitoring	psutil
HTTP Communication	Requests
Frontend	Frontend module in the repository
The project follows a centralized monitoring architecture.

Windows System → Monitoring Agent → Data Processing → Django REST API → PostgreSQL Database → Dashboard
1. Monitoring Agent

The agent runs on Windows systems and collects system and network-related information.

2. Backend Server

The Django backend receives monitoring information through REST API endpoints and processes the incoming records.

3. Database

PostgreSQL stores user activity, event information, IP addresses, timestamps, risk scores, and suspicious activity status.

4. Frontend

The frontend module provides the interface for presenting monitoring information.
The current implementation uses a rule-based risk scoring mechanism.
Activity	Risk Score
System Monitoring Event	10
Network Connection	20
Non-private External Destination	+30
Invalid Destination	+20
Other Activity	30
An activity is marked as suspicious when its risk score reaches or exceeds 50.

These rules are configurable and can be extended as the project develops.
The project uses PostgreSQL.

The main monitoring model is UserActivity.

It stores information such as:
- Username
- Event type
- Source IP address
- Destination IP address
- Timestamp
- Risk score
- Suspicious activity status
The backend provides the following monitoring endpoint:
Method	Endpoint	Purpose
GET	/api/activities/	Retrieve monitoring records
POST	/api/activities/	Submit a new activity record
Follow these steps to run the project on your local machine.
Install the following software:
- Python 3.12
- Node.js and npm (for the frontend)
- PostgreSQL
- Git
- Visual Studio Code (recommended)
Verify the installations:
```
python --version
node --version
npm --version
git --version
```
First, make sure PostgreSQL is installed and its service is running.

Open PostgreSQL using pgAdmin or the PostgreSQL command line.

Create a database named:
```
CREATE DATABASE fypp_db;
```
If you are using the PostgreSQL command line, you can also create it using:
```
createdb -U postgres fypp_db
```
Remember your PostgreSQL username and password. You will need them when configuring Django.
Open a terminal inside the backend directory:
```
cd backend
```
Create a Python virtual environment:
```
python -m venv venv
```
Activate it on Windows:
```
venv\Scripts\activate
```
Install the project dependencies:
```
pip install -r requirements.txt
```
If a requirements.txt file is not included, install the required packages:
```
pip install django djangorestframework psycopg[binary] python-dotenv
```
Create a .env file inside the backend directory and configure your local database credentials:
```
SECRET_KEY=your_django_secret_key
DEBUG=True

DB_NAME=fypp_db
DB_USER=postgres
DB_PASSWORD=your_postgresql_password
DB_HOST=localhost
DB_PORT=5432
```
Use your own PostgreSQL password. Do not upload this file to GitHub.

Make sure your Django settings read these environment variables.
After configuring PostgreSQL, run:
```
python manage.py makemigrations
```
Then:
```
python manage.py migrate
```
These commands create the required database tables.

Create an admin account if needed:
```
python manage.py createsuperuser
```
Run:
```
python manage.py runserver
```
The backend will be available at:
```
http://127.0.0.1:8000/
```
The monitoring API endpoint is:
```
http://127.0.0.1:8000/api/activities/
```
You can test the API using a browser, Postman, or another API testing tool.
Open another terminal and navigate to the frontend directory:
```
cd frontend
```
Install the frontend dependencies:
```
npm install
```
Start the development server:
```
npm run dev
```
If the frontend uses a different start script, check the scripts section in its package.json file and use the corresponding command.

For example, a project configured with a start script can be started using:
```
npm start
```
Open another terminal.

Navigate to the agent directory:
```
cd agent
```
Create and activate a virtual environment:
```
python -m venv venv
venv\Scripts\activate
```
Install the required dependencies:
```
pip install psutil requests
```
Run the monitoring agent:
```
python agent.py
```
The agent communicates with the Django backend through the monitoring API.

Make sure the API URL configured in the agent points to the correct backend address.

For monitoring another computer on the same LAN, use the backend machine's LAN IP address instead of 127.0.0.1. Also ensure that the backend is configured to accept LAN connections and that the required firewall rules permit communication.
To run all components, open separate terminals.

Terminal 1 – Backend
```
cd backend
venv\Scripts\activate
python manage.py runserver
```
Terminal 2 – Frontend
```
cd frontend
npm install
npm run dev
```
Terminal 3 – Monitoring Agent
```
cd agent
venv\Scripts\activate
python agent.py
```
Terminal 4 – Database

Make sure your PostgreSQL service is running. You do not need to start a separate database server manually if PostgreSQL is already running as a Windows service.
- PostgreSQL must be running before starting the Django backend.
- Database credentials must match the local PostgreSQL configuration.
- Database migrations must be applied before using the application.
- The monitoring agent is currently designed for Windows systems.
- For monitoring multiple computers, configure the agent on each target machine and point it to the centralized backend.
- Do not commit .env, virtual environments, database backups, or other sensitive configuration files to GitHub.
- Advanced anomaly detection.
- Machine learning-based threat identification.
- Real-time suspicious activity alerts.
- Improved monitoring dashboard.
- Centralized monitoring of multiple endpoints.
- Detailed security reports and analytics.
Through this project, we worked with:
- Django backend development.
- REST API development and integration.
- PostgreSQL database management.
- Windows system and network monitoring.
- Python-based automation.
- Rule-based security analysis.
- Client-server communication.
The project is under active development. The backend and database integration have been implemented, while the monitoring agent and remaining application components are being developed further.
GitHub: https://github.com/YashRaj-007256/LAN-Insider-Threat-Detection-System
Developed as a Final Year Project
Computer Science and Engineering

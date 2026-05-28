# HoneyShield 🛡️

**Proactive Cyber Defense System using Honeypot and Honeytoken Deception Techniques**

RV University — Network Security Project

---

## What is HoneyShield?

HoneyShield is a full-stack cyber deception framework that:
- Detects SQL injection, directory traversal, command injection, and XSS attacks
- Silently redirects attackers to a fake corporate admin panel (honeypot)
- Plants instrumented honeytoken files to detect insider threats
- Logs all attack telemetry to a SQLite database
- Sends real-time email alerts to the administrator
- Displays live threat intelligence on a React dashboard

---

## System Architecture

| Component | Technology | Port |
|---|---|---|
| Traffic Interceptor | Flask (Python) | 5000 |
| Honeypot Server | Flask (Python) | 5001 |
| React Dashboard | React + Chart.js | 5173 |
| Database | SQLite | — |
| Alerts | Gmail SMTP | — |

---

## Setup Instructions

### 1. Install dependencies
```bash
pip3 install flask flask-cors requests python-dotenv openpyxl
```

### 2. Configure environment
Create a `.env` file in the project root:
ALERT_EMAIL = xxx@gmail.com
EMAIL_PASSWORD = xxx

### 3. Generate honeytoken files
```bash
python3 honeytokens/generator.py
```

### 4. Start all services
```bash
# Terminal 1
python3 honeypot/honeypot_server.py

# Terminal 2
python3 interceptor/app.py

# Terminal 3
cd dashboard && npm install && npm run dev
```

### 5. Open in browser
- Login portal: http://localhost:5000
- Dashboard: http://localhost:5173

---

## Demo Attack Simulation

| Attack | Input |
|---|---|
| SQL Injection | `' OR 1=1 --` in username field |
| Directory Traversal | `http://localhost:5000/files?path=../../../etc/passwd` |
| Command Injection | `http://localhost:5000/search?q=hello;cat+/etc/passwd` |
| Honeytoken trigger | `http://localhost:5000/honeytoken-triggered?file=HR_salary&id=demo` |

---

## Project Structure
HoneyShield/
├── interceptor/        # Flask traffic interceptor + attack detector
├── honeypot/           # Fake admin panel server
├── honeytokens/        # Honeytoken file generator
├── logger/             # SQLite logging module
├── alerts/             # Email + Telegram alert dispatcher
├── dashboard/          # React live monitoring dashboard
└── database/           # SQLite database (auto-created)

---

## Tech Stack

Python · Flask · SQLite · React · Chart.js · Axios · Vite · openpyxl · python-dotenv

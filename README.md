# Smart Real-Time Monitoring & Inspection App

A full-stack operational monitoring, digital inspection, defect/issue tracking, real-time alerting, and analytics platform built with **React + Vite + Tailwind CSS + Recharts + Leaflet** and **Python + Flask + Flask-SocketIO + SQLAlchemy + PostgreSQL**.

---

## Key Features

- **Role-Based Access Control (RBAC)** enforced in both backend API endpoints and frontend navigation:
  - **ADMIN**: Full platform control (users, roles, locations, assets, inspection templates, inspection assignments, thresholds, alerts, system settings).
  - **INSPECTOR**: Execute assigned inspections, complete Pass/Fail/N/A checklists (with mandatory remarks on Fail), upload photographic evidence, report/update issues, acknowledge alerts.
  - **VIEWER**: Read-only access to dashboards, live monitoring, inspection history, alerts, and reports/exports.
- **Authentication & Security**: JWT access tokens with server-side token blocklist on logout, Werkzeug password hashing, admin-controlled/restricted registration (`VIEWER` only), password reset flow, magic-byte + extension validation for image uploads, and environment-driven secrets.
- **Live Telemetry & Sensor Simulation**:
  - Real-time temperature, humidity, and pressure monitoring via **Flask-SocketIO**.
  - Built-in **DEMO / SIMULATED DATA** generator (clearly labeled in payloads and UI) when physical IoT hardware is unavailable.
  - Ready for physical IoT integration via `POST /api/monitoring/ingest` (API key or JWT) and `MQTTAdapter`.
  - Configurable warning & critical thresholds that automatically persist alerts in PostgreSQL and push live notifications to connected clients.
- **Digital Inspections**: Reusable checklist templates, scheduled/in-progress/completed/overdue tracking, save-draft progress, mandatory remarks on `Fail`, and image evidence uploads.
- **Issue & Defect Management**: Report issues standalone or from inspections, assign personnel, track severity (`Low`–`Critical`) and status (`Open`–`Closed`), highlight critical/overdue items, attach photos, and audit every change in `issue_history`.
- **Reports & Analytics**: Daily, Weekly, Monthly, Failed Inspection, Issue Summary, Monitoring History, and Inspector Performance reports with interactive Recharts visualizations plus **PDF** (ReportLab) and **CSV** exports.
- **Interactive Location Map**: Leaflet geographic facility map colored by live asset monitoring health.

---

## Demo Login Credentials

| Role | Email | Username | Password |
| :--- | :--- | :--- | :--- |
| **ADMIN** | `admin@smartmonitor.io` | `admin` | `Admin@123` |
| **INSPECTOR** | `inspector1@smartmonitor.io` | `inspector1` | `Inspector@123` |
| **INSPECTOR** | `inspector2@smartmonitor.io` | `inspector2` | `Inspector@123` |
| **VIEWER** | `viewer@smartmonitor.io` | `viewer` | `Viewer@123` |

---

## Project Structure

```text
Smart real-time monitoring and inspection app/
├── backend/
│   ├── app/
│   │   ├── auth/            # RBAC decorators & current-user resolution
│   │   ├── models/          # 14 normalized PostgreSQL tables + TokenBlocklist + SystemSetting
│   │   ├── routes/          # Flask REST API blueprints & Swagger /api/docs
│   │   ├── services/        # Simulator, alerts, ReportLab PDF/CSV, uploads, seeding
│   │   ├── sockets/         # Flask-SocketIO connection & live event handlers
│   │   ├── config.py
│   │   └── extensions.py
│   ├── migrations/          # Alembic / Flask-Migrate database migrations
│   ├── tests/               # pytest automated test suite
│   ├── requirements.txt
│   ├── run.py
│   └── wsgi.py
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable UI badges, modals, stat cards, Leaflet map
│   │   ├── context/         # AuthContext & SocketContext
│   │   ├── layouts/         # Responsive dark-navy sidebar & top navbar
│   │   ├── pages/           # All 11+ application pages
│   │   ├── services/        # Axios JWT client
│   │   └── tests/           # Vitest + React Testing Library workflow tests
│   └── package.json
├── .env.example
├── docker-compose.yml
└── README.md
```

---

## Database Setup Instructions (PostgreSQL)

1. Ensure PostgreSQL 16+ is installed and running on port `5432`.
2. Create the application and test databases in PostgreSQL:
   ```sql
   CREATE DATABASE smart_monitoring_db;
   CREATE DATABASE smart_monitoring_test_db;
   ```
3. Copy `.env.example` to `.env` in the project root (or `backend/.env`) and update `DATABASE_URL`, `TEST_DATABASE_URL`, `SECRET_KEY`, and `JWT_SECRET_KEY`:
   ```env
   DATABASE_URL=postgresql+psycopg2://postgres:<YOUR_PASSWORD>@localhost:5432/smart_monitoring_db
   TEST_DATABASE_URL=postgresql+psycopg2://postgres:<YOUR_PASSWORD>@localhost:5432/smart_monitoring_test_db
   ```
4. Apply migrations and seed demonstration data:
   ```powershell
   cd backend
   .\.venv\Scripts\activate
   $env:FLASK_APP = "run.py"
   flask db upgrade
   flask seed
   ```

---

## Local Execution Instructions

### 1. Backend (Flask + Flask-SocketIO)
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python run.py
```
Backend API runs at `http://localhost:5000` (Swagger UI at `http://localhost:5000/api/docs`).

### 2. Frontend (React + Vite + Tailwind CSS)
```powershell
cd frontend
npm install
npm run dev
```
Frontend runs at `http://localhost:5173` (proxying `/api` and `/socket.io` to `http://localhost:5000`).

---

## Automated Testing

### Backend (`pytest`)
```powershell
cd backend
.\.venv\Scripts\pytest.exe -v
```

### Frontend (`vitest`)
```powershell
cd frontend
npm test
```

---

## API Documentation

Interactive OpenAPI 3.0 Swagger documentation is served directly by the backend at:
- **Swagger UI**: `http://localhost:5000/api/docs`
- **OpenAPI JSON**: `http://localhost:5000/api/docs/openapi.json`

Core endpoint groups:
- `/api/auth/*` — Login, restricted Viewer registration, logout token revocation, forgot/reset password, profile & password change
- `/api/users/*`, `/api/roles` — Admin user and role management
- `/api/locations/*`, `/api/assets/*` — Facility and equipment CRUD
- `/api/monitoring/live`, `/api/monitoring/history`, `/api/monitoring/ingest`, `/api/monitoring/simulate-cycle`, `/api/thresholds/*`
- `/api/templates/*`, `/api/inspections/*` — Templates, assignment, start, save, complete, evidence photo upload
- `/api/issues/*` — Defect tracking, assignment, photo upload, status audit history
- `/api/alerts/*`, `/api/notifications/*` — Real-time alert acknowledgement & user notification inbox
- `/api/reports/<type>`, `/api/reports/<type>/export?format=pdf|csv`
- `/api/dashboard/summary` — Live PostgreSQL KPIs, charts, and activity feed

---

## Physical IoT & MQTT Integration

When physical sensors are unavailable, `SensorSimulatorService` generates **DEMO / SIMULATED DATA** (`is_simulated: true`, `source_type: "SIMULATED"`). To integrate real IoT gateways:
1. Disable the simulator in `.env` (`ENABLE_SENSOR_SIMULATOR=false`) or via **Profile & Settings** (Admin).
2. Stream real readings to `POST /api/monitoring/ingest` with header `X-IoT-API-Key: <IOT_INGEST_API_KEY>`:
   ```json
   {
     "asset_tag": "AST-CH-101",
     "temperature": 24.6,
     "humidity": 49.2,
     "pressure": 101.4,
     "source_type": "API",
     "is_simulated": false
   }
   ```
3. Or extend `MQTTAdapter` in `backend/app/services/sensor_simulator.py` with `paho-mqtt` using `MQTT_ENABLED=true`.

---

## Production Deployment

1. Set `FLASK_ENV=production`, strong random `SECRET_KEY` and `JWT_SECRET_KEY`, and managed PostgreSQL `DATABASE_URL`.
2. Build frontend static assets:
   ```powershell
   cd frontend
   npm run build
   ```
3. Serve `frontend/dist` via Nginx/CDN and run the backend with a production WSGI/ASGI server or the provided `docker-compose.yml`:
   ```bash
   docker compose up --build -d
   ```

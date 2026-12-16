# Smart Campus — Intelligent Timetable & Resource Scheduling Agent

A full-stack **Multi-Department Campus Timetable, Faculty & Classroom Availability, and AI Assistant** platform built for **Vignan's Foundation for Science, Technology and Research (VFSTR)** (Academic Year 2026–27, Semester I, effective `17-08-2026`).

It combines a **Django REST Framework** backend, a **React + Vite + Tailwind CSS** single-page application, an automated **Schedule Clash & Substitution Engine**, and a **Groq-powered Timetable RAG AI Assistant ("Campus AI")**.

---

## Key Features

- **Live Campus Dashboard**: Real-time period status, faculty & classroom availability counters, and multi-department overview across **44 sections**, **217 faculty/staff members**, and **46 physical classrooms & computing labs**.
- **Faculty Availability Tracker**: Query live or period-specific faculty schedules, free/busy status, and teaching allocations across departments (`AIML`, `CS`, `DS`, `CSBS`, `IoT`, `BS(DS)`, `M.Sc(DS)`, `M.Tech`).
- **Classrooms & Labs Tracker**: Inspect room occupancy, shared-lab indicators (`is_shared`), and common free-slot discovery (`/api/v1/scheduling/common-slots/`).
- **Interactive Timetable Matrix**: View structured weekly timetables by **Academic Section**, **Faculty Member**, or **Classroom / Lab** across the 8 standard VFSTR periods (`08:15` – `16:05`).
- **Admin Governance Portal**:
  - **Schedule Exceptions**: Cancel, reschedule, or override sessions on specific dates.
  - **Faculty Class Swaps**: Validate and manage same-class or cross-class mutual schedule swaps.
  - **Substitution Engine**: Discover conflict-free eligible substitute faculty for absent instructors.
  - **Timetable Clash Detection**: Scan, summarize, and resolve double-bookings across faculty, sections, and rooms.
  - **Audit Logs**: Track administrative modifications for governance and traceability.
- **Campus AI Assistant (RAG)**: Natural-language Q&A backed by database retrieval (`TimetableRAGService`) and Groq LLM (`qwen/qwen3.8-27b` by default) with fuzzy faculty matching, section/subject lookup, and live availability evaluation.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.11, Django 5.1+, Django REST Framework, SimpleJWT, CORS Headers, Gunicorn |
| **Frontend** | React 18, Vite 5, Tailwind CSS 3, Lucide React |
| **AI / RAG** | Groq API (`groq` SDK, default model `qwen/qwen3.8-27b`) + Structured DB Retrieval |
| **Database** | SQLite (`backend/db.sqlite3` default for local/Render) or MySQL 8.4 LTS (via Docker) |
| **Cache / Async** | Redis 7 + Celery 5.4+ (configured in `docker-compose.yml`) |
| **Deployment** | Render (`render.yaml` with prebuilt `frontend/dist` served by Django) & Docker Compose |

---

## Project Structure

```text
Time-table--intelligent-time-table-agent-/
├── backend/
│   ├── apps/
│   │   ├── academics/       # Departments, academic terms, sections, subjects
│   │   ├── faculty/         # Faculty & staff models and migrations
│   │   ├── resources/       # Classrooms, labs, seminar halls, resource blocks
│   │   ├── timetables/      # Timetable versions, entries, exceptions, swaps, clashes
│   │   ├── availability/    # Real-time slot resolution & availability engine
│   │   ├── scheduling/      # Common free-slot finder & clash detection service
│   │   ├── assistant/       # Campus AI NLP parsing & TimetableRAGService
│   │   ├── audit/           # Governance & audit log models
│   │   └── api_views.py     # REST API endpoints (/api/v1/...)
│   ├── config/              # Django settings, URLs, WSGI/ASGI entrypoints
│   ├── Dockerfile
│   ├── manage.py
│   ├── requirements.txt
│   └── schema.sql
├── frontend/
│   ├── dist/                # Prebuilt production SPA bundle served at /
│   ├── src/
│   │   ├── components/      # Dashboard, TimetableViewer, AdminDashboard, AIAssistantModal, etc.
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
├── data/                    # Verified raw/normalized timetable JSONs, CSVs & ingestion scripts
├── docs/                    # Data dictionary, import specification & Phase 1 verification report
├── .env.example             # Sample Groq API environment variables
├── docker-compose.yml       # MySQL 8.4 + Redis + Django backend stack
├── render.yaml              # One-click Render web service configuration
└── SOURCE_TIMETABLE_METADATA.txt
```

---

## Quick Start (Local Development)

### 1. Clone the Repository

```bash
git clone https://github.com/kotapatijyothsna/Time-table--intelligent-time-table-agent-.git
cd Time-table--intelligent-time-table-agent-
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` in the project root (or inside `backend/`) and set your Groq API key if using Campus AI:

```bash
cp .env.example .env
```

```env
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=qwen/qwen3.8-27b
```

### 3. Run the Backend (Django + SQLite)

The repository includes a pre-populated `backend/db.sqlite3` database and a prebuilt `frontend/dist/` bundle, so you can start the unified app immediately:

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

Visit **`http://localhost:8000`** to access the full application.

### 4. Run the Frontend Dev Server (Optional, for UI Development)

For hot-module reloading during frontend development, run Vite in a second terminal (proxies `/api` requests to `http://localhost:8000`):

```bash
cd frontend
npm install
npm run dev
```

Vite runs at **`http://localhost:5173`**. To update the production bundle served by Django:

```bash
npm run build
```

---

## Docker Setup (MySQL 8.4 + Redis + Django)

To run the backend with MySQL 8.4 and Redis using Docker Compose:

```bash
docker compose up --build
```

This starts:
- `smart_campus_mysql` (MySQL 8.4 on port `3306`, initialized with `backend/schema.sql`)
- `smart_campus_redis` (Redis 7 Alpine on port `6379`)
- `smart_campus_backend` (Django on port `8000` with `DB_ENGINE=mysql`)

---

## Deployment on Render

`render.yaml` is configured for one-click deployment on Render (`main` branch, Python `3.11.9`):

- **Build Command:** `pip install -r backend/requirements.txt`
- **Start Command:** `cd backend && gunicorn config.wsgi:application --bind 0.0.0.0:$PORT`
- **Environment Variables:** Set `GROQ_API_KEY` in the Render dashboard (`GROQ_MODEL` defaults to `qwen/qwen3.8-27b`).

Django serves the prebuilt React SPA from `frontend/dist/index.html` and static assets under `/assets/`.

---

## API Overview

All REST endpoints are mounted under `/api/v1/`:

| Category | Endpoints |
| :--- | :--- |
| **Metadata** | `GET /api/v1/academics/departments/`, `GET /api/v1/timetables/periods/`, `GET /api/v1/resources/all/`, `GET /api/v1/faculty/all/` |
| **Availability** | `GET /api/v1/availability/current/`, `GET /api/v1/availability/live-dashboard/`, `GET /api/v1/availability/faculty/`, `GET /api/v1/availability/resources/` |
| **Scheduling** | `GET /api/v1/scheduling/common-slots/` |
| **Timetables** | `GET /api/v1/timetables/sections/`, `GET /api/v1/timetables/sections/<uuid>/`, `GET /api/v1/timetables/faculty/<uuid>/`, `GET /api/v1/timetables/resources/<uuid>/`, `GET /api/v1/timetables/entries/search/` |
| **Exceptions & Substitutions** | `GET/POST /api/v1/timetables/exceptions/`, `DELETE /api/v1/timetables/exceptions/<uuid>/`, `GET /api/v1/timetables/substitutions/eligible-faculty/` |
| **Class Swaps** | `GET/POST /api/v1/timetables/swaps/`, `POST /api/v1/timetables/swaps/validate/`, `PATCH /api/v1/timetables/swaps/<uuid>/status/`, `DELETE /api/v1/timetables/swaps/<uuid>/` |
| **Clash Detection** | `GET /api/v1/timetables/clashes/summary/`, `GET /api/v1/timetables/clashes/`, `POST /api/v1/timetables/clashes/scan/`, `POST /api/v1/timetables/clashes/<uuid>/resolve/` |
| **Audit & AI** | `GET /api/v1/audit/logs/`, `POST /api/v1/assistant/query/` |

---

## Verification & Testing

Run the verification and test scripts inside `backend/`:

```bash
cd backend
python manage.py test
python verify_all.py
python verify_all_master_requirements.py
```

Additional documentation is available in [`docs/`](docs/):
- [`docs/data_dictionary.md`](docs/data_dictionary.md) — Relational schema & field definitions
- [`docs/import_specification.md`](docs/import_specification.md) — Excel timetable extraction & safety rules
- [`docs/verification_report.md`](docs/verification_report.md) — Phase 1 ingestion verification statistics

<div align="center">

# 🏥 MediLink

### Smart Healthcare Management & Emergency Response Platform

*A modern healthcare ecosystem connecting hospitals, doctors, patients, ambulance providers, laboratories, pharmacies, and blood banks.*

![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8.2-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-4.3-06B6D4?logo=tailwindcss&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Realtime-010101?logo=socketdotio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

**[🌐 Live Web App](https://medi-link-neon.vercel.app/)** · **[⚙️ Live REST API](https://medilink-zle8.onrender.com)** · **[📦 Source Code](https://github.com/akash17-abhi/MediLink)**

</div>

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [The Problem](#-the-problem)
3. [Key Features](#-key-features)
4. [AI & Geospatial Engines](#-ai--geospatial-engines)
5. [System Architecture](#-system-architecture)
6. [Technology Stack](#-technology-stack)
7. [Database Design](#-database-design)
8. [Project Structure](#-project-structure)
9. [Getting Started](#-getting-started)
10. [API Overview](#-api-overview)
11. [Testing & Verification](#-testing--verification)
12. [Deployment](#-deployment)
13. [Limitations](#-limitations)
14. [Roadmap](#-roadmap)
15. [Team](#-team)

---

## 🌟 Overview

MediLink is a cloud-native platform that closes the information gap between **citizens, ambulances, and hospitals**. It gives:

- 🚑 **Anyone** a one-click, login-free 108 ambulance request with automatic GPS capture
- 🛏️ **Everyone** live ICU / ER / General bed visibility across 29+ hospitals
- 🧠 **Patients** AI-assisted routing to the right medical specialty
- 🧾 **Patients** digital OPD passes, ABDM-ready health cards, and e-Prescriptions
- 🏨 **Hospitals** a command console for beds, ambulance fleet, triage queue, and OPD
- 🗺️ **Platform admins** pan-India telemetry, facility onboarding, and RBAC governance

> [!IMPORTANT]
> MediLink's AI is a **routing and decision-support assistant**, not a diagnostic tool. It never replaces a licensed physician. For life-threatening emergencies, **call 108 immediately.**

---

## ❗ The Problem

| # | Pain point | Who it hurts |
|---|---|---|
| 1 | No real-time ICU / ER bed visibility outside hospital intranets | Families, ambulances |
| 2 | Siloed hospital software (beds, OPD, rosters, billing) | Hospital staff |
| 3 | Ambulance dispatch via stressed phone relays, no GPS capture | Patients |
| 4 | Laypeople pick the wrong department for their symptoms | Patients |
| 5 | Paper token queues, cross-infection risk, lost tokens | Patients, OPD |
| 6 | Logins and OTPs block bystanders during emergencies | Bystanders |
| 7 | Prior prescriptions and blood group data stay on paper | Patients |
| 8 | No metro-wide saturation view for district vs. tertiary care | Health administrators |

---

## ✨ Key Features

MediLink serves **four role-based portals** from one codebase.

### 🌍 1. Public Discovery & Zero-Login 108 SOS Portal
- One-click ambulance dispatch with **browser GPS auto-detection**
- Severity selection; request lands on the receiving hospital's **Emergency Triage Board**
- Browse hospitals by metro city or GPS radius (5–150 km) and filter by specialty
- Run AI symptom triage **without creating an account**

### 🧑‍⚕️ 2. Patient Healthcare Portal
- **ABDM-interoperable Health Card** (MED-PT-XXXX) with blood group, allergies, emergency contacts
- **Slot-based OPD booking** with hospital, doctor, date, and time selection
- **Printable barcode Digital OPD Pass** (e.g., `TK-OPD-101`) with reporting desk and fee receipt, exportable as PDF
- **e-Prescriptions** (e-Rx) linked to appointments

### 🏨 3. Hospital Administrator Command Console
- **1-Click Bed Occupancy Simulator** for ICU / ER / General wards
- Granular **bed roster** with live status toggling
- **ALS / BLS ambulance fleet control** (Standby ↔ Dispatched)
- **Critical Emergency Triage Board** with live SOS queue
- Doctor duty toggling and **e-Rx issuance** from the OPD queue

### 🛡️ 4. Super Administrator Master Console
- **Facility directory** across 29+ hospitals with bed and ICU totals
- Onboard new facilities with **auto-provisioned admin logins**
- **User RBAC governance** table
- **Live telemetry**: API latency, Socket.IO status, metro-wide bed saturation

### 🔐 Security & Access
- Stateless **JWT Bearer** authentication with 401 session recovery on the client
- **Role-Based Access Control** for Patient, Hospital Admin, and Super Admin
- Email verification, OTP verification, and password recovery
- Werkzeug salted password hashing, CORS origin controls, HTTPS/TLS

---

## 🧠 AI & Geospatial Engines

MediLink's intelligence layer has two deterministic, low-latency engines.

### A. 3-Tier Hybrid Symptom Triage

Free-text symptoms are routed to one of **8 departments** through three tiers. Each tier runs only if the one above doesn't resolve the request.

```mermaid
flowchart TD
    IN["📝 Symptom text"] --> T1{"Tier 1: Emergency<br/>Override Matrix<br/>(16 red-flag keywords)"}
    T1 -- "Match" --> EM["🚨 Emergency Medicine<br/>confidence 0.95<br/>is_emergency = true"]
    T1 -- "No match" --> T2{"Tier 2: TF-IDF +<br/>Logistic Regression<br/>top probability ≥ 0.25?"}
    T2 -- "Yes" --> DEP["🏷️ Predicted department<br/>+ top-4 candidates"]
    T2 -- "No (terse / vague)" --> T3["Tier 3: Clinical lexicon<br/>(60+ keywords)"]
    T3 -- "Hits found" --> DEP2["🏷️ Best-matching department"]
    T3 -- "No hits" --> GM["🩺 General Medicine (default)"]
    EM --> D["⚠️ Non-diagnostic disclaimer<br/>attached to every response"]
    DEP --> D
    DEP2 --> D
    GM --> D
```

| Tier | Method | Purpose |
|---|---|---|
| **1. Override Matrix** | Deterministic keyword check | Life-threatening terms (e.g., `cardiac arrest`, `unconscious`, `choking`, `gasping`, `convulsion`) bypass statistics |
| **2. ML Classifier** | TF-IDF (unigrams + bigrams, 1,500 features, English stop-words) → Multinomial Logistic Regression (`C = 3.0`, `lbfgs`) | Calibrated probabilities across 8 departments, cached in RAM, **< 15 ms** inference |
| **3. Lexicon Fallback** | Curated 60+ keyword dictionary | Handles 1–2 word inputs before safely defaulting to General Medicine |

**Supported departments:** Cardiology · Orthopedics · General Medicine · Gastroenterology · Neurology · Dermatology · Pediatrics · Emergency Medicine

> 📊 **Honest evaluation:** With only 56 curated training narratives (7 per department), standalone holdout accuracy is **42.9%–53.2%** under 5-fold cross-validation. The production model is refit on the full corpus and wrapped in the 3-tier design, which is what delivers reliable routing for real-world phrasings. Growing the dataset is the top priority in the [Roadmap](#-roadmap).

### B. Haversine Smart Hospital Ranking

Hospitals are ranked on a **100-point Match Score** using great-circle distance and live capacity.

$$
a = \sin^2\!\left(\tfrac{\varphi_2-\varphi_1}{2}\right) + \cos\varphi_1\cos\varphi_2\,\sin^2\!\left(\tfrac{\lambda_2-\lambda_1}{2}\right), \qquad d = 2R\,\operatorname{atan2}\!\left(\sqrt{a},\sqrt{1-a}\right)
$$

with Earth radius $R = 6{,}371$ km.

**Standard score:** $\text{Score} = S_{prox} + S_{bed} + S_{spec} + S_{amb}$

**Emergency Mode:** $\text{Score}_{emg} = \min\!\left(100,\; 1.4\,S_{prox} + 1.2\,S_{bed} + S_{amb}\right)$

| Dimension | Max pts | Formula | Emergency Mode |
|---|:-:|---|---|
| 📍 **Proximity** `S_prox` | 40 | `max(0, 40 − 0.8 × distance_km)` | ×1.4 (fastest access) |
| 🛏️ **Beds** `S_bed` | 30 | `min(15, 1.5×ICU) + min(10, 1.0×ER) + min(5, 0.1×General)` | ×1.2 (ICU/Trauma focus) |
| 🩺 **Specialist** `S_spec` | 20 | 20 if an on-duty specialist matches the department | Dropped in Emergency Mode |
| 🚑 **Ambulance** `S_amb` | 10 | `min(10, 5 × available ALS/BLS units)` | Full weight |

Every result includes a plain-English **"Why This Hospital?"** summary, e.g. *"Located 4.2 km away. 3 ICU and 5 ER beds available. 2 standby ambulance(s) ready."*

---

## 🏗️ System Architecture

Frontend and backend are fully decoupled. They communicate only through **JSON REST APIs**, **JWT Bearer tokens**, and **Socket.IO** channels.

```mermaid
flowchart LR
    subgraph CLIENT["🖥️ Presentation Tier · Vercel Edge CDN"]
        direction TB
        P1["🌍 Public SOS & Discovery"]
        P2["🧑‍⚕️ Patient Portal"]
        P3["🏨 Hospital Admin Console"]
        P4["🛡️ Super Admin Console"]
    end

    subgraph SERVER["⚙️ Application Tier · Render (Gunicorn WSGI)"]
        direction TB
        API["Flask 3.1 REST API<br/>21 route blueprints"]
        SVC["Business & Intelligence Services<br/>Triage · Ranking · OPD · Dispatch · Email"]
        REPO["Repositories → SQLAlchemy ORM Models"]
        WS["Flask-SocketIO<br/>15 s live ward broadcasts"]
        API --> SVC --> REPO
    end

    subgraph DATA["🗄️ Persistence Tier"]
        DB[("PostgreSQL<br/>19 normalized 3NF tables<br/>23 Alembic migrations")]
        ML[/"symptom_classifier.joblib<br/>(cached in RAM)"/]
    end

    CLIENT -- "HTTPS · REST · JWT" --> API
    WS -. "WebSocket" .-> CLIENT
    REPO --> DB
    SVC --> ML
```

### 🚑 Emergency SOS Flow

```mermaid
sequenceDiagram
    autonumber
    actor Citizen as Citizen (no login)
    participant UI as Public SOS Portal
    participant API as Flask API
    participant RANK as Haversine Ranker
    participant DB as PostgreSQL
    participant HOS as Hospital Triage Board

    Citizen->>UI: Tap "Dispatch Ambulance"
    UI->>UI: Capture GPS (lat, lng) + severity
    UI->>API: POST SOS request
    API->>RANK: Rank hospitals (Emergency Mode, 1.4× proximity)
    RANK-->>API: Ranked list with live beds & ambulances
    API->>DB: Store emergency (Critical Priority)
    API-->>HOS: Socket.IO push to triage board
    API-->>UI: Dispatch confirmed
    HOS->>API: Update status → "2. Dispatched"
    API-->>UI: Live status sync
```

### Layered backend

```
Routes  →  Services  →  Repositories  →  ORM Models  (PostgreSQL)
  │            │
  │            └── SymptomService (3-tier triage)
  │            └── RecommendationService (Haversine ranker)
  │            └── EmailService (OTP & verification)
  └── Validators (Marshmallow) · JWT guards · RBAC decorators
```

---

## 🧰 Technology Stack

### Frontend
| Library | Version | Role |
|---|---|---|
| React & React DOM | 19.2 | Component-driven SPA across 4 portals |
| Vite | 8.2 | Fast dev server and tree-shaken Rollup builds |
| Tailwind CSS | 4.3 | Responsive glassmorphic medical UI |
| React Router DOM | 7.18 | Routing with `ProtectedRoute` guards |
| Axios | 1.19 | REST client with automatic JWT interceptor |
| Lucide React | — | Medical iconography |
| Recharts | — | Telemetry charts |
| **Maps** | — | **OpenStreetMap + Leaflet** |

### Backend
| Library | Version | Role |
|---|---|---|
| Python | 3.11 LTS | Runtime |
| Flask | 3.1.2 | Modular REST API |
| Gunicorn | 21.2 | Production WSGI workers |
| Flask-SQLAlchemy / SQLAlchemy | 3.1 / 2.0.43 | ORM |
| Alembic (Flask-Migrate) | 1.16 | Schema migrations |
| Flask-JWT-Extended | 4.7 | Stateless JWT auth |
| Flask-CORS | 6.0 | Origin controls |
| Marshmallow | 4.3 | Request validation |
| Flask-SocketIO | 5.5 | Real-time bed & SOS broadcasts |
| Flask-Mail | 0.10 | OTP and verification emails |
| Scikit-Learn · NumPy · Pandas · Joblib | 1.4+ · 1.3+ | ML triage pipeline |

### Database & DevOps
| Area | Tool |
|---|---|
| Database | **PostgreSQL** (production) · SQLite (local development) |
| Containers | Docker (multi-stage) · Docker Compose · Nginx |
| CI/CD | GitHub → Vercel (frontend) & Render (backend) |

---

## 🗄️ Database Design

The schema is **Third Normal Form (3NF)** with foreign-key integrity, soft-delete timestamps, and **19 SQLAlchemy models** across seven domains.

| Domain | Tables | What they hold |
|---|---|---|
| 🔑 **Identity & RBAC** | `users`, `roles`, `user_roles` | Email, hashed passwords, OTP/verification flags, M:N role assignments |
| 🏥 **Hospital & Capacity** | `hospitals`, `specializations`, `beds` | Registration codes, GPS lat/lng, 24×7 flags, live ICU/ER/General bed states |
| 👩‍⚕️ **Clinical Staff** | `doctors`, `doctor_schedules` | Qualifications, experience, fees, duty status, OPD time slots |
| 🧾 **Patient & EMR** | `patients`, `medical_records`, `laboratories` | ABDM code, blood group, allergies, emergency contacts, lab reports |
| 📅 **OPD & Pharmacy** | `appointments`, `prescriptions`, `medicines` | Booked slots, `TK-OPD-XXX` tokens, e-Rx diagnoses and dosages |
| 🚑 **Emergency & Fleet** | `ambulances`, `emergencies` | ALS/BLS registration, driver helpline, standby status, SOS GPS and severity |
| 💳 **Finance & Alerts** | `bills`, `payments`, `notifications` | Itemized invoices, payment audit logs, email and system alerts |

> 🧭 The full entity-relationship diagram (1:1, 1:N, M:N cardinalities) is in the project report, Figure 4.

---

## 📁 Project Structure

```
MediLink/
├── backend/
│   ├── app/
│   │   ├── __init__.py          # Flask application factory (ORM, JWT, CORS, Socket.IO)
│   │   ├── config.py
│   │   ├── extensions.py
│   │   ├── models/              # 19 SQLAlchemy ORM models
│   │   ├── routes/              # 21 REST blueprints
│   │   ├── services/            # symptom_service.py, recommendation_service.py, email_service.py, ...
│   │   └── validators/          # Marshmallow schemas
│   ├── ml/
│   │   ├── symptoms_dataset.csv     # 56 curated clinical narratives
│   │   ├── train_classifier.py      # TF-IDF + Logistic Regression training
│   │   └── symptom_classifier.joblib
│   ├── migrations/versions/     # 23 Alembic migrations
│   ├── seed.py                  # Pan-India hospital, bed, doctor, ambulance seeders
│   ├── seed_user_hospitals.py
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── services/api.js      # Axios client with JWT injection and 401 guard
│   │   ├── context/             # AuthContext
│   │   └── pages/               # Public, Patient, Hospital Admin, Super Admin portals
│   ├── vercel.json              # SPA routing
│   └── Dockerfile
└── docker-compose.yml           # Backend + Nginx-served frontend
```

> ℹ️ Folder names beyond those shown in the report are indicative. Check them against your repo before publishing.

---

## 🚀 Getting Started

### Prerequisites
- Python **3.11**
- Node.js **18+** and npm
- PostgreSQL **14+** (or SQLite for quick local runs)
- Docker Desktop *(optional, for containerized runs)*

### Option 1 · Run locally

**1. Clone the repository**
```bash
git clone https://github.com/akash17-abhi/MediLink.git
cd MediLink
```

**2. Backend**
```bash
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env              # set DATABASE_URL, JWT secret, mail settings
flask db upgrade                  # apply the 23 migrations
python seed.py                    # load hospitals, beds, doctors, ambulances
python ml/train_classifier.py     # (optional) regenerate the triage model
flask run                         # API on http://localhost:5000
```

**3. Frontend**
```bash
cd ../frontend
npm install
echo "VITE_API_URL=http://localhost:5000/api" > .env.local
npm run dev                       # app on http://localhost:5173
```

### Option 2 · Docker Compose

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend (Nginx) | http://localhost:80 |
| Backend API | http://localhost:5000 |

> 🔒 Never commit `.env` files or real credentials. The default seed data is for demonstration only.

---

## 🔌 API Overview

All protected endpoints require `Authorization: Bearer <token>`.

| Area | Method & endpoint | Purpose | Access |
|---|---|---|---|
| Health | `GET /` | Service status and version | Public |
| Reference | `GET /api/specializations` | List 31 clinical specialties | Public |
| Discovery | `GET /api/hospitals/recommend?lat=&lng=` | Ranked hospitals with match scores | Public |
| AI Triage | `POST /api/recommend/department` | Department prediction + disclaimer | Public |
| Auth | `POST /api/auth/login` | Issue JWT | Public |
| Patient | `GET /api/patient/*` | OPDs, ABDM profile, e-Rx | Patient |
| Hospital | `GET /api/hospital-admin/*` | Beds, fleet, triage board, OPD queue | Hospital Admin |
| Platform | `GET /api/admin/*` | Facilities, RBAC, telemetry | Super Admin |

**Real-time channels (Socket.IO):** live ward bed broadcasts every 15 seconds, and SOS status updates to the triage board and patient tracker.

---

## ✅ Testing & Verification

### Live production audit: 10 of 10 passed

| Check | Result |
|---|---|
| Frontend global CDN | 200 OK · sub-250 ms TTFB |
| Favicon asset | 200 OK |
| REST API gateway | 200 OK · 31 specialties |
| CORS headers | 200 OK · Vercel origin allowed |
| Hospital ranker | 200 OK · 14 facilities ranked |
| AI symptom classifier | 200 OK · sub-15 ms + disclaimer |
| Authentication engine | 200 OK · JWT issued |
| Patient records | 200 OK · OPDs, ABDM profile, e-Rx |
| Hospital admin console | 200 OK · 115 beds, fleet, triage |
| Super admin telemetry | 200 OK · 29 facilities · 12 ms latency |

### Functional, integration & RBAC tests: 14 of 14 passed

| ID | Module | Scenario | Result |
|---|---|---|:-:|
| T1 | Public grid | Kolkata, 30 km radius → ranked hospitals | ✅ |
| T2 | AI triage | "chest pain radiating to left arm" → Cardiology | ✅ |
| T3 | AI override | "unconscious patient heavy bleeding" → Emergency (95%) | ✅ |
| T4 | AI fallback | Blank or 1-word query → General Medicine | ✅ |
| T5 | Zero-login SOS | Guest dispatch with auto-GPS | ✅ |
| T6 | Auth guard | Mismatched passwords blocked client-side | ✅ |
| T7 | OPD guard | Guest "Book Doctor OPD" → sign-in modal | ✅ |
| T8 | OPD booking | 10:30 AM slot → token `TK-OPD-101` | ✅ |
| T9 | Digital pass | Barcode pass renders; PDF export | ✅ |
| T10 | Bed simulator | "+ Occupy 1 ICU" decrements live count | ✅ |
| T11 | Fleet control | Ambulance toggled On Duty; KPI 2 → 1 | ✅ |
| T12 | Triage queue | SOS "2. Dispatched" syncs both sides | ✅ |
| T13 | RBAC | Patient JWT on `/api/admin/facilities` → **403** | ✅ |
| T14 | Super admin | Onboard facility → admin credentials provisioned | ✅ |

---

## 🌐 Deployment

```mermaid
flowchart LR
    DEV["👩‍💻 git push main"] --> GH["GitHub"]
    GH -- "auto build" --> VER["▲ Vercel Edge CDN<br/>React SPA"]
    GH -- "auto deploy" --> REN["☁️ Render<br/>Gunicorn + Flask API"]
    REN --> PG[("PostgreSQL")]
    GH -. "Dockerfiles + compose" .-> SELF["🏢 Self-hosted<br/>hospital servers"]
```

- **Frontend:** Vercel Edge CDN with `vercel.json` SPA routing
- **Backend:** Render, Gunicorn WSGI, with the classifier preloaded at worker startup
- **Self-hosting:** multi-stage Dockerfiles and `docker-compose.yml` for private hospital servers

---

## ⚠️ Limitations

- **Decision support only.** Triage routes to departments and cannot replace examination or diagnosis.
- **Small training corpus.** 56 samples; scaling to thousands of anonymized notes will improve generalization.
- **Data freshness.** Bed counts depend on hospital admins updating them until automated HL7/FHIR hooks exist. Free-tier hosting may add cold-start delays.
- **Academic sandbox.** ABDM identifiers, payment receipts, and GPS telemetry run in demo mode and are not yet certified for commercial regulatory use.

---

## 🛣️ Roadmap

- [ ] **WebRTC tele-consultations**: encrypted peer-to-peer video for district and rural patients
- [ ] **IoT ambulance vitals (MQTT)**: stream SpO₂, blood pressure, and ECG to the receiving hospital
- [ ] **ABDM Sandbox bridge**: ABHA ID verification and consent managers
- [ ] **Multilingual voice triage**: Bengali, Hindi, Tamil, Telugu, and Marathi speech-to-text
- [ ] **Clinical NLP upgrade**: BioBERT / ClinicalBERT with explainability, plus HL7 FHIR sync with hospital ERP systems
- [ ] **Native mobile apps**: Android and iOS with push alerts, live ambulance tracking, and offline emergency dialing

---

## 👥 Team

Developed by final-year B.Tech students, **Department of Computer Science & Engineering (AI & ML)**, **Brainware University**, Kolkata.

| Name | Role |
|---|---|
| **Prasun Ghosh** | Team member |
| **Akash Sarkar** | Team member |
| **Devarghya Maji** | Team member |
| **Amit Pulai** | Team member |

**Supervisor:** Dr. Sandipan Biswas, Associate Professor, Dept. of CSE (AI), Brainware University

---

## 🙏 Acknowledgements

Built with the open-source work of the React, Vite, Tailwind CSS, Flask, SQLAlchemy, and Scikit-Learn communities. Health data standards referenced from the Ayushman Bharat Digital Mission (ABDM).

---

---

<div align="center">

**🚑 In an emergency, call 108 first. MediLink helps you find the right care faster.**

</div>

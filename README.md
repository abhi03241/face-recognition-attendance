<div align="center">

# Face Recognition Attendance System

A modern, AI-powered attendance tracking system using facial recognition technology.

**Author:** Abhishek Shukla

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Vue.js](https://img.shields.io/badge/Vue.js-3.5-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)](https://vuejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://github.com/abhi03241/face-recognition-attendance/blob/main/LICENSE)

</div>

---

## Overview

The **Face Recognition Attendance System** automates attendance tracking by using facial recognition to identify individuals. Users register with a photo, and the system extracts a 128-dimensional face encoding using deep learning. Subsequent attendance is marked by simply uploading or capturing an image — the system matches it against stored encodings and records attendance automatically.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Person Registration** | Register individuals with face images and personal details |
| **Face Recognition** | Identify persons from uploaded images with configurable tolerance |
| **Attendance Marking** | Mark attendance via face recognition or manually |
| **Duplicate Prevention** | Prevents marking attendance twice for the same person on the same day |
| **Attendance Reports** | View attendance by date range and export to CSV |
| **REST API** | Full-featured REST API with interactive Swagger documentation |
| **Real-time Stats** | Dashboard with live attendance statistics |

---

## Data Flow Diagram

The following diagram illustrates how data flows through the system — from user interaction to face processing and storage:

```mermaid
flowchart TD
    subgraph Frontend["🖥️ Frontend (Vue.js)"]
        A[User uploads face image] --> B[Vue.js App]
        C[User marks attendance] --> B
        D[User views reports] --> B
    end

    subgraph API["⚡ Backend (FastAPI)"]
        B -->|HTTP Request| E[API Router]
        E --> F{Route Handler}
        F -->|POST /face-recognition/upload| G[Person Service]
        F -->|POST /face-recognition/recognize| H[Face Recognition Service]
        F -->|POST /attendance/mark| I[Attendance Service]
        F -->|GET /attendance/*| I
        F -->|GET /persons/*| G
    end

    subgraph Processing["🧠 Face Processing Pipeline"]
        G --> J[Receive Image]
        H --> J
        J --> K[OpenCV Decode]
        K --> L[dlib Face Detection]
        L --> M[128-D Face Encoding Extraction]
    end

    subgraph Storage["🗄️ Database (PostgreSQL)"]
        M -->|Store encoding| N[(name table)]
        M -->|Store encoding vector| O[(encoding table)]
        J -->|Store raw image| P[(images table)]
        I -->|Record attendance| Q[(attendance table)]
        H -->|Compare with stored encodings| O
    end

    subgraph Response["📤 Response"]
        N --> R[Return person details]
        O -->|Match found| S[Return identified person]
        Q --> T[Return attendance record]
        R --> B
        S --> B
        T --> B
    end

    style Frontend fill:#ede9fe,stroke:#8b5cf6,color:#1c1917
    style API fill:#dbeafe,stroke:#3b82f6,color:#1c1917
    style Processing fill:#fef9c3,stroke:#eab308,color:#1c1917
    style Storage fill:#dcfce7,stroke:#22c55e,color:#1c1917
    style Response fill:#fee2e2,stroke:#ef4444,color:#1c1917
```

### Data Flow Steps

| Step | Action | Details |
|------|--------|---------|
| 1 | **Image Upload** | User uploads a face image via the Vue.js frontend |
| 2 | **API Processing** | FastAPI receives the image and routes it to the appropriate service |
| 3 | **Face Detection** | OpenCV decodes the image, dlib detects face locations |
| 4 | **Encoding Extraction** | A 128-dimensional face encoding vector is extracted using a deep learning model |
| 5 | **Storage/Comparison** | For registration: encoding is stored in PostgreSQL. For recognition: encoding is compared against all stored encodings using Euclidean distance |
| 6 | **Match Result** | If the distance is below the tolerance threshold (default: 0.6), a match is returned |
| 7 | **Attendance Record** | Attendance is recorded with timestamp and duplicate prevention |

---

## Entity-Relationship Diagram

The database schema consists of 4 tables with the following relationships:

```mermaid
erDiagram
    name {
        uuid id PK "UUID primary key"
        varchar first_name "First name"
        varchar last_name "Last name"
        varchar full_name "Full name"
        timestamp date_created "Registration date"
    }

    encoding {
        uuid id PK "UUID primary key"
        uuid person_id FK "References name.id"
        jsonb face_encoding "128-D face encoding vector"
        timestamp date_create "Encoding creation date"
    }

    images {
        uuid id PK "UUID primary key"
        uuid person_id FK "References name.id"
        bytea image "Raw face image binary"
        timestamp data_created "Image upload date"
    }

    attendance {
        uuid id PK "UUID primary key"
        uuid person_id FK "References name.id"
        timestamp timestamp "Attendance timestamp"
    }

    name ||--o{ encoding : "has face encodings"
    name ||--o{ images : "has face images"
    name ||--o{ attendance : "has attendance records"
```

### Table Descriptions

| Table | Purpose | Key Fields |
|-------|---------|------------|
| **name** | Stores person identity information | `id` (UUID PK), `first_name`, `last_name`, `full_name` |
| **encoding** | Stores 128-dimensional face encoding vectors as JSONB | `person_id` (FK), `face_encoding` (JSONB) |
| **images** | Stores raw face images as binary data | `person_id` (FK), `image` (BYTEA) |
| **attendance** | Records attendance with timestamps | `person_id` (FK), `timestamp` |

### Relationships

- **One person** can have **multiple face encodings** (for better recognition accuracy)
- **One person** can have **multiple face images** (original + updates)
- **One person** can have **multiple attendance records** (one per day)
- All child tables use **cascade delete** — deleting a person removes their encodings, images, and attendance

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     CLIENT (Browser)                        │
│                  Vue.js 3 + TypeScript                      │
│                    localhost:5173                            │
└─────────────────────────┬───────────────────────────────────┘
                          │ HTTP (CORS)
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    API SERVER (FastAPI)                      │
│                     localhost:8000                           │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────────┐     │
│  │  Routes   │→│   Services   │→│   Repositories    │     │
│  │ /persons  │  │  PersonSvc   │  │  PersonRepo       │     │
│  │ /face-rec │  │  FaceRecSvc  │  │  EncodingRepo     │     │
│  │ /attend.  │  │  AttendSvc   │  │  AttendanceRepo   │     │
│  └──────────┘  └──────────────┘  └─────────┬─────────┘     │
│                                            │                │
│  ┌──────────────────────┐                  │                │
│  │  Face Recognition    │                  │                │
│  │  - OpenCV (decode)   │                  │                │
│  │  - dlib (detect)     │                  │                │
│  │  - face_recognition  │                  │                │
│  └──────────────────────┘                  │                │
└────────────────────────────────────────────┼────────────────┘
                                             │ psycopg v3
                                             ▼
┌─────────────────────────────────────────────────────────────┐
│                  DATABASE (PostgreSQL)                       │
│                   localhost:5432                             │
│  ┌────────┐  ┌──────────┐  ┌────────┐  ┌────────────┐     │
│  │  name  │←─│ encoding │  │ images │←─│ attendance │     │
│  └────────┘  └──────────┘  └────────┘  └────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| Python | 3.10+ | Core language |
| FastAPI | 0.115.12 | REST API framework |
| PostgreSQL | 18 | Database |
| psycopg | 3.3.4 | PostgreSQL driver (v3) |
| face_recognition | 1.3.0 | Face detection & recognition |
| OpenCV | 4.11.0.86 | Image processing |
| dlib | 19.24.9 | Face detection (HOG/CNN) |
| Pydantic | 2.12.5 | Data validation |
| Uvicorn | 0.34.3 | ASGI server |

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| Vue.js | 3.5.13 | UI framework |
| TypeScript | 5.8.3 | Type safety |
| Vite | 6.3.5 | Build tool |
| Vue Router | 4.6.4 | Client-side routing |

---

## API Endpoints

### Person Management
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/persons/` | Create a new person |
| `GET` | `/api/v1/persons/` | List all persons |
| `GET` | `/api/v1/persons/{id}` | Get person details |
| `PUT` | `/api/v1/persons/{id}` | Update person info |
| `DELETE` | `/api/v1/persons/{id}` | Delete a person |
| `GET` | `/api/v1/persons/{id}/image` | Get person's face image |
| `PUT` | `/api/v1/persons/{id}/image` | Update person's face image |

### Face Recognition
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/face-recognition/upload` | Register person with face image |
| `POST` | `/api/v1/face-recognition/recognize` | Identify a face from image |

### Attendance
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/attendance/mark` | Mark attendance manually |
| `POST` | `/api/v1/attendance/mark/face` | Mark attendance via face recognition |
| `GET` | `/api/v1/attendance/today` | Get today's attendance |
| `GET` | `/api/v1/attendance/date/{date}` | Get attendance by date |
| `GET` | `/api/v1/attendance/person/{id}` | Get person's attendance history |
| `GET` | `/api/v1/attendance/export/today` | Export today's attendance as CSV |
| `GET` | `/api/v1/attendance/export/date/{date}` | Export attendance by date as CSV |

---

## Quick Start

### Prerequisites

- Python 3.10+
- PostgreSQL 14+
- Node.js 18+
- cmake (for building dlib)

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/abhi03241/face-recognition-attendance.git
cd face-recognition-attendance
```

**2. Backend setup**
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**3. Database setup**
```bash
createdb facialRecognition
cp .env.example .env
# Edit .env with your PostgreSQL credentials
python database/run_migration.py
```

**4. Start the backend**
```bash
python backend/main.py
# API: http://localhost:8000
# Docs: http://localhost:8000/docs
```

**5. Frontend setup** (new terminal)
```bash
cd frontend/user-interface
npm install
npm run dev
# App: http://localhost:5173
```

---

## Project Structure

```
face-recognition-attendance/
├── backend/
│   ├── api/
│   │   ├── routes/
│   │   │   ├── persons.py          # Person CRUD endpoints
│   │   │   ├── face_recognition.py  # Face upload & recognition
│   │   │   └── attendance.py       # Attendance marking & reports
│   │   └── dependencies.py         # FastAPI dependency injection
│   ├── config/
│   │   └── settings.py             # Pydantic settings (loads .env)
│   ├── models/
│   │   └── schemas.py              # Request/response Pydantic models
│   ├── services/
│   │   ├── person_service.py       # Person business logic
│   │   ├── face_recognition_service.py  # Face encoding & matching
│   │   └── attendance_service.py   # Attendance tracking logic
│   ├── utils/
│   │   └── image_utils.py          # Image conversion utilities
│   └── main.py                     # FastAPI application entry point
├── database/
│   ├── repositories/
│   │   ├── base_repository.py      # Person, Encoding, Image repos
│   │   └── attendance_repository.py # Attendance data access
│   ├── db.py                       # Connection pool manager
│   ├── schema.sql                  # Database DDL (4 tables)
│   └── run_migration.py            # Migration script
├── frontend/
│   └── user-interface/
│       ├── src/
│       │   ├── components/         # Vue page components
│       │   ├── router/             # Vue Router config
│       │   ├── services/           # API client
│       │   └── App.vue             # Root component
│       └── package.json
├── .env.example                    # Environment template
├── requirements.txt                # Python dependencies
├── LICENSE                         # MIT License
└── README.md
```

---

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `DB_NAME` | `facialRecognition` | PostgreSQL database name |
| `DB_USER` | `postgres` | Database user |
| `DB_PASSWORD` | *(required)* | Database password |
| `DB_HOST` | `localhost` | Database host |
| `DB_PORT` | `5432` | Database port |
| `API_PREFIX` | `/api/v1` | API route prefix |
| `ALLOWED_ORIGINS` | `http://localhost:5173` | CORS allowed origins |
| `FACE_DETECTION_MODEL` | `hog` | `hog` (fast) or `cnn` (accurate) |
| `FACE_RECOGNITION_TOLERANCE` | `0.6` | Matching threshold (lower = stricter) |
| `MAX_UPLOAD_SIZE` | `10485760` | Max upload size in bytes (10MB) |

---

## How Face Recognition Works

1. **Registration** — A face image is uploaded. OpenCV decodes it, dlib detects the face location, and a 128-dimensional encoding vector is extracted using a deep learning model. This vector is stored in PostgreSQL as JSONB.

2. **Recognition** — A new image is uploaded. The same encoding process runs. The new encoding is compared against all stored encodings using **Euclidean distance**. If the distance is below the tolerance threshold (default: 0.6), the person is identified.

3. **Attendance** — Once identified, the system checks if attendance already exists for that person today. If not, a new attendance record is created with the current timestamp.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built by Abhishek Shukla**

</div>

---

Last updated: May 2025

---

Last updated: May 2026

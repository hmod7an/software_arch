# Smart IT Service Request and Support Ticket System
### WSiT – World Systems for Information Technology | Phase 1 MVP

A full-stack web application for submitting, tracking, and managing IT service requests. Built with React (Vite) on the frontend and FastAPI (Python) on the backend, persisted in SQLite via SQLAlchemy.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | React 18, Vite 5, React Router 6, Axios |
| Backend | FastAPI, Uvicorn (ASGI) |
| ORM | SQLAlchemy 2.0 |
| Validation | Pydantic 2.7 |
| Database | SQLite (file: `wsit_support.db`) |

---

## Prerequisites

- **Python** 3.11+ ([python.org](https://www.python.org))
- **Node.js** 18+ and **npm** ([nodejs.org](https://nodejs.org))

---

## Running the Backend

```bash
# 1. Navigate to the backend directory
cd smart-it-support-system/backend

# 2. (Recommended) Create and activate a virtual environment
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Start the development server
uvicorn main:app --reload --port 8000
```

The API will be available at **http://localhost:8000**  
Interactive docs (Swagger UI): **http://localhost:8000/docs**

> On first startup the database tables are created automatically and the default admin account is seeded.

---

## Running the Frontend

```bash
# 1. Navigate to the frontend directory
cd smart-it-support-system/frontend

# 2. Install dependencies
npm install

# 3. Start the Vite dev server
npm run dev
```

The application will be available at **http://localhost:5173**

---

## Default Admin Credentials

| Field | Value |
| :--- | :--- |
| Email | `admin@wsit.com` |
| Password | `admin123` |

---

## API Endpoint Summary

| Method | Endpoint | Auth Required | Role | Description |
| :--- | :--- | :---: | :--- | :--- |
| `POST` | `/customers/register` | No | — | Register a new customer account |
| `POST` | `/auth/login` | No | — | Login; returns mock token + user info |
| `POST` | `/tickets` | Yes | Customer | Submit a new service request ticket |
| `GET` | `/tickets/my` | Yes | Customer | List own tickets |
| `GET` | `/tickets` | Yes | Admin | List all tickets |
| `GET` | `/tickets/{ticket_id}` | Yes | Owner / Admin | Retrieve a single ticket |
| `PUT` | `/tickets/{ticket_id}/status` | Yes | Admin | Update ticket status |
| `PUT` | `/tickets/{ticket_id}/assign` | Yes | Admin | Assign a technician (sets status → in_progress) |
| `GET` | `/` | No | — | Health check |

### Authentication
Pass the token returned by `/auth/login` as an HTTP header on all protected requests:
```
Authorization: Bearer <token>
```

---

## Service Types

`CCTV` | `Networking` | `Maintenance` | `Smart Home` | `Access Control` | `Tech Support`

## Ticket Priorities

`low` | `medium` | `high` | `critical`

## Ticket Statuses

`open` → `in_progress` → `resolved` → `closed`

---

## Project Structure

```
smart-it-support-system/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── app/
│       ├── database/database.py
│       ├── models/models.py
│       ├── schemas/schemas.py
│       ├── routes/auth.py
│       ├── routes/tickets.py
│       ├── services/auth_service.py
│       └── services/ticket_service.py
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       ├── index.css
│       ├── api/client.js
│       ├── components/
│       │   ├── Navbar.jsx
│       │   └── StatusBadge.jsx
│       └── pages/
│           ├── LoginPage.jsx
│           ├── CustomerDashboard.jsx
│           ├── AdminDashboard.jsx
│           └── TicketDetails.jsx
├── docs/
│   └── SAD_V1.md
└── README.md
```

---

## Architecture

This system follows a **Layered REST API Architecture** documented using the **4+1 Architectural Model**. See [`docs/SAD_V1.md`](docs/SAD_V1.md) for the full Software Architecture Document including PlantUML diagrams for all architectural views.

# MEIL BRSR Hub – ESG Reporting Software

A centralized ESG (Environmental, Social and Governance) data management and reporting platform designed for **Megha Engineering & Infrastructures Limited (MEIL)** to collect, validate, consolidate, and report sustainability information in alignment with India's Business Responsibility and Sustainability Reporting (BRSR) framework.

---

## 📌 Project Overview

MEIL BRSR Hub is a web-based ESG reporting solution that helps organizations manage sustainability-related information across different organizational levels, including subsidiaries, business units, and projects.

The platform provides a structured workflow for collecting ESG data, uploading supporting evidence, reviewing submissions, managing vendor information, monitoring sustainability performance, and preparing BRSR reports.

It aims to reduce manual reporting efforts, improve data accuracy, strengthen accountability, and make ESG reporting more transparent and organized.

## 🎯 Project Objectives

- Centralize ESG data collection and management.
- Support reporting based on all nine BRSR principles.
- Enable project-level and organization-level ESG reporting.
- Provide evidence/document upload for ESG submissions.
- Implement role-based access and approval workflows.
- Support vendor ESG data collection and Scope 3 reporting.
- Provide dashboards and analytics for monitoring ESG performance.
- Generate structured reports for sustainability disclosure and assessment.

## ✨ Key Features

### 1. Role-Based Access Management
The platform supports five major user roles:

- **Group ESG Admin:** Manages organizational structure, reporting, consolidation, disclosures, and system-level activities.
- **BU Manager:** Reviews submissions, validates ESG information, and manages business-unit activities.
- **Site Operator:** Enters project-level ESG data and uploads supporting evidence.
- **Vendor:** Submits vendor-related ESG information and supporting documents.
- **Assurance Auditor:** Reviews ESG information, performs assessments, and records assurance opinions.

### 2. ESG Data Collection
- Collects ESG information at project and organizational levels.
- Supports reporting under BRSR Principles P1–P9.
- Provides structured data-entry forms.
- Supports submission validation and review workflows.

### 3. Evidence Management
- Supports uploading supporting documents.
- Associates evidence documents with ESG data.
- Supports document metadata and verification status.
- Uses file hashing to help identify duplicate documents in the backend.

### 4. Approval and Review Workflow
- Site Operators submit ESG information.
- BU Managers review and validate submissions.
- Managers can approve submissions or request corrections.
- Approved information can be used for higher-level consolidation.

### 5. ESG Analytics and Consolidation
- Provides dashboard and analytics modules.
- Supports consolidation from project to business unit, subsidiary, and group level.
- Includes sustainability KPI calculations and reporting support.

### 6. Vendor and Value Chain Management
- Supports vendor-related ESG data collection.
- Provides vendor submission and review workflows.
- Includes Scope 3-related data and allocation support.

### 7. BRSR Reporting
- Supports BRSR framework mapping.
- Includes disclosure and BRSR Core-related modules.
- Supports report generation and export formats such as PDF, CSV, JSON, and XML-style output.

### 8. Risk and Assurance Management
- Provides risk-management functionality.
- Supports assessment and assurance workflows.
- Maintains review and audit-related records.

---

## 🌱 BRSR Principles Covered

The platform is designed around the nine principles of the Business Responsibility and Sustainability Reporting framework.

| Principle | Description |
|---|---|
| P1 | Ethics, Transparency and Accountability |
| P2 | Sustainable Products and Services |
| P3 | Employee Well-being |
| P4 | Stakeholder Engagement |
| P5 | Human Rights |
| P6 | Environment |
| P7 | Responsible Public Policy Advocacy |
| P8 | Inclusive Growth and Equitable Development |
| P9 | Consumer Value and Responsibility |

---

## 🛠️ Technology Stack

### Frontend

- React.js 19
- Vite
- JavaScript
- Tailwind CSS 4
- React Router
- Axios
- Recharts
- React Leaflet
- Lucide React

### Backend

- Python
- Flask 3
- Flask-SQLAlchemy
- Flask-JWT-Extended
- Flask-CORS
- Marshmallow
- SQLAlchemy

### Database and Storage

- SQLite for local development
- MySQL 8 support
- MinIO / S3-compatible object storage support
- Local file storage fallback

### Additional Technologies

- Redis
- Celery
- NumPy
- Pandas
- Scikit-learn
- ReportLab
- OpenPyXL
- Pytest

---

## 🏗️ Project Architecture

The project follows a frontend-backend architecture.

```text
                 MEIL BRSR HUB
                       |
          +------------+------------+
          |                         |
     FRONTEND                   BACKEND
          |                         |
     React + Vite                Flask API
          |                         |
     React Router             API Routes
          |                         |
     UI Components             Business Logic
          |                         |
     API Services              SQLAlchemy ORM
          |                         |
       Axios                 Database Layer
          |                         |
          +------------+------------+
                       |
                Database / Storage
                       |
              SQLite / MySQL
              Local / MinIO Storage
```

### Main Project Structure

```text
MEIL_BRSR_REPORT_SOFTWARE/
│
├── MEIL_ESG_Frontend_v2/
│   └── meil-esg-frontend/
│       ├── public/
│       ├── src/
│       │   ├── components/
│       │   ├── pages/
│       │   ├── services/
│       │   ├── store/
│       │   ├── data/
│       │   └── lib/
│       ├── package.json
│       └── vite.config.js
│
├── MEIL_ESG_Backend/
│   └── meil-esg-backend/
│       ├── app/
│       │   ├── models/
│       │   ├── routes/
│       │   ├── schemas/
│       │   ├── services/
│       │   ├── security/
│       │   └── tasks/
│       ├── seeds/
│       ├── tests/
│       ├── docker/
│       ├── requirements.txt
│       └── run.py
│
├── IMPLEMENTATION_REPORT.md
├── INTEGRATION_GUIDE.md
├── QUICK_START.md
└── README.md
```

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Install the following software:

- Python 3.10 or compatible version supported by the dependencies
- Node.js and npm
- Git
- Visual Studio Code (recommended)

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd MEIL_BRSR_REPORT_SOFTWARE
```

### Step 2: Backend Setup

Open a terminal and navigate to the backend directory:

```bash
cd MEIL_ESG_Backend/meil-esg-backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Configure environment variables using the example file:

```powershell
Copy-Item .env.example .env
```

Initialize the demo data:

```bash
python -m seeds.run_seed
```

Start the Flask backend:

```bash
python run.py
```

Backend URL:

```text
http://localhost:5000
```

API Base URL:

```text
http://localhost:5000/api/v1
```

### Step 3: Frontend Setup

Open a second terminal and navigate to the frontend directory:

```bash
cd MEIL_ESG_Frontend_v2/meil-esg-frontend
```

Install dependencies:

```bash
npm install
```

Start the Vite development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

### Step 4: Open the Application

Open the following URL in your browser:

```text
http://localhost:5173
```

Make sure the backend and frontend servers are both running.

---

## 🔐 Demo Login Credentials

The backend seed script provides demo accounts for testing.

**Default demo password:** `Password123`

| Email | Role |
|---|---|
| r.kumar@meil.in | Group ESG Admin |
| v.singh@meil.in | BU Manager |
| s.naik@meil.in | Site Operator |
| anil@globallogistics.example | Vendor |
| a.rao@assurance.example | Assurance Auditor |

These credentials are for local demonstration only. Change or disable them before deploying the application in a production environment.

---

## 🔄 Application Workflow

The main ESG reporting workflow is:

```text
       Site Operator
             |
             v
      ESG Data Entry
             |
             v
     Evidence Upload
             |
             v
     Submit ESG Data
             |
             v
        BU Manager
             |
       Review Data
             |
       +-----+------+
       |            |
       v            v
    Approved    Correction
       |            |
       |       Resubmit Data
       v
   Group ESG Admin
       |
       v
   Data Consolidation
       |
       v
   BRSR Mapping
       |
       v
   Report Generation
       |
       v
   Assurance Review
```

Vendor submissions and assurance activities are also supported through their respective role-based modules.

---

## 🔌 Backend API Modules

The backend exposes REST API endpoints under `/api/v1`.

| Module | Purpose |
|---|---|
| Authentication | Login, registration, token refresh, logout |
| Organization | Organization hierarchy, projects, reporting periods |
| Submissions | ESG data submission and lifecycle |
| Documents | Evidence upload, listing, and download |
| Approvals | Submission review and approval |
| Vendors | Vendor information and submissions |
| Analytics | Dashboard, KPI trends, consolidation |
| Disclosures | BRSR disclosures and framework information |
| Assessments | Auditor workbench and assurance opinions |
| Reports | Report generation and export |
| Notifications | Notifications and reminders |
| Risk | ESG risk management |
| AI | AI-related service endpoints and integrations |

Example authentication endpoint:

```http
POST /api/v1/auth/login
```

Example request:

```json
{
  "email": "r.kumar@meil.in",
  "password": "Password123"
}
```

Example submission endpoints:

```http
GET  /api/v1/submissions
POST /api/v1/submissions
```

Example document endpoints:

```http
GET  /api/v1/documents
POST /api/v1/documents
```

Protected endpoints use authentication tokens and role/scope-based authorization where required.

---

## 🗄️ Database

The backend supports SQLite for simple local development and MySQL for a more production-oriented setup.

Major database areas include:

- User authentication and permissions
- Organization and project management
- BRSR framework and indicators
- ESG submissions and values
- Evidence documents
- Approval and audit records
- Vendor and value-chain information
- Emissions and calculations
- Risk management
- Assessment and assurance
- Reports and notifications
- BRSR disclosures

The backend uses SQLAlchemy ORM for database operations.

---

## 🧪 Testing and Build

### Frontend Production Build

```bash
npm run build
```

### Frontend Linting

```bash
npm run lint
```

### Backend Tests

From the backend directory:

```bash
pytest
```

---

## 🔒 Security Features

The backend includes:

- JWT-based authentication.
- Password hashing using Argon2 or bcrypt.
- Role-based access control.
- Project and organization scope checks.
- API rate limiting.
- File upload validation.
- SHA-256 file hashing and duplicate detection.
- Audit logging for important operations.

---

## ⚠️ Current Limitations and Development Notes

- Production deployment requires proper environment configuration, database setup, secure credentials, and testing.

---

## 🚀 Future Enhancements

- Complete frontend-backend integration across all modules.
- Advanced ESG analytics and predictive insights.
- Automated notifications and reminders.
- Integration with enterprise authentication systems.
- Cloud deployment and scalable storage.
- More comprehensive automated testing.
- Enhanced BRSR report validation and export capabilities.

---

## 👨‍💻 Development

Contributions and improvements can be made by extending the frontend components, backend API modules, database models, and reporting services.

Before submitting changes, run the frontend build and backend tests.

---

## 📄 Project Information

**Project Name:** MEIL BRSR Hub – ESG Reporting Software  
**Organization:** Megha Engineering & Infrastructures Limited (MEIL)  
**Domain:** Environmental, Social and Governance (ESG) Reporting  
**Reporting Framework:** Business Responsibility and Sustainability Reporting (BRSR)  
**Application Type:** Full-Stack Web Application  
**Frontend:** React.js + Vite  
**Backend:** Python + Flask  
**Database:** SQLite / MySQL  

---

*Built to support structured, transparent, and efficient ESG data management and BRSR reporting.*

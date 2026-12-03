# DataGuard AI — Intelligent Data Quality & Anomaly Detection

A full-stack final-year project starter with a React dark enterprise dashboard, FastAPI backend, PostgreSQL, dataset profiling, Isolation Forest anomaly detection, cleaning, drift comparison, and PDF reports.

## Requirements
- Windows 10/11
- Python 3.10+
- Node.js 18+
- PostgreSQL 14+
- Git (optional)

## 1. Configure PostgreSQL
Create a database named `dataguard`.
In pgAdmin Query Tool or psql:
```sql
CREATE DATABASE dataguard;
```
Copy `backend/.env.example` to `backend/.env` and update `DATABASE_URL` with your PostgreSQL username/password.

Example:
`postgresql+psycopg2://postgres:YOUR_PASSWORD@localhost:5432/dataguard`

## 2. Start backend (PowerShell)
```powershell
cd DataGuard-AI\backend
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
# Edit .env and set DATABASE_URL and a long SECRET_KEY
uvicorn app.main:app --reload
```
Backend: http://127.0.0.1:8000
Swagger API docs: http://127.0.0.1:8000/docs
Health check: http://127.0.0.1:8000/health

If `py` is not recognized, install Python from https://www.python.org/downloads/ and select **Add Python to PATH**. Restart PowerShell after installation.
If PowerShell blocks activation:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

## 3. Start frontend (second PowerShell)
```powershell
cd DataGuard-AI\frontend
npm install
Copy-Item .env.example .env
npm run dev
```
Open the URL Vite prints (usually http://localhost:5173).

## 4. Demo workflow
1. Register a user and sign in.
2. Open Upload Dataset and select `datasets/sample_customers.csv`.
3. Run analysis.
4. Review the quality score, profile, and anomaly list.
5. Download a cleaned CSV or PDF report.
6. Use Compare Datasets to compare the sample dataset with `datasets/sample_customers_current.csv`.

## Features
- JWT registration/login with bcrypt password hashing.
- CSV/XLSX upload with extension and size validation.
- Profiling: dimensions, missing values, duplicate rows, column types, numeric summaries.
- Quality score based on completeness, uniqueness, and validity indicators.
- Isolation Forest anomaly detection for numeric columns.
- Cleaning options: median/most-frequent imputation and duplicate removal.
- Dataset drift comparison using numeric KS tests and categorical distribution changes.
- PDF report download.
- PostgreSQL persistence for users, datasets, and analysis summaries.

## Project structure
```text
backend/app/
  main.py, config.py, database.py, models.py, schemas.py, security.py
  routers/ (auth, datasets, analysis, reports)
  services/ (profiling, anomaly, cleaning, drift, reporting)
frontend/src/
  App.jsx, api.js, components/, pages/, styles.css
datasets/
documentation/
```

## Important notes
- The project is a learning/demo system. Validate results before using cleaned data for business decisions.
- An anomaly is a review flag, not proof of an error. Do not automatically delete anomalies.
- The app stores dataset metadata and analysis summaries in PostgreSQL. Uploaded source files are stored locally in `backend/uploads/`.
- For production, add HTTPS, rate limiting, malware scanning, private object storage, audit logs, backups, stronger access policies, and a managed secret store.

# Deployment Guide

This section covers deploying all three services (Backend API, Model API, Frontend) on a single Linux VM or on separate VMs behind a reverse proxy. The primary method uses `systemd` and Nginx.

## Single-VM Deployment with systemd & Nginx
The production environment layout on the VM should be as follows:
```
/srv/baseball/
├── backend/               # git clone or scp
├── model/                 # git clone or scp
└── frontend/              # production build output
```

## Step-by-Step Deployment

**1. PostgreSQL (Production)**
Install PostgreSQL and create the database and user with a strong password. Store this password for the `DATABASE_URL`.

**2. Backend API Service**
Create a systemd service file `/etc/systemd/system/baseball-backend.service` that points to your virtual environment and runs uvicorn. The backend's production `.env` file must set `secure=True` on the auth cookie when running over HTTPS.

**3. Model API Service**
Create `/etc/systemd/system/baseball-model.service`. It is critical to set `--workers 1` for the Model API because the LightGBM model is loaded once into process memory; multiple workers would each load their own copy, multiplying RAM usage.

**4. Frontend Service**
For production, it's common to serve static files directly with Nginx as an alternative to a dedicated Node.js process. Copy the `frontend/build/client/` directory to a web-accessible location, like `/var/www/baseball/`, and configure Nginx to serve it.

**5. Nginx Reverse Proxy**
Configure Nginx to listen on port 80 and redirect to HTTPS. The configuration should proxy requests to the frontend service, and also proxy requests with the `/api/` prefix to the backend API after stripping the prefix.

**6. (Alternative) Docker**
A `Dockerfile` is provided for the frontend. The backend and model API can be containerized similarly with their own `Dockerfile`s.

## Database Initialization (First Deploy)
Before starting the services for the first time, run the database initialization and seeding scripts from the `backend/` directory:
```bash
python -m app.db.scripts.init_db   # create tables
python -m app.db.scripts.seed_players  # load 2024 MLB player stats
```

## Pre-Launch Checklist
- `SECRET_KEY` is a random 64-character string, not the example value.
- `secure=True` is set on cookies in `auth.py` (requires HTTPS).
- `FRONTEND_URL` in the backend `.env` matches the deployed domain.
- `VITE_API_URL` in the frontend `.env` points to the public API URL.
- PostgreSQL accepts connections only from localhost or a trusted CIDR.
- Model artifacts (`pa_model.txt`, `feature_names.csv`) are present in `model/simulation/`.
```

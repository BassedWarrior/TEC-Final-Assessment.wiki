# Backend API

The backend is a FastAPI application that handles authentication, serves player data, proxies the MLB schedule, and orchestrates game simulations. You can interact with it directly via its interactive Swagger UI at `http://localhost:8000/docs` once the service is running.

## Technology Stack
| Library | Purpose |
| :--- | :--- |
| **FastAPI** | Async web framework |
| **asyncpg** | Async PostgreSQL driver |
| **SQLAlchemy 2.0 (async)** | ORM + query builder |
| **python-jose** | JWT creation and verification |
| **passlib + argon2-cffi** | Argon2 password hashing |
| **slowapi** | Rate limiting |
| **httpx** | Async HTTP client for proxying |
| **pydantic v2** | Request/response schema validation |

## Project Structure

```
/backend
├── app
│   ├── config.py
│   ├── db
│   │   ├── base.py
│   │   ├── __init__.py
│   │   ├── scripts
│   │   │   ├── download_matches.py
│   │   │   ├── drop_db.py
│   │   │   ├── init_db.py
│   │   │   ├── __init__.py
│   │   │   ├── requirements.txt
│   │   │   ├── seed_lineups.py
│   │   │   └── seed_players.py
│   │   └── session.py
│   ├── __init__.py
│   ├── limiter.py
│   ├── main.py
│   ├── models
│   │   ├── __init__.py
│   │   ├── inning.py
│   │   ├── lineup.py
│   │   ├── match.py
│   │   ├── player.py
│   │   ├── simulation.py
│   │   ├── team.py
│   │   └── user.py
│   ├── routes
│   │   ├── auth.py
│   │   ├── __init__.py
│   │   ├── players.py
│   │   ├── schedule.py
│   │   └── simulations.py
│   ├── services
│   │   ├── __init__.py
│   │   ├── lineups.py
│   │   └── results.py
│   └── utils
│       ├── dependencies.py
│       ├── __init__.py
│       └── security.py
├── README.md
└── requirements.txt
```

## Core Environment Variables
Create a `.env` file based on `.env.example`. Key variables include:
- `DATABASE_URL`: PostgreSQL connection string.
- `SECRET_KEY`: A 64-character random string for JWT signing.
- `MODEL_API_URL`: URL where the Model API is running (`http://localhost:8001`).
- `FRONTEND_URL`: CORS allowed origin (e.g., `http://localhost:5173`).

## Running the Backend
From the `backend/` directory:
```bash
# Create and activate a virtual environment
python -m venv venv && source venv/bin/activate
# Install dependencies
pip install -r requirements.txt
# Copy and fill the .env file
cp .env.example .env
# Initialize the database and seed player data
python -m app.db.scripts.init_db
python -m app.db.scripts.seed_players
# Start the development server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
This will start the server at `http://0.0.0.0:8000`.
```

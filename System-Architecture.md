# System Architecture

The MLB Baseball Game Simulator is built on a microservices architecture, composed of four primary components that interact to deliver simulation results to the end-user.

## System Architecture Diagram

<img width="645" height="446" alt="ARCHITECTURE_DARK_DIAGRAM drawio" src="https://github.com/user-attachments/assets/9b3fc302-bb56-47a8-95a1-e470e5a5d542" />



## Component Breakdown
| Service | Technology Stack | Port | Location in Repo |
| :--- | :--- | :--- | :--- |
| **Frontend** | React Router v7, TypeScript, TailwindCSS v4 | 5173 | `/frontend/` |
| **Backend API** | FastAPI, asyncpg, SQLAlchemy 2.0 (async) | 8000 | `/backend/` |
| **Model API** | FastAPI, LightGBM | 8001 | `/model/model_api/` |
| **Database** | PostgreSQL 12+ | 5432 | — |

## Data Flow
1. **User Interaction:** The user interacts with the **proxy (nginx)** which serves the frontend, selecting players and submitting lineup cards.
2. **Request Handling:** The request is sent to the **Backend API** through nginx, which resolves player IDs to their stat arrays and proxies the simulation request to the Model API.
3. **Simulation:** The **Model API** (`/model/model_api/`) runs `N` Monte Carlo simulations using a LightGBM model trained on 2024–2025 Statcast data to predict the outcome of each plate appearance.
4. **Persistence & Delivery:** The **Backend API** aggregates the raw simulation output into averages, stores the results in **PostgreSQL**, and returns them to the frontend for display.
```

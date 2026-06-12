# Home

The **MLB Baseball Game Simulator** is an end-to-end platform that pairs a LightGBM-based Monte Carlo simulator with a full-stack web application. It allows users to browse the weekly MLB schedule, explore 2024 player statistics, build custom lineups, and run game simulations to generate win probabilities and per-inning stats. This project serves as the final assessment for our BSc in Computer Science and Technology at Tec de Monterrey, Campus Santa Fe.

## Team
- **Miguel Enrique Soria** (A01028033)
- **Jose Antonio Gonzalez Martinez** (A01028517)
- **Fausto de la Cuesta Jimenez Vallejo** (A01027988)
- **Valentina Gonzalez Hernandez** (A01784875)

## 🗺️ Quick Navigation
- **🏗️ System Architecture** – High-level diagrams and component interactions.
- **⚙️ Backend API** – FastAPI server, authentication, and database models.
- **💻 Frontend Web App** – React Router SPA for user interaction.
- **🤖 Machine Learning Model** – Detailed simulation engine and training pipeline.
- **🚀 Deployment Guide** – Systemd, Nginx, and Docker setup for production.
- **📊 Database Schema** – ER diagrams and key tables.
- **🔧 API Endpoints Reference** – Complete REST API documentation.

## Core Workflow
The platform processes a simulation request through the following four stages:
1. **Frontend**: Users select real MLB players from the 2024 stats database to build a lineup card, which is submitted to the backend.
2. **Backend API**: Resolves player IDs to their respective stat arrays, proxies the request to the Model API, and aggregates the results before storing them.
3. **Model API**: Runs `N` Monte Carlo simulations using a trained LightGBM model. Each simulation plays a complete 9-inning game, plate appearance by plate appearance.
4. **Results**: The win probability, per-inning averages, and aggregated hit, home run, and strikeout data are returned to the frontend for display.
```

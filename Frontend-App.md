# Frontend App

The frontend is a React Router v7 single-page application (SPA) that provides the user interface for browsing the schedule, exploring player stats, running simulations, and reviewing past results.

## Technology Stack
| Library | Purpose |
| :--- | :--- |
| **React 19** | UI framework |
| **React Router v7** | File-based routing |
| **TypeScript** | Static typing |
| **TailwindCSS v4** | Utility-first styling |
| **Recharts** | Win-probability and per-inning stat graphs |
| **Vite** | Build tool and dev server |

## Project Structure

```
/frontend
├── app
│   ├── api
│   │   ├── playerStats.ts
│   │   ├── schedule.ts
│   │   ├── simulate.ts
│   │   └── simulations.ts
│   ├── app.css
│   ├── components
│   │   ├── Graphs.tsx
│   │   ├── Layout
│   │   │   ├── index.tsx
│   │   │   ├── PageLayout.tsx
│   │   │   ├── SummaryBars.tsx
│   │   │   └── TopBar.tsx
│   │   └── Sidebar.tsx
│   ├── contexts
│   │   └── UserContext.tsx
│   ├── data
│   │   ├── game.ts
│   │   ├── mockData.ts
│   │   ├── mockPlayers.ts
│   │   ├── mockSimulations.ts
│   │   └── teamMeta.ts
│   ├── root.tsx
│   ├── routes
│   │   ├── dashboard.tsx
│   │   ├── history.tsx
│   │   ├── home.tsx
│   │   ├── login.tsx
│   │   ├── player_stats.tsx
│   │   ├── register.tsx
│   │   └── sandbox.tsx
│   ├── routes.ts
│   ├── styles
│   │   └── theme.css
│   └── utils
│       └── auth.ts
├── Dockerfile
├── package.json
├── package-lock.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── public
│   ├── favicon.ico
│   └── images
│       ├── bg-dashboard.jpg
│       ├── bg-history.jpg
│       ├── bg-login.jpg
│       ├── bg-player-stats.jpg
│       ├── bg-register.jpg
│       └── bg-sandbox.jpg
├── react-router.config.ts
├── README.md
├── src
│   └── utils
├── tsconfig.json
└── vite.config.ts
```

35 directories, 47 files

## Core Environment Variables
Create a `.env` file based on `.env.example`:
- `PORT`: The port for the dev server (e.g., `5173`).
- `VITE_API_URL`: The public URL the browser uses to reach the API (e.g., `http://localhost:8000`).
- `VITE_INTERNAL_API_URL`: The server-side URL for SSR loaders to reach the API, used when the backend is behind a proxy. It is read at runtime on the Node server.

## Running the Frontend
From the `frontend/` directory:
```bash
# Install dependencies
npm install
# Copy and configure the environment file
cp .env.example .env
# Start the development server with HMR
npm run dev
```
The application will be available at `http://localhost:5173`.
```

# API Reference

The backend API is organized into several functional route modules, all of which are mounted under the main ASGI application. You can explore and test all endpoints interactively via the generated Swagger UI at `/docs` once the service is running.

## Authentication Endpoints (`/auth`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/auth/register` | Registers a new user. Expects `email` and `password` in the request body. |
| `POST` | `/auth/login` | Authenticates a user and sets an httpOnly JWT cookie upon success. Expects `email` and `password`. |
| `POST` | `/auth/logout` | Clears the httpOnly JWT cookie to log the user out. |
| `GET` | `/auth/me` | Returns the user information for the currently authenticated user. |

## Players Endpoint (`/players`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/players/player-stats` | Returns a list of all players with their 2024 statistics. Supports query parameters for filtering by `team_name` and `position` (e.g., `?team=Yankees&position=P`). |

## Schedule Endpoint (`/schedule`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/schedule` | Retrieves the weekly MLB schedule. This endpoint acts as a proxy, fetching data from an external MLB stats API. |

## Simulations Endpoints (`/simulations`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/simulations/simulate` | The core simulation endpoint. Expects a payload containing `home_team_id`, `away_team_id`, `home_lineup` (array of player IDs), and `away_lineup`. Orchestrates the simulation and returns the result. |
| `GET` | `/simulations/history` | Returns a paginated list of past simulations for the authenticated user. |
| `GET` | `/simulations/dashboard` | Returns a list of recent public simulations, used for the public predictions dashboard. |
| `GET` | `/simulations/{match_id}` | Returns the detailed result of a single simulation, including its per-inning data and the lineups used. |

## Authentication & Authorization
- The API uses JWT tokens for authentication.
- Upon a successful login, the backend sets an **httpOnly cookie** containing the JWT. This cookie is automatically included in subsequent requests by the browser.
- Protected endpoints (like `/simulations/history`) will also accept the JWT via the standard `Authorization: Bearer <token>` header, though the cookie method is used by the frontend.
- The `get_current_user` dependency is used in route definitions to protect endpoints and retrieve the authenticated user's information.
```

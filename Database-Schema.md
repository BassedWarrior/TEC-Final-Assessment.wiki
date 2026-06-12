# Database Schema

The application uses PostgreSQL to persist user data, player statistics, and simulation results. The schema is managed by SQLAlchemy's declarative ORM models. The following are the three primary tables.

## Core Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    users {
        uuid id PK
        text email
        text hashed_pwd
        int token_version
    }
    players {
        uuid id PK
        int mlb_id
        text first_name
        text last_name
        text team_name
        text position
        float avg
        int hr
        int rbi
        int sb
        float obp
        float slg
        float ops
        int games_played
        int at_bats
        int runs
        int hits
        int doubles
        int triples
        int walks
        int strikeouts
        float war
    }
    matches {
        uuid id PK
        uuid user_id FK
        timestamp created_at
        uuid home_team_id FK
        uuid away_team_id FK
        uuid winner_team_id FK
        float win_probability
        int n_simulations
    }
    match_innings {
        uuid id PK
        uuid match_id FK
        int inning_num
        int home_runs_scored
        int away_runs_scored
    }
    match_lineups {
        uuid match_id FK
        uuid player_id FK
        int lineup_slot
        boolean is_home_team
    }

    users ||--o{ matches : "user_id"
    players ||--o{ matches : "home_team_id"
    players ||--o{ matches : "away_team_id"
    players ||--o{ matches : "winner_team_id"
    matches ||--o{ match_innings : "match_id"
    matches ||--o{ match_lineups : "match_id"
    players ||--o{ match_lineups : "player_id"
```

## Key Tables
- **`players`**: Stores the 2024 MLB player statistics. Data is seeded from CSV files via the `seed_players.py` script. The `mlb_id` is used as the unique identifier from the data source.
- **`users`**: Contains application user information. Passwords are hashed using the Argon2 algorithm before storage. The `token_version` field facilitates force-logout functionality by invalidating existing JWTs.
- **`matches`**: Stores the result of every completed simulation, linking to the user who ran it, the teams involved, and the final win probability. The `n_simulations` field records how many Monte Carlo iterations were performed.
- **`match_innings`**: Stores the per-inning run totals for each match, which are used to generate the inning-by-inning graphs displayed in the frontend.
- **`match_lineups`**: A junction table that stores the exact lineup of `player_id`s used for each simulation in a match, preserving the context for historical review.
```

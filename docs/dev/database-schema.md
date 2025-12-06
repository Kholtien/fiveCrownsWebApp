# Database Schema

## Overview

The database uses SQLite with a relational schema. Three main tables track games, players, and scores.

## Entity-Relationship Diagram

```
┌─────────────────┐
│     games       │
├─────────────────┤
│ id (PK)         │───┐
│ passphrase      │   │
│ created_at      │   │
│ current_round   │   │
│ status          │   │
└─────────────────┘   │
                      │
                      │ 1:N
                      │
                      ▼
              ┌─────────────────┐
              │    players      │
              ├─────────────────┤
              │ id (PK)         │───┐
              │ game_id (FK)    │   │
              │ name            │   │
              │ position        │   │
              └─────────────────┘   │
                                    │
                                    │ 1:N
                                    │
                                    ▼
                            ┌─────────────────┐
                            │     scores      │
                            ├─────────────────┤
                            │ id (PK)         │
                            │ player_id (FK)  │
                            │ round           │
                            │ points          │
                            │ created_at      │
                            └─────────────────┘
```

## Table Definitions

### games

Stores game session information.

```sql
CREATE TABLE games (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    passphrase TEXT NOT NULL UNIQUE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    current_round INTEGER DEFAULT 1,
    status TEXT DEFAULT 'active' CHECK(status IN ('active', 'completed'))
);

CREATE INDEX idx_games_passphrase ON games(passphrase);
```

**Columns:**
- `id`: Unique game identifier (auto-increment)
- `passphrase`: Unique string for joining the game (case-sensitive)
- `created_at`: Timestamp when game was created
- `current_round`: Current round number (1-11)
- `status`: Game state (`active` or `completed`)

**Indexes:**
- `idx_games_passphrase`: Fast lookups by passphrase

### players

Stores player information within a game.

```sql
CREATE TABLE players (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    game_id INTEGER NOT NULL,
    name TEXT NOT NULL,
    position INTEGER NOT NULL,
    FOREIGN KEY (game_id) REFERENCES games(id) ON DELETE CASCADE,
    UNIQUE(game_id, position)
);

CREATE INDEX idx_players_game_id ON players(game_id);
```

**Columns:**
- `id`: Unique player identifier (auto-increment)
- `game_id`: Reference to parent game
- `name`: Player's display name
- `position`: Player order in scoreboard (1-10)

**Constraints:**
- `FOREIGN KEY`: Cascade deletes (delete game → delete players)
- `UNIQUE(game_id, position)`: No duplicate positions in a game

**Indexes:**
- `idx_players_game_id`: Fast lookups of players by game

### scores

Stores individual round scores for players.

```sql
CREATE TABLE scores (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    player_id INTEGER NOT NULL,
    round INTEGER NOT NULL CHECK(round >= 1 AND round <= 11),
    points INTEGER NOT NULL CHECK(points >= 0),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (player_id) REFERENCES players(id) ON DELETE CASCADE,
    UNIQUE(player_id, round)
);

CREATE INDEX idx_scores_player_id ON scores(player_id);
```

**Columns:**
- `id`: Unique score identifier (auto-increment)
- `player_id`: Reference to player
- `round`: Round number (1-11)
- `points`: Score for this round (0+)
- `created_at`: Timestamp when score was recorded

**Constraints:**
- `CHECK(round >= 1 AND round <= 11)`: Valid round numbers
- `CHECK(points >= 0)`: Non-negative scores
- `FOREIGN KEY`: Cascade deletes (delete player → delete scores)
- `UNIQUE(player_id, round)`: One score per player per round

**Indexes:**
- `idx_scores_player_id`: Fast lookups of scores by player

## Common Queries

### Create a new game with players

```sql
BEGIN TRANSACTION;

-- Create game
INSERT INTO games (passphrase) VALUES ('BLUE-TIGER-42');

-- Get the game ID
SELECT last_insert_rowid() AS game_id;

-- Add players
INSERT INTO players (game_id, name, position) VALUES
    (1, 'Alice', 1),
    (1, 'Bob', 2),
    (1, 'Charlie', 3);

COMMIT;
```

### Find game by passphrase

```sql
SELECT id, passphrase, current_round, status, created_at
FROM games
WHERE passphrase = 'BLUE-TIGER-42';
```

### Get full game state (game + players + scores)

```sql
-- Get game info
SELECT * FROM games WHERE id = 1;

-- Get all players for game (ordered by position)
SELECT id, name, position
FROM players
WHERE game_id = 1
ORDER BY position;

-- Get all scores for a player
SELECT round, points
FROM scores
WHERE player_id = 1
ORDER BY round;
```

### Record a score

```sql
-- Insert new score
INSERT INTO scores (player_id, round, points)
VALUES (1, 3, 45);

-- Or update existing score
INSERT INTO scores (player_id, round, points)
VALUES (1, 3, 45)
ON CONFLICT(player_id, round)
DO UPDATE SET points = excluded.points;
```

### Get player totals (leaderboard)

```sql
SELECT
    p.id,
    p.name,
    COALESCE(SUM(s.points), 0) AS total_points
FROM players p
LEFT JOIN scores s ON p.id = s.player_id
WHERE p.game_id = 1
GROUP BY p.id, p.name
ORDER BY total_points ASC;
```

### Update current round

```sql
UPDATE games
SET current_round = 5
WHERE id = 1;
```

### Mark game as completed

```sql
UPDATE games
SET status = 'completed'
WHERE id = 1;
```

## Data Validation Rules

### Application-Level Validation

The following validations are enforced in application code (not database constraints):

1. **Passphrase format**: 3-50 characters, alphanumeric and hyphens
2. **Player names**: 1-30 characters, non-empty
3. **Player count**: 2-10 players per game
4. **Round progression**: Can only advance rounds, not go backwards
5. **Score entry**: Only allow scores for current round or earlier

### Database-Level Validation

The following validations are enforced via SQL constraints:

1. **Round range**: Must be 1-11 (CHECK constraint)
2. **Positive scores**: Must be >= 0 (CHECK constraint)
3. **Unique passphrases**: No duplicate passphrases (UNIQUE constraint)
4. **One score per round**: UNIQUE(player_id, round)
5. **Valid game status**: Must be 'active' or 'completed' (CHECK constraint)

## Migration Strategy

### Initial Schema

The schema is created on first application startup via an initialization script:

```javascript
// src/lib/server/db.js
function initializeDatabase() {
    // Create tables if they don't exist
    db.exec(`CREATE TABLE IF NOT EXISTS games ...`);
    db.exec(`CREATE TABLE IF NOT EXISTS players ...`);
    db.exec(`CREATE TABLE IF NOT EXISTS scores ...`);
}
```

### Future Migrations

For schema changes, add versioning:

```sql
CREATE TABLE IF NOT EXISTS schema_version (
    version INTEGER PRIMARY KEY,
    applied_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

Track migrations in code and apply them on startup if needed.

## Backup Recommendations

### Simple Backup

```bash
# Copy the SQLite file
cp data/fivecrowns.db data/fivecrowns.db.backup

# Or use SQLite backup command
sqlite3 data/fivecrowns.db ".backup data/fivecrowns.db.backup"
```

### Automated Backup

```bash
# Daily cron job
0 2 * * * sqlite3 /path/to/data/fivecrowns.db ".backup /path/to/backups/fivecrowns-$(date +\%Y\%m\%d).db"
```

### Restore

```bash
# Simply replace the file
cp data/fivecrowns.db.backup data/fivecrowns.db

# Restart the application
podman restart five-crowns
```

## Performance Notes

- SQLite handles reads very efficiently (multiple concurrent readers)
- Writes are serialized but fast (sufficient for score tracking)
- Indexes on foreign keys and passphrase provide fast lookups
- No need for connection pooling (better-sqlite3 is synchronous)
- Database file size is minimal (KB for typical usage)

# Architecture

## System Overview

Five Crowns Score Tracker is a monolithic web application built with SvelteKit. The application serves both the frontend UI and backend API from a single Node.js process, with Socket.io providing real-time bidirectional communication.

## Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Browser                           │
│  ┌────────────────┐  ┌──────────────────┐                   │
│  │ Svelte Pages   │  │ Socket.io Client │                   │
│  │ - Home         │  │ - Listen for     │                   │
│  │ - Create Game  │  │   score updates  │                   │
│  │ - Join Game    │  │ - Emit score     │                   │
│  │ - Scoreboard   │  │   changes        │                   │
│  └────────────────┘  └──────────────────┘                   │
│         │                      │                             │
│         │ HTTP/HTTPS          │ WebSocket                   │
└─────────┼──────────────────────┼─────────────────────────────┘
          │                      │
          ▼                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   SvelteKit Server (Node.js)                 │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ SvelteKit Framework                                    │ │
│  │  ┌──────────────────┐  ┌──────────────────┐           │ │
│  │  │ Page Renderer    │  │ API Routes       │           │ │
│  │  │ - SSR/CSR        │  │ - /api/games     │           │ │
│  │  │ - Routing        │  │ - /api/players   │           │ │
│  │  │                  │  │ - /api/scores    │           │ │
│  │  └──────────────────┘  └──────────────────┘           │ │
│  └────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ Socket.io Server                                       │ │
│  │  - Room management (game sessions)                     │ │
│  │  - Broadcast score updates                             │ │
│  │  - Connection handling                                 │ │
│  └────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ Database Layer (better-sqlite3)                        │ │
│  │  - Synchronous SQLite queries                          │ │
│  │  - Transaction support                                 │ │
│  │  - Prepared statements                                 │ │
│  └────────────────────────────────────────────────────────┘ │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               ▼
                    ┌────────────────────┐
                    │ SQLite Database    │
                    │ (fivecrowns.db)    │
                    └────────────────────┘
```

## Data Flow

### Creating a Game Session

1. User fills out game creation form (passphrase, player names)
2. POST request to `/api/games/create`
3. Server creates database records (game, players)
4. Returns game ID and passphrase
5. User redirected to scoreboard

### Joining an Existing Game

1. User enters passphrase on join page
2. POST request to `/api/games/join` with passphrase
3. Server queries database for matching game
4. Returns game ID if found
5. User redirected to scoreboard

### Real-time Score Updates

1. User enters score for a player/round on scoreboard
2. POST request to `/api/scores` updates database
3. Server emits Socket.io event to game room: `score-update`
4. All connected clients in that room receive update
5. Clients update UI with new score

### Scoreboard Page Load

1. Page requests game data via `/api/games/[id]`
2. Server queries database for game, players, and all scores
3. Client renders scoreboard with existing data
4. Client connects to Socket.io and joins game room
5. Client listens for real-time updates

## Key Design Decisions

### Why SvelteKit?

- **Unified codebase**: Frontend and backend in one project
- **File-based routing**: Pages in `src/routes/` become URLs
- **Server-side rendering**: Fast initial page loads
- **API routes**: Easy to add endpoints alongside pages
- **Simple reactivity**: Less boilerplate than React

### Why SQLite?

- **Zero configuration**: No separate database server to manage
- **Single file**: Easy backups (copy one file)
- **Sufficient performance**: Handles concurrent reads well
- **ACID compliant**: Reliable transactions
- **Low resource usage**: Perfect for self-hosted VM

### Why Socket.io?

- **Reliable**: Handles reconnections automatically
- **Room support**: Built-in game session grouping
- **Fallback**: Works even if WebSockets are blocked
- **Simple API**: Easy to emit and listen for events
- **Wide browser support**: Works everywhere

### Why Single Container?

- **Simplicity**: One container to manage
- **Low overhead**: No inter-container networking
- **Easy deployment**: Single `podman run` command
- **Fewer moving parts**: Less complexity for self-hosting

## Security Considerations

### Passphrase-based Access

- Games are accessed via passphrase (not authentication)
- Anyone with passphrase can view/edit scores
- Suitable for trusted groups (family/friends)
- Passphrases stored as plain text (not sensitive data)

### No User Authentication

- Intentionally simple: no login system
- No personal data collected
- Sessions are ephemeral (memory-based)
- Database only stores game state

### Container Security

- Run as non-root user in container
- SQLite file stored in mounted volume
- No privileged ports required (use >1024)
- Reverse proxy handles HTTPS termination

## Performance Characteristics

### Expected Load

- Typical: 2-10 players per game
- Concurrent games: 1-50 (depends on usage)
- Score updates: ~1-2 per minute during active play
- Page loads: Low (players stay on scoreboard)

### Scalability

- SQLite handles thousands of concurrent readers
- Writes are serialized (fine for this use case)
- Socket.io can handle hundreds of concurrent connections
- Single Node.js process sufficient for expected load

### Bottlenecks

- SQLite write concurrency (not an issue for score tracking)
- Memory usage grows with active Socket.io connections
- No distributed deployment (single container)

## Future Considerations

### Potential Enhancements

- Game history archive (export completed games)
- Statistics dashboard (win rates, average scores)
- Undo last score entry
- Game templates (save player configurations)
- Dark mode

### Migration Path

If scaling becomes necessary:
- Replace SQLite with PostgreSQL
- Add Redis for Socket.io adapter (multi-instance)
- Split frontend/backend into separate containers
- Add load balancer for multiple backend instances

## Technology Versions

- **Node.js**: 20.x LTS
- **SvelteKit**: 2.x
- **Socket.io**: 4.x
- **better-sqlite3**: 11.x
- **Svelte**: 4.x

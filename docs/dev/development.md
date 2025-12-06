# Development Guide

## Prerequisites

### Required Software

- **Node.js**: Version 20.x or higher ([download](https://nodejs.org/))
- **npm**: Comes with Node.js (or use pnpm/yarn)
- **Git**: For version control

### Recommended Tools

- **VS Code**: With Svelte extension
- **Podman** or **Docker**: For testing containerized builds
- **SQLite Browser**: For inspecting database during development

## Initial Setup

### Clone and Install

```bash
cd /home/colton/projects/fiveCrowns

# Install dependencies
npm install
```

### Environment Configuration

Create a `.env` file in the project root (optional):

```bash
# .env
PORT=5173
DB_PATH=./data/fivecrowns.db
NODE_ENV=development
```

### Database Initialization

The database is created automatically on first run. To manually initialize:

```bash
# Create data directory
mkdir -p data

# The app will create the SQLite file on startup
npm run dev
```

## Development Workflow

### Start Development Server

```bash
npm run dev

# Or with custom port
PORT=3000 npm run dev
```

Access the app at `http://localhost:5173` (or your custom port).

### Development Features

- **Hot Module Replacement (HMR)**: Changes to `.svelte` files reload instantly
- **API Route Changes**: Server restarts automatically
- **Error Overlay**: Detailed error messages in browser
- **Source Maps**: Debug with original source code

### Project Structure

```
src/
├── lib/
│   ├── components/           # Reusable Svelte components
│   │   ├── GameForm.svelte
│   │   ├── Scoreboard.svelte
│   │   └── PlayerRow.svelte
│   ├── server/               # Server-side only code
│   │   ├── db.js            # Database functions
│   │   └── socket.js        # Socket.io setup
│   └── stores/               # Client-side state stores
│       └── gameStore.js
├── routes/                   # Pages and API routes
│   ├── +page.svelte         # Home page (/)
│   ├── create/
│   │   └── +page.svelte     # Create game page
│   ├── join/
│   │   └── +page.svelte     # Join game page
│   ├── game/
│   │   └── [id]/
│   │       └── +page.svelte # Scoreboard page
│   └── api/                  # API endpoints
│       ├── games/
│       │   ├── create/
│       │   │   └── +server.js
│       │   ├── join/
│       │   │   └── +server.js
│       │   └── [id]/
│       │       └── +server.js
│       └── scores/
│           └── +server.js
├── app.html                  # HTML template
└── hooks.server.js           # Server hooks (Socket.io)
```

### File Naming Conventions

- `+page.svelte`: Page component
- `+server.js`: API route (server-side only)
- `+layout.svelte`: Layout wrapper for pages
- `ComponentName.svelte`: Reusable component (PascalCase)

## Coding Conventions

### Svelte Components

```svelte
<script>
    // Props
    export let playerName;
    export let score = 0;  // Default value

    // Reactive statements
    $: isWinning = score < 100;

    // Functions
    function handleClick() {
        console.log('clicked');
    }
</script>

<style>
    /* Component-scoped styles */
    .player {
        padding: 1rem;
    }
</style>

<div class="player">
    <h3>{playerName}</h3>
    <p>Score: {score}</p>
</div>
```

### API Routes

```javascript
// src/routes/api/example/+server.js
import { json } from '@sveltejs/kit';
import { db } from '$lib/server/db';

export async function GET({ params }) {
    const data = db.prepare('SELECT * FROM games WHERE id = ?').get(params.id);
    return json(data);
}

export async function POST({ request }) {
    const body = await request.json();
    // Process request
    return json({ success: true });
}
```

### Database Queries

```javascript
// Use prepared statements for safety
const stmt = db.prepare('SELECT * FROM games WHERE passphrase = ?');
const game = stmt.get(passphrase);

// Transactions for multiple operations
const insertGame = db.transaction((passphrase, players) => {
    const result = db.prepare('INSERT INTO games (passphrase) VALUES (?)').run(passphrase);
    const gameId = result.lastInsertRowid;

    for (const player of players) {
        db.prepare('INSERT INTO players (game_id, name, position) VALUES (?, ?, ?)')
            .run(gameId, player.name, player.position);
    }

    return gameId;
});
```

### Socket.io Events

```javascript
// Server-side (emit to room)
io.to(`game-${gameId}`).emit('score-update', {
    playerId,
    round,
    points
});

// Client-side (listen for events)
socket.on('score-update', (data) => {
    updateScoreInUI(data);
});
```

## Testing

### Manual Testing Checklist

- [ ] Create a new game with 2-10 players
- [ ] Join existing game with passphrase
- [ ] Enter scores for each round
- [ ] Verify real-time updates on multiple devices/tabs
- [ ] Check running totals calculate correctly
- [ ] Test invalid inputs (negative scores, etc.)
- [ ] Verify mobile responsiveness

### Test with Multiple Clients

```bash
# Terminal 1: Start dev server
npm run dev

# Open multiple browser tabs/windows:
# - http://localhost:5173/create (create game)
# - http://localhost:5173/join (join same game)
# - Verify both see updates in real-time
```

### Database Inspection

```bash
# Open SQLite database
sqlite3 data/fivecrowns.db

# Useful commands
.tables                    # List tables
.schema games             # Show table structure
SELECT * FROM games;      # View all games
SELECT * FROM players WHERE game_id = 1;
SELECT * FROM scores WHERE player_id = 1;
.quit
```

## Building for Production

### Build the Application

```bash
npm run build
```

This creates a production build in the `build/` directory.

### Preview Production Build

```bash
npm run preview
```

Access at `http://localhost:4173` (different port than dev).

### Build Container Image

```bash
# Using Podman
podman build -t five-crowns-tracker .

# Using Docker
docker build -t five-crowns-tracker .
```

### Test Container Locally

```bash
# Run container
podman run -d \
    -p 3000:3000 \
    -v $(pwd)/data:/app/data \
    --name five-crowns-test \
    five-crowns-tracker

# View logs
podman logs -f five-crowns-test

# Stop and remove
podman stop five-crowns-test
podman rm five-crowns-test
```

## Common Development Tasks

### Add a New Page

1. Create file: `src/routes/newpage/+page.svelte`
2. Add content:
```svelte
<script>
    // Page logic
</script>

<h1>New Page</h1>
```
3. Access at `/newpage`

### Add a New API Endpoint

1. Create file: `src/routes/api/endpoint/+server.js`
2. Export HTTP methods:
```javascript
import { json } from '@sveltejs/kit';

export async function GET() {
    return json({ message: 'Hello' });
}
```
3. Access at `/api/endpoint`

### Add a Database Table

1. Update `src/lib/server/db.js` initialization:
```javascript
db.exec(`
    CREATE TABLE IF NOT EXISTS newtable (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        data TEXT
    )
`);
```
2. Delete `data/fivecrowns.db` to recreate
3. Restart dev server

### Modify Socket.io Events

1. Server: `src/hooks.server.js`
2. Client: Component with socket connection
3. Keep event names consistent

## Debugging

### Browser DevTools

- **Console**: View client-side logs and errors
- **Network**: Inspect API calls and WebSocket connections
- **Application**: View localStorage, cookies, etc.

### Server Logs

```bash
# Development logs print to terminal
npm run dev

# Container logs
podman logs -f five-crowns
```

### Common Issues

**Port already in use:**
```bash
# Kill process on port 5173
lsof -ti:5173 | xargs kill -9
```

**Database locked:**
- Close any SQLite browser connections
- Restart the dev server

**Socket.io not connecting:**
- Check browser console for errors
- Verify CORS settings in Socket.io config
- Check firewall/proxy settings

## Code Quality

### Linting

```bash
# Run linter (if configured)
npm run lint
```

### Formatting

```bash
# Format code with Prettier (if configured)
npm run format
```

### Best Practices

- Keep components small and focused
- Use TypeScript JSDoc comments for type hints
- Validate user inputs on both client and server
- Handle errors gracefully with try/catch
- Log important events for debugging
- Keep sensitive data server-side only

## Resources

- [SvelteKit Documentation](https://kit.svelte.dev/docs)
- [Svelte Tutorial](https://svelte.dev/tutorial)
- [Socket.io Documentation](https://socket.io/docs/v4/)
- [better-sqlite3 API](https://github.com/WiseLibs/better-sqlite3/blob/master/docs/api.md)
- [SQLite SQL Reference](https://www.sqlite.org/lang.html)

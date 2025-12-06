# Five Crowns Score Tracker

A real-time web application for tracking scores in the Five Crowns card game. Supports up to 10 players with live score updates across all connected devices.

## Tech Stack

- **Frontend**: SvelteKit (UI framework)
- **Backend**: SvelteKit API routes + Socket.io (WebSocket server)
- **Database**: SQLite (single-file database)
- **Runtime**: Node.js 20+
- **Container**: Podman/Docker
- **Deployment**: Self-hosted on Debian VM

## Quick Start

### Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Access at http://localhost:5173
```

### Production Build

```bash
# Build the application
npm run build

# Preview production build locally
npm run preview
```

### Container Deployment

```bash
# Build container image
podman build -t five-crowns-tracker .

# Run container
podman run -d \
  -p 3000:3000 \
  -v $(pwd)/data:/app/data \
  --name five-crowns \
  five-crowns-tracker

# Access at http://localhost:3000
```

Point your reverse proxy to port 3000.

## Project Structure

```
fiveCrowns/
├── src/
│   ├── lib/
│   │   ├── components/    # Svelte components
│   │   ├── server/        # Server-side code (DB, Socket.io)
│   │   └── stores/        # Client-side state
│   ├── routes/            # SvelteKit pages and API routes
│   └── app.html           # HTML template
├── static/                # Static assets
├── data/                  # SQLite database (mounted volume)
├── docs/dev/              # Developer documentation
├── Dockerfile             # Container definition
└── package.json           # Dependencies
```

## Features

- Create game sessions with passphrase access
- Support 2-10 players
- Real-time score updates across all devices
- Automatic round tracking (11 rounds, 3-13 cards)
- Wild card reminders per round
- Score history and running totals
- Mobile-friendly interface

## Environment Variables

```bash
# Optional: Override default port
PORT=3000

# Optional: Database file location
DB_PATH=./data/fivecrowns.db
```

## Documentation

### Game Rules
- [Five Crowns Rules](docs/game-rules.md) - Complete game rules, scoring, and strategy tips

### Developer Documentation
See `docs/dev/` for detailed technical documentation:
- [Architecture](docs/dev/architecture.md) - System design and component interaction
- [Database Schema](docs/dev/database-schema.md) - Data model and relationships
- [Development Guide](docs/dev/development.md) - Development workflow and conventions
- [Deployment Guide](docs/dev/deployment.md) - Production deployment instructions

## Game Rules Summary

Five Crowns is an 11-round card game where players form books (3+ same value) and runs (3+ consecutive cards, same suit). Each round deals one more card (3 cards in round 1, up to 13 in round 11). The number matching the round becomes wild (3s in round 1, Kings in round 11). Jokers are always wild. First player to lay down all cards ends the round. Lowest total score after 11 rounds wins.

## Support

Built with Claude Code. For issues or questions, refer to the documentation in `docs/dev/`.

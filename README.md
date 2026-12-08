# Zammad Helpdesk - Setup & Development Guide

## Current Status ✅

- ✅ Repository cloned
- ✅ Ruby dependencies installed (bundle install)
- ✅ Node.js dependencies installed (pnpm install)
- ✅ Database configuration created
- ✅ Docker services running (PostgreSQL, Redis, Elasticsearch, Memcached)
- ✅ Database created, migrated, and seeded
- ✅ Ruby path issue fixed (rbenv properly configured)

## Quick Start

### 1. Start Docker Services

If services aren't running, start them:

```bash
cd /Users/swaraj/Documents/projects/helpdesk
docker compose up -d
```

This starts:
- PostgreSQL (port 5432)
- Redis (port 6379)
- Elasticsearch (port 9200)
- Memcached (port 11211)

### 2. Start the Application

```bash
cd /Users/swaraj/Documents/projects/helpdesk/zammad-core
bin/dev
```

Or alternatively:
```bash
pnpm dev
```

### 3. Access the Application

- **URL:** http://localhost:3000
- **Default Login:**
  - Email: `admin@example.com`
  - Password: `test`

**Note:** First startup may take 2-5 minutes while Rails compiles assets. You may see a blank browser window initially - wait for compilation to complete.

## Stopping Services

**Stop Docker services:**
```bash
cd /Users/swaraj/Documents/projects/helpdesk
docker compose down
```

**Stop development server:**
Press `Ctrl+C` in the terminal running `bin/dev`

## Development Commands

- **Start dev server:** `bin/dev` or `pnpm dev`
- **Run tests:** `bundle exec rspec` or `pnpm test`
- **Run linter:** `pnpm lint`
- **Rails console:** `bundle exec rails console`

## Troubleshooting

### Port Conflicts (Port Already in Use)

If you see errors like "Port 3036 is already in use" or "A server is already running":

**Clean up stale processes:**
```bash
cd /Users/swaraj/Documents/projects/helpdesk/zammad-core

# Kill processes on common ports
lsof -ti:3036 | xargs kill -9 2>/dev/null  # Vite
lsof -ti:3000 | xargs kill -9 2>/dev/null  # Rails
lsof -ti:6042 | xargs kill -9 2>/dev/null  # WebSocket

# Remove stale PID file
rm -f tmp/pids/server.pid

# Kill any remaining Zammad processes
pkill -f "vite-server.rb"
pkill -f "websocket-server.rb"
pkill -f "background-worker.rb"
pkill -f forego
```

Then try starting again:
```bash
bin/dev
```

### Ruby/Bundler Issues

If you see bundler errors, ensure rbenv is active:

```bash
cd /Users/swaraj/Documents/projects/helpdesk/zammad-core
eval "$(rbenv init -)"
bin/dev
```

### Other Port Conflicts

If ports 5432, 6379, or 9200 are in use, update the configuration files.

### Database Connection Errors

Ensure PostgreSQL is running and credentials in `config/database.yml` are correct:
- Host: `localhost`
- Port: `5432`
- Username: `zammad`
- Password: `zammad`
- Database: `zammad_development`

### Elasticsearch Errors

Check that Elasticsearch is running:
```bash
docker compose ps
```

## Customization

Once the app is running, you can customize:

1. **Frontend:** `app/frontend/` - Vue.js components
2. **Backend:** `app/models/`, `app/controllers/` - Ruby on Rails
3. **Views:** `app/views/` - ERB templates
4. **Configuration:** `config/` - App settings

## Project Structure

```
helpdesk/
├── zammad-core/          # Main Zammad application
│   ├── app/              # Application code
│   ├── config/           # Configuration files
│   └── ...
├── docker-compose.yml    # Docker services configuration
└── README.md            # This file
```

## Alternative: Manual Service Setup

If you prefer not to use Docker, install services via Homebrew:

```bash
brew install postgresql@17 redis elasticsearch
brew services start postgresql@17
brew services start redis
brew services start elasticsearch

# Configure Elasticsearch
sudo sysctl -w vm.max_map_count=262144
```

Then update `config/database.yml` with your local PostgreSQL credentials.

# pigallery2

Standalone Docker Compose setup for [PiGallery2](https://github.com/bpatrik/pigallery2) — a self-hosted photo gallery.

Previously managed by CasaOS; now runs directly via Docker Compose.

## Requirements

- Docker and Docker Compose

## Setup

### 1. Create the data directories

```bash
mkdir -p data/config data/db data/tmp
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and fill in any optional values (e.g. `OPENAI_API_KEY` for AI-powered features).

### 3. Start

```bash
docker compose up -d
```

The gallery is available at **http://\<host-ip\>:3010**.

## Data layout

```
data/
  config/   # PiGallery2 config (config.json)
  db/       # SQLite databases (sqlite.db, jobs.db)
  tmp/      # Temporary files and generated thumbnails
```

Images are served read-only from `/srv/share/websites` on the host.

## Volumes

| Host path | Container path | Notes |
|---|---|---|
| `./data/config` | `/app/data/config` | App configuration |
| `./data/db` | `/app/data/db` | SQLite databases |
| `./data/tmp` | `/app/data/tmp` | Thumbnails and temp files |
| `/srv/share/websites` | `/app/data/images` | Photo library (read-only) |

## Updating

```bash
docker compose pull
docker compose up -d
```

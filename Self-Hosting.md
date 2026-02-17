# Self-Hosting

metasurvey can be deployed as a full stack for organizations that need to publish indicators while keeping microdata private. See `vignette("self-hosting")` for the complete guide.

## Architecture

```
  Users / Frontend
        |
        v
  +-----+------+      +----------+
  | plumber API | ---> | MongoDB  |
  | :8787       |      | :27017   |
  +-----+------+      +----------+
        |
        | POST /indicators/compute
        v
  +-----+------+
  | Worker     |
  | :8788      |
  +-----+------+
        |
        v
  [Private Microdata]
```

## Components

| Service | Port | Role |
|---------|------|------|
| **MongoDB** | 27017 | Stores recipes, workflows, indicators, users |
| **API** | 8787 | Public-facing REST API with JWT auth |
| **Worker** | 8788 | Internal compute service (loads microdata, applies recipes) |
| **Shiny** | 3838 | Interactive recipe/workflow/indicator browser |

## Quick Start

```bash
git clone https://github.com/metasurveyr/metasurvey
cd metasurvey

# Configure
cp .env.example .env
# Edit .env with your MONGO_PASSWORD, JWT_SECRET, etc.

# Launch
docker compose up --build
```

Services available at:
- API: http://localhost:8787/__docs__/
- Shiny: http://localhost:3838
- MongoDB: localhost:27017

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `METASURVEY_MONGO_URI` | (required) | MongoDB connection string |
| `METASURVEY_DB` | `metasurvey` | Database name |
| `METASURVEY_JWT_SECRET` | (required) | JWT signing secret |
| `METASURVEY_WORKER_URL` | (empty) | Internal worker URL |
| `METASURVEY_ENABLE_INDICATORS` | `1` | Enable `/indicators` endpoints |
| `METASURVEY_ENABLE_WORKER` | `0` | Enable compute worker integration |
| `SURVEY_DATA_PATH` | `./data/surveys` | Path to private microdata |
| `METASURVEY_ADMIN_EMAIL` | (empty) | Admin user email |

## Deployment Modes

### 1. Full Stack (API + Worker + Shiny)

All services, including on-demand computation:

```bash
METASURVEY_ENABLE_WORKER=1
METASURVEY_WORKER_URL=http://worker:8788
docker compose up
```

### 2. Registry Only (no Worker)

Share recipes and workflows, no computation:

```bash
METASURVEY_ENABLE_WORKER=0
METASURVEY_ENABLE_INDICATORS=0
docker compose up api shiny mongo
```

### 3. Hybrid (Public Registry + Private Worker)

Use the public metasurvey MongoDB for recipes, run your own worker with private microdata:

```bash
METASURVEY_MONGO_URI=mongodb+srv://readonly:public@metasurvey.mongodb.net
SURVEY_DATA_PATH=/secure/microdata
METASURVEY_ENABLE_WORKER=1
docker compose up api worker
```

## Database Setup

Initialize collections, schema validation, and indexes:

```bash
mongosh "$METASURVEY_MONGO_URI" inst/scripts/setup_mongodb.js
```

Seed example data:

```bash
Rscript inst/scripts/seed_ech_recipes.R
```

## Production Notes

- The worker should **never** be exposed publicly -- only the API talks to it
- Mount microdata as read-only: `volumes: - /data/surveys:/data/surveys:ro`
- Use strong `METASURVEY_JWT_SECRET` (32+ characters)
- Enable MongoDB authentication in production
- Consider `METASURVEY_ENABLE_INDICATORS=0` on Railway/Render (no persistent MongoDB for indicators)

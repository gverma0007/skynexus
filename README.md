# SkyNexus

SkyNexus watches 16 regions of the world and tells you which ones are behaving unusually right now. It combines public data feeds (aircraft positions, satellite orbits, weather and conflict/security threat feeds), compares each region with its own normal, and gives a 0–100 disruption index with a plain-language explanation.

It measures statistical change only. **Correlation does not establish causation.**

![Overview](docs/screenshots/overview.png)

## 🌐 My Portfolio

Check out my personal portfolio to explore my projects, technical skills, and experience.

🔗 **[https://gauravverma.pages.dev/](https://gauravverma.pages.dev/)**

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit%20Website-blue?style=for-the-badge&logo=googlechrome&logoColor=white)](https://gauravverma.pages.dev/)

## 🚀 Live Project

Explore the deployed version of SkyNexus:

🔗 **[https://skynexus-delta.vercel.app/](https://skynexus-delta.vercel.app/)**

[![Live Demo](https://img.shields.io/badge/Live-Demo-success?style=for-the-badge&logo=vercel&logoColor=white)](https://skynexus-delta.vercel.app/)

## Run it

You need Docker Desktop (or Docker Engine with Compose v2).

**Windows:** double-click **`run.bat`** and choose from the menu.

1. Start with live data
2. Start with demo data
3. Stop
4. Show logs
5. Regenerate the demo world
6. Delete all data
7. Open the dashboard

`run.bat` checks that Docker is running and starts Docker Desktop if needed. It creates `.env`, builds and starts everything, waits until the app answers, then opens your browser. You can also pass the option directly: `run.bat demo`, `run.bat stop`.

**macOS / Linux:** `./run.sh` (same options, for example `./run.sh demo`).

**By hand:**

```bash
cp .env.example .env          # optional; defaults work
docker compose up --build
```

Open **http://localhost:5173**. The first start takes a few minutes while images build.

| Mode | How | What you get |
|---|---|---|
| Live (default) | `DATA_MODE=live` | Real feeds from OpenSky Network, adsb.fi, adsb.lol (including military), Celestrak, Open-Meteo (batched) and USGS, refreshed every 10 minutes with 3-day rolling retention (`RETENTION_DAYS=3`). Needs internet. Air-traffic scores need about a day of history before they mean anything; until then they show "building baseline". |
| Demo | `DATA_MODE=demo` | A generated 8-day world that works offline and shows every feature immediately. It includes four scripted scenarios: a Red Sea surge with M6.1 and M5.8 quakes (Critical), a Taiwan Strait traffic drop (Elevated), a storm-explained drop in the Eastern Mediterranean (Watch), and a mild surge over Korea. |

To switch modes, edit `.env` and run `docker compose up -d`. To regenerate the demo world, set `DEMO_RESET=1` for one start. To wipe everything, run `docker compose down -v`.

Optional: set `ANTHROPIC_API_KEY` in `.env` to have Claude write the report assessments (without a key, a built-in template writes them), and `OPENSKY_CLIENT_ID` / `OPENSKY_CLIENT_SECRET` for OAuth2 access to OpenSky Network.

### API & Environment Configuration

All settings live in `backend/app/core/config.py` and can be set via `.env` or hosting environment variables:

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `postgresql://user:password@localhost:5432/skynexus` | PostgreSQL + PostGIS connection string (e.g. Supabase) |
| `ENV` | `development` | Runtime environment (`development` / `production`) |
| `DATA_MODE` | `live` | `live` pulls real public feeds; `demo` generates a synthetic 8-day world |
| `LIVE_INGEST` | `1` | Enable (`1`) or disable (`0`) the background ingestion loop |
| `LIVE_INGEST_INTERVAL_S` | `600` | Seconds between live ingestion cycles (10 minutes) |
| `RETENTION_DAYS` | `3` | Rolling retention window in days; older observations are pruned each cycle |
| `OPENSKY_CLIENT_ID` / `OPENSKY_CLIENT_SECRET` | — | OpenSky Network OAuth2 client credentials (`client_credentials` token flow) |
| `OPENSKY_USERNAME` / `OPENSKY_PASSWORD` | — | Legacy fallback OpenSky credentials if OAuth2 client vars are unset |
| `ANTHROPIC_API_KEY` | — | Optional Claude API key for AI-written report assessments |
| `ANTHROPIC_MODEL` | `claude-sonnet-5-5` | Anthropic model used when `ANTHROPIC_API_KEY` is set |
| `SEVERITY_LOW` / `SEVERITY_MEDIUM` / `SEVERITY_HIGH` | `20` / `40` / `70` | Disruption index band thresholds (`Calm < 20 ≤ Watch < 40 ≤ Elevated < 70 ≤ Critical`) |
| `FLIGHT_DEVIATION_LIMIT_KM` | `300.0` | Cross-track distance threshold (km) for flagging flight route deviations |

| URL | |
|---|---|
| http://localhost:5173 | Dashboard |
| http://localhost:8000/docs | API documentation (Swagger) |
| http://localhost:8000/api/health | Health check |

## What is in the app

- **Overview:** a one-line world status, all regions ranked by disruption index, the globe, and a detail panel. Select a region to see what drives its score, aircraft per hour over 48 hours against the usual range with a 6-hour projection, recent conflict incidents, hours flagged by the anomaly model, and the satellites overhead right now.
- **Regions:** a sortable table with 24-hour change, a watchlist (stars, saved in your browser), side-by-side comparison of 2–3 regions, and CSV export.
- **Satellites:** every tracked spacecraft positioned live from its orbital elements. Search and filter by type; open one to see its ground track (last and next 90 minutes), orbital parameters and TLE.
- **Events:** a conflict & war threats map and list with region, time and severity filters, plus the anomaly log. Both export to CSV.
- **Reports:** "What changed" compares a region's last 6, 24 or 72 hours with the period before. Reports are saved and can be downloaded as Markdown or printed to PDF.
- **System:** status of each data source, a "Run ingest now" button, and stored totals.
- **Everywhere:** Ctrl+K (or /) search, an alerts menu for critical regions, major conflict incidents, strong anomalies and stale data, and keyboard-operable controls. The layout works down to phone width.

## How the scores work

**Disruption index (0–100)** = 0.35 × air traffic + 0.30 × conflict/threats + 0.20 × storm + 0.15 × satellites.

- **Air traffic:** distinct aircraft per hour over the last 3 complete hours, compared with the same hours of day across the previous 7 days. Both surges and drops count, since a drop is what an airspace closure looks like. The z-score is mapped so |z| ≤ 1 scores 0 and |z| ≥ 4 scores 100. Hours when ingestion was down are treated as missing, not as zero traffic.
- **Conflict & Security threats:** magnitude-weighted points over the last 24 hours, fading with a 12-hour time constant.
- **Storm:** the latest storm index (wind, gusts and rain) at the region centre.
- **Bands:** Calm < 20 ≤ Watch < 40 ≤ Elevated < 70 ≤ Critical. These are tunable in `.env`.

**Anomaly & War Early Warning model.** Each hour of each region evaluates [satellite density, flight route deviation, storm index] and factors in war & conflict risk:

- **Z-score part:** each feature is compared with the region's baseline.
- **Isolation Forest part:** a model trained on that history scores how easy the hour is to isolate.
- **War & Conflict Early Warning:** coincident satellite reconnaissance surges and flight corridor deviations in clear skies flag impending war threats and boost composite anomaly scores. Airspace conflict evasion and orbital reconnaissance surges are actively identified.
- **Composite:** balanced compound score incorporating war and conflict risk. Hours scoring ≥ 40 are stored.
- **Weather first:** route deviations during a storm are labelled weather-explained.

**Satellites.** TLEs come from Celestrak and are propagated with SGP4, then rotated by Greenwich sidereal time to ground positions. A test checks the result against Skyfield.

## Architecture

```
 OpenSky / adsb.fi / adsb.lol  Celestrak  Open-Meteo  USGS   (live mode, every 10 min)
             \                    |          |        /
       app/data/live_connectors.py ──► PostGIS (observations, events)
                                            │
          app/services/series.py  hourly per-region series (cached 45 s)
            ├─ services/disruption.py  disruption index + explanation
            ├─ ml/anomaly.py           z-score + Isolation Forest ─► anomaly_scores
            ├─ services/reports.py     what-changed reports ─► what_changed_reports
            └─ services/satellites.py  live SGP4 positions
                                            │
                   FastAPI  /api/*  (backend container, :8000)
                                            │
         nginx ─► React + d3-geo canvas globe  (frontend container, :5173)
```

### Deployment Architecture (Vercel + Render + Supabase)

For 24/7 cloud hosting on free tiers, SkyNexus splits across three services plus a scheduled keep-alive job:

```
  Browser ──► Vercel (React SPA + vercel.json /api/* proxy)
                │
                ▼  https://skynexus.onrender.com/api/*
              Render Web Service (FastAPI + Uvicorn + live ingest loop)
                ▲                                    │
                │  every 10 min (/api/health         ▼  DATABASE_URL (SSL)
                │  + POST /api/ingest/live)        Supabase (PostgreSQL 16 + PostGIS,
         GitHub Actions                              3-day rolling retention)
    (.github/workflows/keep_alive.yml)
```

- **Frontend (Vercel):** Serves the Vite/React build and rewrites `/api/:path*` to `https://skynexus.onrender.com/api/:path*` via [`vercel.json`](vercel.json) (with SPA fallback to `/index.html`).
- **Backend (Render):** Runs [`backend/entrypoint.sh`](backend/entrypoint.sh) (DB wait, `alembic upgrade head`, region/airport/satellite seeding, and `uvicorn app.main:app`). On startup in `live` mode it purges any synthetic demo rows and starts the 10-minute background ingestion + ML loop.
- **Database (Supabase):** Managed PostgreSQL 16 with PostGIS (`DATABASE_URL`), storing 3 days of rolling live observations (`flight_observations`, `satellite_observations`, `weather_observations`, `events`) and ML `anomaly_scores`.
- **24/7 Keep-Alive (GitHub Actions):** [`.github/workflows/keep_alive.yml`](.github/workflows/keep_alive.yml) runs on `*/10 * * * *` to ping `/api/health` and trigger `POST /api/ingest/live`, preventing Render free-tier sleep so the 3-day ML baseline stays populated.

### API

| Endpoint | Purpose |
|---|---|
| `GET /api/stats` | Headline numbers |
| `GET /api/regions` | All regions with scores, components, explanation, sparkline |
| `GET /api/regions/{id}` · `/history` · `/overhead` · `/forecast` | Region detail, hourly history with usual range, satellites overhead, 6 h projection |
| `GET /api/regions/outline` | Region boundaries |
| `GET /api/flights/live` | Latest position of each aircraft |
| `GET /api/satellites/live` · `/categories` · `/{norad}` | Live positions, type counts, orbit and ground track |
| `GET /api/events` | Conflict & security threat incidents (`region_id`, `days`, `min_magnitude`) |
| `GET /api/anomalies` | Flagged hours |
| `GET /api/alerts` | Current alerts |
| `POST /api/reports` · `GET /api/reports` · `GET/DELETE /api/reports/{id}` | Saved What-changed reports |
| `GET /api/what-changed/{region_id}?hours=` | Same comparison without saving |
| `GET /api/search?q=` | Regions and satellites by name or NORAD ID |
| `GET /api/system/health` · `POST /api/ingest/live` | Source health, trigger a cycle |

## Develop without Docker

```bash
# database: any PostgreSQL 16 with PostGIS
cd backend
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
export DATABASE_URL=postgresql://user:password@localhost:5432/skynexus DATA_MODE=demo
./entrypoint.sh                      # migrate, seed, (demo data), start API on :8000

cd ../frontend
npm install && npm run dev           # http://localhost:5173, proxies /api to :8000
```

Tests: `docker compose exec backend python -m pytest -q`. That runs 32 tests (24 unit tests + 8 DB-backed API integration tests) covering orbits, scoring, the anomaly engine, the explainer, and API endpoints.

## Project layout

```
backend/
  app/api/            HTTP routes
  app/services/       series, disruption, reports, satellites, orbits, geo, ingest, ai_explainer
  app/ml/anomaly.py   z-score + Isolation Forest engine
  app/data/           live connectors, demo world generator, region and airport seeds
  app/models/         SQLAlchemy + GeoAlchemy2 tables
  alembic/            migrations
  tests/
  entrypoint.sh       wait for DB, migrate, seed, start
frontend/
  src/pages/          Overview, Regions, Satellites, Events, Reports, System
  src/globe/          canvas globe and flat map (d3-geo)
  src/components/     region panel, traffic chart, UI primitives
  src/lib/            API client, polling, routing, watchlist store, formatting
  nginx.conf          serves the build, proxies /api
docs/DEMO_SCRIPT.md   4-minute walkthrough
```

## Limitations

- **Live air-traffic history:** air-traffic scores need about a day of live history, and a full week for a reliable hour-of-day baseline.
- **ADS-B coverage:** OpenSky Network, adsb.fi, and adsb.lol coverage depends on volunteer receivers (oceanic regions see fewer aircraft), and cloud datacenter IPs may be throttled by OpenSky, falling back to regional 250 nm adsb.fi / adsb.lol queries.
- **Conflict & threat events:** events are USGS security and incident threat feeds inside monitored regions.
- **Region shapes:** regions are simple latitude/longitude boxes and some overlap. A point belongs to the smallest box containing it.
- **Short-term projection:** the projection is a linear trend on the last 12 hours, intended as a simple illustration rather than a forecast model.

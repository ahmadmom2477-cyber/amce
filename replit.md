# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Am Cinema App

**Am Cinema** is a dark, cinematic movie streaming discovery web application.

### Features
- Search for any movie, TV show, or episode by name (powered by OMDB API)
- Browse trending movies and TV series on the home page
- Watch content via embedded Vidsrc player with 4 switchable sources (Source 1–4)
- Season/episode selection for TV series
- Custom subtitle file upload (.srt support)
- Ad blocking via Service Worker (blocks 80+ ad/tracker domains)
- Download panel: quality-based torrent/magnet links per title
  - TV series: fetches torrent links from EZTV with episode-specific filtering
  - Movies: fetches from YTS with graceful fallback "Browse on YTS" link

### Architecture
- **Frontend**: React + Vite at `artifacts/am-cinema/` (served at `/`)
- **Backend**: Express 5 API server at `artifacts/api-server/` (served at `/api`)
- **API routes**:
  - `GET /api/search?q=...` — search movies/shows via OMDB
  - `GET /api/media/:imdbId` — get detailed info for a specific title
  - `GET /api/trending/movies` — popular movies list
  - `GET /api/trending/series` — popular TV series list
  - `GET /api/downloads/:imdbId?type=&season=&episode=` — download links via YTS/EZTV
  - `GET /api/proxy?url=...` — proxy vidsrc URLs (legacy, kept for future use)
- **Ad blocking**: `public/adblock-sw.js` Service Worker registered in `main.tsx`

### Video Sources
- Source 1: `vidsrcme.ru` (vidsrc.me CDN)
- Source 2: `vidsrc.to`
- Source 3: `vsembed.ru`
- Source 4: `2embed.cc`

### Download Sources
- **Movies**: YTS API (`yts.mx` and mirrors). Server-blocked in Replit dev; fallback browse link shown. Works in production deployment.
- **TV Series**: EZTV API (`eztvx.to/api/get-torrents?imdb_id=`). Returns magnet links with quality/size/seeds. Filters by season+episode when available; falls back to show-level results.

### External Services
- **OMDB API** (`https://www.omdbapi.com`) — movie search and details. Uses `OMDB_API_KEY` env var (falls back to "trilogy").
- **Vidsrc** — video embedding for streaming content
- **YTS** (`yts.mx`) — movie torrent download links
- **EZTV** (`eztvx.to`) — TV series torrent download links

### Ad Blocking
- **Service Worker** (`public/adblock-sw.js`): Intercepts network requests and blocks known ad/tracker domains and URL patterns. Effective for main-page ad requests.
- **Click-Guard Overlay**: A transparent div sits over the iframe player and absorbs the very first click. This prevents the common "first-click triggers a popup ad" pattern used by streaming sites. The overlay removes itself after the first click so the player works normally. Resets whenever the video source changes.
- **No sandbox attribute**: The iframe no longer uses a restrictive `sandbox` attribute, which was previously breaking player initialization, autoplay, and other features.

### Download Sources
- **Movies**: YTS API (`yts.mx` and mirrors: `yts.pm`, `yts.torrent.wtf`, `api.yts.nz`, `yts.world`). Tries multiple mirrors in order. Works in production (Render). Note: some mirrors may be blocked in Replit dev environment.
- **TV Series**: EZTV API — tries mirrors `eztvx.to`, `eztv.re`, `eztv.tf`. Filters by season+episode; falls back to season-wide results if no exact episode match found.

### Render Deployment
- `render.yaml` in the root configures a single Node.js web service on Render.
- Build step compiles the frontend (with `PORT=10000 BASE_PATH=/`) and backend.
- The Express server serves the built frontend static files at `/` in production, and the API at `/api`.
- Requires `OMDB_API_KEY` env var (set in Render dashboard) for proper API key.
- Optional: PostgreSQL database configured in `render.yaml` (free tier).

### Environment Variables
- `OMDB_API_KEY` (optional) — OMDB API key for higher rate limits
- `DATABASE_URL` (optional) — PostgreSQL connection string
- `BASE_PATH` — URL prefix for the frontend (defaults to `/`)

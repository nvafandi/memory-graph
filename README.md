# Memory Graph UI

Interactive **JSON iGraph-style** visualizer for Redis JSON data.

## Features

- **Live Redis JSON Graph**: Fetches Redis keys and JSON values via `/api/memory` (authenticated with `x-api-key`)
- **Split-Pane Workspace**:
  - **Source JSON** pane with line numbers, syntax coloring, zebra stripes, click-to-jump, raw edit mode, upload, and sample preview
  - **Interactive Graph** pane with Neobrutalist node cards, color-coded primitive badges (`string`, `number`, `boolean`, `null`), and smoothstep orthogonal connectors with arrowheads
- **Namespace Tree & Flat Views**: Group colon-delimited Redis keys (`session:*`, `orch:*`, `agent:*`) as a hierarchy (`TREE (:)`) or inspect raw flat keys (`FLAT KEYS`)
- **Schema (`SHAPE`) Cards**: Arrays of 4+ uniform records automatically fold into compact schema summary cards with field types and coverage percentages, expandable on demand via `Show records`
- **Search & Navigation**: Search across all keys and values (auto-expands collapsed branches), step through matches (`1/N`), switch layout direction (`→` Left-to-Right / `↓` Top-to-Bottom), copy JSONPath breadcrumbs, and view Redis key TTL/type metadata
- **Export**: Download the graph as **SVG Vector**, **PNG Image**, or **JSON Snapshot**
- **Config Panel**: Custom API URL + `x-api-key` via header button; values persist to `localStorage`

## Running with Docker Compose

```bash
docker-compose up -d
```

Access at: **http://localhost:8082**

## Running standalone (Docker)

```bash
docker build -t memory-graph-ui .
docker run -p 8082:8080 memory-graph-ui
```

Access at: **http://localhost:8082**

## Configuring the API

Click the **Config** button in the header to set:
- **API URL**: e.g. `https://memory.nurvan.web.id/api/memory` or `http://localhost:8000/api/memory`
- **API Key**: `x-api-key` value for authentication

Values are saved to `localStorage` and persist across refreshes.

## API Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/memory` | GET | `x-api-key` | Full memory graph data |
| `/api/memory-graph-public` | GET | No | Public read-only graph data |

## Architecture

```
Browser → Nginx (port 8080) → Memory Graph UI (static HTML/JS/CSS)
                        ↳ /api/ → Backend API (configured via Config button)
```

## File Structure

```
memory-graph/
├── index.html        # Main HTML with Config panel
├── app.js            # Application logic (graph rendering, fetch, event wiring)
├── styles.css        # Neobrutalist styling
├── nginx.conf        # Nginx config with /api/ proxy support
├── Dockerfile        # Nginx static server image
├── docker-compose.yml# Standalone Docker Compose
├── .env.example      # Environment variable template
├── .gitignore
└── README.md
```

## License

MIT

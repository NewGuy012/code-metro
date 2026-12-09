# CodeMetro Architecture Overview

**CodeMetro** turns a local or public Git repository into an interactive **Transit Map** of 4–6 core user/data journeys ("Transit Lines") paired with a step-by-step code walkthrough ("Scrolly-Stepper") and a First-PR investigation toolkit (Git diff overlay, blast radius, route finder, and file index).

This document gives new contributors a high-level mental model of how the backend, frontend, storage, and security boundaries fit together.

---

## 1. High-Level System Design

CodeMetro is split into two lightweight halves with zero heavy runtime frameworks:

- **Backend (`backend/src/codemetro/`)**: Python `3.12+` package built around `tree-sitter` language grammars and the Python standard library (`http.server`, `sqlite3`, `dataclasses`, `subprocess`). It analyzes repository `HEAD` snapshots, persists JSON bundles under `.codemetro/`, and serves a localhost HTTP/SSE control plane.
- **Frontend (`frontend/`)**: React 19 + TypeScript + Tailwind CSS v4 studio bundled and served in dev mode by **Bun**. Visualizations use pure SVG (`TransitMapSVG.tsx`) driven by a custom octilinear layout engine and client-side graph algorithms.

### Runtime & Deployment Modes

CodeMetro operates in three modes sharing the same `TransitBundle` JSON contract:

```mermaid
flowchart TB
    subgraph Dev["1. Dev Mode (codemetro dev / bun dev)"]
        direction LR
        DevRunner["dev_runner.py (Process Supervisor)"]
        BunDev["Bun HMR Server (127.0.0.1:5173)"]
        PyAPI1["TransitHTTPServer (127.0.0.1:8787)"]
        DevRunner -->|spawns & monitors| BunDev
        DevRunner -->|spawns & monitors| PyAPI1
        BunDev -->|proxies /api/*| PyAPI1
    end

    subgraph Serve["2. Serve Mode (codemetro serve)"]
        direction LR
        PyAPI2["TransitHTTPServer (127.0.0.1:8787)"]
        Dist1["frontend/dist/ (Built SPA)"]
        PyAPI2 -->|serves /api/* & static assets| Dist1
    end

    subgraph Static["3. Zero-Backend Export (codemetro export)"]
        direction LR
        Browser["Browser Studio (Static Mode)"]
        StaticData["data/manifest.json + data/repo.json"]
        Artifacts["transit-map.svg + badge.svg"]
        Browser -->|"detectStaticBundle()"| StaticData
        StaticData -.->|exported alongside| Artifacts
    end
```

---

## 2. Core Domain Concepts & Data Model

Everything flows through `TransitBundle` (defined in [`backend/src/codemetro/models.py`](backend/src/codemetro/models.py) and mirrored in [`frontend/src/data/types.ts`](frontend/src/data/types.ts)):

```mermaid
flowchart LR
    Bundle["TransitBundle (schema_version = 1)"]
    Repo["RepoSummary (owner/repo, commit_sha, repo_kind, overview)"]
    Line["TransitLine (4–6 lines: id, code L1–L6, color, trigger)"]
    Stop["StationStop (2–8 stops: symbol, role, In/Does/Out)"]
    Local["LocalStop (helper, data_model, callee, test)"]
    Snippet["CodeWindow (bounded non-sensitive excerpt)"]
    File["FileEntry (sloc, imports, line_ids, symbols)"]
    Edge["CallEdge (call, import, http_seam, test_link)"]
    Git["GitSignals (churn_90d, bugfix_90d, authors, cochange)"]

    Bundle --> Repo
    Bundle --> Line
    Bundle --> File
    Bundle --> Edge
    Line --> Stop
    Stop --> Local
    Stop --> Snippet
    Stop --> Git
    Local --> Snippet
    File --> Git
```

| Concept | Meaning in CodeMetro |
| :--- | :--- |
| **Transit Line** | One end-to-end architectural flow (e.g., UI action → API boundary → handler → service → storage), capped at 4–6 lines per repo. |
| **Express Station (`StationStop`)** | A key file/symbol along a line (`entry`, `ui`, `seam`, `handler`, `service`, `data`, `output`). Stations sharing the same canonical `id` (`<file_path>::<symbol_name>`) across lines render as **Transfer Hubs**. |
| **Local Stop (`LocalStop`)** | Supporting code nested under an Express station: linked tests, internal helpers, callees not on the express route, and data models/types. |
| **HTTP Seam (`http_seam`)** | A cross-boundary edge linking frontend network calls (`fetch`, `axios`, `EventSource`, etc.) to backend route handlers or Next.js `app/**/route.*` handlers. |

---

## 3. Backend Analysis Pipeline

Running `codemetro analyze <source>` (or `POST /api/analyze`) executes `analyze_repository()` in [`backend/src/codemetro/analyzer/pipeline.py`](backend/src/codemetro/analyzer/pipeline.py). Each stage emits progress events consumed by the CLI or streamed over Server-Sent Events (SSE) to the UI.

```mermaid
flowchart LR
    Source["Local Path or Public Git URL"] --> Resolve["1. Resolve Repo (git_history)"]
    Resolve --> AST["2. Tree-sitter AST Scan (treesitter_core)"]
    Resolve --> Docs["2b. Docs & Manifests (semantic)"]
    Resolve --> GitLog["3. 90-Day Git Signals (git_history)"]

    AST --> Graph["4. Polyglot Code Graph (graph_builder)"]
    Graph --> Journeys["5. Journey Synthesis (journey_synthesizer)"]
    AST --> Journeys
    Docs --> Journeys
    GitLog --> Journeys

    Journeys --> LLM{"6. Optional LLM (--llm auto)"}
    LLM -->|"Cache hit or provider ok"| Enrich["Grounded JSON Rewrite (llama.cpp -> OpenAI -> Gemini)"]
    LLM -->|"Off / unavailable"| Det["Deterministic AST Summaries"]

    Enrich --> Save["7. Persist Bundle (RepoStore.save_bundle)"]
    Det --> Save
    Save --> Store[(".codemetro/ (repos JSON, index.json, llm_cache.sqlite)")]
```

### Key Backend Stages

1. **Repository Resolution (`git_history.py`)**: Accepts local directories or public `http(s)://`, `ssh://`, or `git@` URLs. Remote clones are shallow-cloned (`--depth 120`) into `.codemetro/clones/` after validating hostnames, public IPs, and SSH usernames.
2. **AST & Structural Scan (`treesitter_core.py`)**: Uses thread-local `tree-sitter` parsers for **Python**, **TypeScript/TSX/JavaScript/JSX**, **Go**, and **Rust** (plus line-based fallback for SQL, CSS, HTML, Markdown, and configs) to extract symbols, signatures, docstrings, call sites, imports, route decorators/registrations, and outbound HTTP calls.
3. **Documentation Context (`semantic.py`)**: Parses `README.*`, `ARCHITECTURE.md`, `docs/*.md`, and `package.json`/`pyproject.toml`/`Cargo.toml` to seed the repository overview and match relevant doc sentences to files.
4. **Git History Signals (`git_history.py`)**: Runs a single bounded `git log` pass (up to 500 commits) to compute per-file 90-day churn, bugfix commit counts, distinct author counts (bus factor), and temporal co-change partners.
5. **Graph Construction (`graph_builder.py`)**:
   - Resolves static file imports across Python, TS/JS (`tsconfig.json` aliases + relative paths), Go (`go.mod` module paths), and Rust (`mod`/`crate::`/`super::`).
   - Resolves symbol-level `call` edges and matches outbound HTTP calls to route handlers (`http_seam` edges).
   - Links test files via imports and filename-stem conventions (`test_link` edges).
   - Classifies `repo_kind` (`fullstack`, `web_api`, `frontend`, `cli`, `library`) and scores `EntrypointCandidate`s.
6. **Journey Synthesis (`journey_synthesizer.py`)**: Traces weighted paths from top entrypoints (prioritizing `http_seam` and cross-directory `call` edges while deduplicating >70% file overlap) to produce 4–6 Express `TransitLine`s with `LocalStop`s and `CodeWindow` excerpts.
7. **Optional LLM Enrichment & Caching (`llm_synthesizer.py`, `llm_cache.py`)**: Optionally refines line names and station narratives in one grounded JSON request (`llama.cpp` → OpenAI-compatible → Gemini). Responses are cached in `.codemetro/llm_cache.sqlite` (SQLite WAL mode) keyed by structural content + docs context hashes, and validated so file paths and symbol IDs cannot be hallucinated.
8. **Storage (`store.py`)**: Writes bundles atomically (`temp file + os.replace`) to `.codemetro/repos/<owner>__<repo>.json` and maintains `.codemetro/index.json` for fast catalog listing.

---

## 4. HTTP Control Plane & Live Analysis Flow

[`backend/src/codemetro/api/server.py`](backend/src/codemetro/api/server.py) implements `TransitHTTPServer` (extending `ThreadingHTTPServer`) with a declarative `@_route` dispatcher, a bounded 2-worker `ThreadPoolExecutor` for background analysis jobs, and a browser tab heartbeat watchdog for `--auto-exit`.

```mermaid
sequenceDiagram
    participant UI as React Studio (App / AnalyzeRepoPopover)
    participant API as TransitHTTPServer (api/server.py)
    participant Pool as Job Worker Pool (pipeline.py)
    participant Store as RepoStore (.codemetro/)

    UI->>API: POST /api/analyze { source, llm_mode }
    API->>Pool: enqueue_analyze() -> job_id
    API-->>UI: 200 { job_id, owner, repo }

    UI->>API: GET /api/jobs/{job_id}/events (SSE)
    loop Each pipeline stage
        Pool-->>API: on_progress({ stage, message, percent })
        API-->>UI: event: progress data: {...}
    end
    Pool->>Store: save_bundle(TransitBundle)
    API-->>UI: event: progress (stage: completed)

    UI->>API: GET /api/repos/{owner}/{repo}
    API->>Store: load_bundle(owner, repo)
    API-->>UI: 200 TransitBundle JSON
```

### API Surface Summary

| Endpoint | Purpose |
| :--- | :--- |
| `GET /api/health` | Server health, `--auto-exit` status, active tab count, and active LLM provider info. |
| `POST /api/heartbeat` | Browser tab presence ping (and `sendBeacon` close signal) to trigger graceful shutdown after the last tab closes. |
| `GET /api/repos` | Lists `RepoSummary` catalog entries from `.codemetro/index.json`. |
| `GET /api/repos/{owner}/{repo}` | Returns the full `TransitBundle` JSON. |
| `GET /api/repos/{owner}/{repo}/source?path=...` | Reads a non-sensitive file safely from the local worktree for the code viewer. |
| `GET /api/repos/{owner}/{repo}/diff?base=...` | Runs `compute_git_diff()` against `main`/`master`/`working`/ref and reports `is_stale` if repo `HEAD` moved since analysis. |
| `POST /api/analyze`, `GET /api/jobs/{id}`, `GET /api/jobs/{id}/events` | Enqueues async repo analysis and streams SSE progress events (with polling fallback). |
| `POST /api/export` | Generates a self-contained static bundle under `.codemetro/exports/<owner>_<repo>/`. |
| `POST /api/shutdown` | Triggers clean server shutdown (used by the header menu). |

---

## 5. Frontend Architecture & Two-Stage UX

The frontend (`frontend/src/`) uses a **two-stage navigation model** coordinated by [`frontend/src/App.tsx`](frontend/src/App.tsx) and synchronized to the URL hash (`#repo=...&line=...&stop=...&blast=...&lens=...`) via [`urlState.ts`](frontend/src/data/urlState.ts).

```mermaid
flowchart TB
    App["App.tsx (Mode Detection, URL Hash Sync, Shortcuts, State)"]

    App --> TopBar["TopBar.tsx (Repo Picker, Stale HEAD Badge, Tools Menu)"]

    App -->|"Stage 1: activeLineId == null"| Stage1
    subgraph Stage1["Stage 1: Territory Overview"]
        Map["TransitMapSVG.tsx (Pan/Zoom, Lenses, Diff Overlay, Packets)"]
        Layout["octilinearLayout.ts (45/90 deg Routing, Hubs, Corridor Offsets)"]
        Deck["OverviewLineDeck.tsx (Repo Summary & Line Cards)"]
        Map --- Layout
    end

    App -->|"Stage 2: activeLineId != null"| Stage2
    subgraph Stage2["Stage 2: Scrolly-Stepper Split"]
        Strip["DockedLineStrip.tsx (Linear Track, Transfer Hops, Copy Link)"]
        Stepper["ScrollyStepper.tsx (Step Cards, In->Does->Out, Local Stops)"]
        Code["SpotlightCodePane.tsx (Source, Tokens, Blast Chips, Editor URI)"]
    end

    App -.->|"Modals & Drawers"| Tools
    subgraph Tools["First-PR Toolkit & Analysis"]
        GraphAlg["graphAlgorithms.ts (Blast Radius, Route Finder, Diff Impact, Metrics)"]
        RouteModal["RouteFinderModal.tsx (Cmd/Ctrl+K)"]
        FileDrawer["FileIndexDrawer.tsx"]
        AnalyzePop["AnalyzeRepoPopover.tsx"]
        RouteModal --- GraphAlg
    end
```

### Frontend Highlights

- **Bootstrapping (`apiClient.ts`)**: On startup, `detectStaticBundle()` fetches `./data/manifest.json`. If present with `mode: "static"`, it loads `./data/repo.json` and runs completely offline (disabling live-only actions like Analyze, Diff, and Export). Otherwise, it enters `"live"` mode against `/api/*`.
- **Octilinear Map Engine (`octilinearLayout.ts`)**: Pure TypeScript geometry module that places stations on a `(col, row)` grid, aligns Transfer Hubs across lines, routes 45°/90° segments with parallel corridor lane separation and rounded corners, prevents hub label overlaps, and attaches HTTP seam pill coordinates.
- **Client-Side Graph Toolkit (`graphAlgorithms.ts`)**: Runs directly on `bundle.edges` and `bundle.files` in the browser:
  - **Blast Radius**: Up to 3-hop upstream (`reverse`) and downstream (`forward`) BFS + affected lines + linked tests.
  - **Diff Impact**: Maps changed files from `/diff` to 2-hop upstream callers, affected lines, and linked tests.
  - **Route Finder (`⌘K`)**: Weighted BFS (`http_seam` → `call` → `import` → `test_link`, with undirected fallback) between any two indexed files.
  - **Map Lenses**: Computes normalized 90-day hotspot scores, single-author bus-factor flags, and linked test counts per station.
- **Scrolly-Stepper Synchronization (`ScrollyStepper.tsx` + `SpotlightCodePane.tsx`)**: Scrolling step cards updates the active station via `IntersectionObserver` (with programmatic scroll locks to prevent feedback loops), moving the live packet dot in `DockedLineStrip` and spotlighting the corresponding line range in `SpotlightCodePane` (with deep links to `vscode://` or `cursor://`).

---

## 6. Security & Trust Boundaries

CodeMetro is designed to run **strictly on localhost** while safely inspecting untrusted repositories:

- **Loopback & CSRF Enforcement**: `cli.py`, `api/server.py`, and `frontend/dev.ts` restrict hosts to `127.0.0.1`/`localhost`, reject non-local `Host`/`Origin`/`Referer` headers and `Sec-Fetch-Site: cross-site` requests, and set `X-Frame-Options: DENY` and a strict `Content-Security-Policy`.
- **Symlink & Path Containment**: [`fs_utils.py`](backend/src/codemetro/fs_utils.py) walks directories with `followlinks=False`, opens files with `O_NOFOLLOW` (`read_bytes_nofollow`), and verifies every path stays inside the repository root (`safe_repo_target`).
- **Sensitive File Scrubbing**: `is_sensitive_file()` filters out `.env*`, private keys (`*.pem`, `*.key`, `id_rsa`, `id_ed25519`), `*secret*`, `*credential*`, `*password*`, and credential folders across AST scanning, `/source`, `/diff`, static export bundling, and cloud LLM calls (`allow_cloud` disables cloud providers if any stop touches a sensitive path).
- **Hardened Git Invocations**: [`git_history.py`](backend/src/codemetro/analyzer/git_history.py) passes `_SAFE_GIT_FLAGS` (`core.hooksPath=/dev/null`, `core.symlinks=false`, `protocol.file.allow=never`, `http.followRedirects=false`, etc.) and validates remote URLs against private/non-public IPs and embedded credentials before cloning.
- **Export Path Scrubbing**: `exporter.py` clears local filesystem `repo.source` paths from `data/repo.json` and guards against overwriting protected directories.

---

## 7. Repository Layout & Where to Make Changes

```text
.
├── pyproject.toml                   # Python package metadata, ruff & pytest config
├── package.json                     # Root convenience scripts (`bun dev`, `serve`, `stop`)
├── backend/
│   ├── src/codemetro/
│   │   ├── cli.py                   # CLI commands: analyze, list, serve, dev, stop, export
│   │   ├── dev_runner.py            # Dev process supervisor, server.json tracking, `stop`
│   │   ├── models.py                # Domain dataclasses & dict serialization
│   │   ├── fs_utils.py              # Safe file I/O, symlink guards, sensitive-file filter
│   │   ├── analyzer/
│   │   │   ├── pipeline.py          # Top-level analysis orchestrator
│   │   │   ├── treesitter_core.py   # Language parsers, symbols, calls, routes, HTTP calls
│   │   │   ├── semantic.py          # README/ARCHITECTURE/docs/manifest context parser
│   │   │   ├── git_history.py       # Repo cloning, 90-day git signals, live git diff
│   │   │   ├── graph_builder.py     # Import resolution, HTTP seams, test links, entrypoints
│   │   │   ├── journey_synthesizer.py # Express line tracing, Local stops, AST summaries
│   │   │   └── llm_synthesizer.py   # Optional grounded LLM narrative enrichment
│   │   ├── storage/
│   │   │   ├── store.py             # Atomic JSON bundle storage & index.json catalog
│   │   │   └── llm_cache.py         # SQLite WAL content-addressed LLM cache
│   │   └── api/
│   │       ├── server.py            # Stdlib HTTP/1.1 API, SSE job stream, static SPA server
│   │       └── exporter.py          # Static site exporter, transit-map.svg, badge.svg
│   └── tests/                       # Pytest suite (analyzer, dev_runner, store & server)
└── frontend/
    ├── dev.ts                       # Bun HMR dev server & /api/* proxy
    ├── build.ts                     # Production Bun + Tailwind bundler -> frontend/dist/
    └── src/
        ├── App.tsx                  # Root state, static/live init, Stage 1/2 switching
        ├── components/              # TopBar, ScrollyStepper, SpotlightCodePane, modals/drawers
        ├── data/                    # apiClient, graphAlgorithms, urlState, codeHighlight, types
        └── transit/                 # octilinearLayout.ts & TransitMapSVG.tsx (+ tests)
```

### Quick Guide for Common Tasks

| Goal | Starting Point |
| :--- | :--- |
| Add support for a new programming language | Register grammar & extractors in `analyzer/treesitter_core.py`, then add import resolution in `analyzer/graph_builder.py` and syntax keywords in `frontend/src/data/codeHighlight.ts`. |
| Adjust how Transit Lines or Local stops are picked | Tune scoring weights or stop construction in `analyzer/graph_builder.py` (`_rank_entrypoints`) and `analyzer/journey_synthesizer.py` (`_trace_chain`, `_build_local_stops`). |
| Add a new API endpoint | Add a `@_route(...)` method on `TransitRequestHandler` in `api/server.py` and a typed wrapper in `frontend/src/data/apiClient.ts`. |
| Add a new Map Lens or overlay | Extend `MapLens` in `frontend/src/data/types.ts` + `urlState.ts`, compute signals in `graphAlgorithms.ts`, and render ring styles in `TransitMapSVG.tsx`. |
| Modify octilinear map geometry | Update `frontend/src/transit/octilinearLayout.ts` and verify with `bun test` (`octilinearLayout.test.ts`). |

---

## 8. Local Development & Verification

```bash
# 1. Install dependencies & build frontend
uv sync --extra dev
(cd frontend && bun install && bun run build)

# 2. Analyze a repository and launch dev mode (Backend :8787 + Bun HMR :5173)
uv run codemetro analyze . --llm off
bun dev

# 3. Backend formatting, linting, and tests
uv run ruff format --check backend/src backend/tests
uv run ruff check backend/src backend/tests
uv run --extra dev pytest -v

# 4. Frontend formatting, typecheck, lint, unit tests, and production build
cd frontend && bun fmt --no-script --check && bun check && bun run lint && bun test && bun run build
```

# Cypher - Local AI Interface

A local AI chat application built for **Ollama** (configured for **Qwen 3.5 9B**) with **Think Mode** support, embedded **SQLite** conversation persistence, and a multi-stage **Web Search & Content Extraction** pipeline powered by **SearXNG**.

---

## Architecture & Workflow

Cypher combines local model inference with privacy-respecting metasearch, deterministic webpage extraction, and embedded SQLite persistence. When Web Search is enabled, queries pass through a multi-stage pipeline constrained to a character/token prompt budget before generating an answer with source-linked citations.

```mermaid
flowchart TD
    User(["User Query"]) --> CheckSearch{"Web Search Enabled?"}
    
    %% Direct Path
    CheckSearch -- "No" --> OllamaDirect["Direct Ollama Query /api/chat"]
    OllamaDirect --> StreamAnswer["Stream Final Answer"]

    %% Web Search Pipeline
    CheckSearch -- "Yes" --> Stage1["Stage 1: Qwen Heading Generation<br/>Date-aware search query"]
    Stage1 --> Stage2["Stage 2: SearXNG Search Query<br/>Retrieve up to 10 results"]
    Stage2 --> FilterRank["Deduplication & Relevance Ranking<br/>Select up to 8 relevant results"]
    FilterRank --> Extractor["Webpage Content Extractor<br/>Pool Concurrency: 3 - SSRF Guard"]
    
    subgraph ExtractionStage ["Content Extraction & Normalization"]
        direction TB
        SSRF["SSRF & Security Validation"] --> SafeFetch["Safe HTTP Fetch / Size Limit 2MB"]
        SafeFetch --> Parser["Mozilla Readability + LinkeDOM"]
        SafeFetch --> GitHub["GitHub Raw README Extraction"]
        Parser --> Scoring["Deterministic Section Scoring & Budgeting"]
        GitHub --> Scoring
    end
    
    Extractor --> ExtractionStage
    Scoring --> Stage3Prompt["Stage 3: Augmented Prompt Synthesis<br/>Retrieved excerpts, code blocks, source IDs"]
    Stage3Prompt --> QwenStage3["Qwen 3.5 9B Answer Generation"]
    QwenStage3 --> StreamAnswer
```

---

## Key Features

### 1. Local AI Integration
- **Ollama Integration**: Communicates with the host Ollama daemon (`/api/chat`, `/api/tags`).
- **Qwen 3.5 9B Support**: Configured to leverage Qwen's instruction following and thinking output.
- **Streaming Responses**: Token-by-token SSE streaming with generation metrics (tokens/sec, evaluation time, token count).
- **Think Mode**:
  - Streams and parses model-provided thinking content (`message.thinking` or `<think>...</think>` blocks returned by Ollama when thinking is enabled). Thinking-output support and formatting may vary depending on the selected Ollama model.
  - Collapsible Thought Process block with execution timers and copy support.
  - Independent toggle switches on both the header and chat input.
- **Model Detection & Settings**:
  - Auto-detects installed Ollama models (`qwen3.5:9b`, `qwen3.5:4b`, etc.).
  - Sampling temperature slider (`0.0` to `1.5`) and custom system prompt support.

### 2. SQLite Conversation Persistence
- **Embedded SQLite (`better-sqlite3`)**: Stores conversations, messages, generation metrics, and web search source metadata in a normalized schema (`conversations`, `messages`, `message_sources`) with WAL mode (`journal_mode = WAL`), foreign key enforcement (`ON DELETE CASCADE`), and a 5-second busy timeout (`busy_timeout = 5000`).
- **Chat Pinning**: Pin and unpin conversations in the sidebar (`is_pinned`), keeping pinned chats ordered at the top while preserving chronological sorting (`updated_at DESC`) for unpinned chats.
- **Streaming Discipline**: Only finalized user and assistant messages are persisted to SQLite; intermediate streaming states are not written as permanent records.
- **Legacy Migration**: One-time idempotent migration imports existing `localStorage` sessions (`cypher_sessions` / `cypher_messages`) into SQLite without deleting legacy browser data.

### 3. Intelligent Web Search Workflow
- **Independent Controls**: Web Search and Think Mode operate independently or simultaneously. Starter cards such as *Real-time Web Search* automatically enable Web Search when clicked.
- **Stage 1 – Date-Aware Search Heading Generation**:
  - The user query is first sent to Qwen with a dedicated query generator instruction.
  - Incorporates temporal modifiers (such as `"latest"` when no date is supplied, or preserves explicit dates/ranges).
- **Stage 2 – SearXNG Metasearch**:
  - Queries the local SearXNG service requesting up to 10 initial results across configured search engines.
- **Deduplication & Relevance Ranking**:
  - URL normalization strips tracking parameters (`utm_*`, `fbclid`, etc.) and removes duplicates.
  - Relevance ranking prioritizes technical documentation, GitHub repositories, developer blogs, tutorials, and working code.
  - Penalizes generic news portals, tabloid aggregators, and results matching only filler words.
  - Selects up to 8 relevant results (`maxSelectedSearchResults`), preferring fewer high-relevance results over filling quotas.

### 4. Selected Webpage Content Extraction
- **Selective Extraction**: Fetches up to 8 top-ranked search results and extracts main readable text, headings, lists, tables, and formatted code blocks (`<pre><code>`), rather than relying solely on search snippets.
- **Mozilla Readability & LinkeDOM**: Lightweight DOM parsing in Node.js without headless browsers or Python scrapers.
- **Specialized Handling**:
  - **GitHub Repositories**: Extracts raw README markdown (`raw.githubusercontent.com`), preserving installation steps and usage examples.
  - **Documentation & Tutorials**: Preserves function signatures, parameter tables, and implementation steps.
- **Deterministic Programmatic Scoring & Budgeting**:
  - Scores sections based on keyword density, presence of code, API definitions, and dates without additional LLM calls.
  - Enforces a maximum of `6,000` readable characters per page and a global extracted content budget of `6,000` characters (estimated at approximately `1,500` tokens; actual token count varies by model/content) across up to `5` sources passed to Qwen.

### 5. AI Answer Generation & Source-Linked Citations
- **Stage 3 Synthesis**: Qwen receives the original user question, generated search heading, search snippets, extracted webpage content (when available), and source identifiers (`[S1]`, `[S2]`).
- **Source-Linked Attribution**:
  - Source identifiers in generated markdown (`[S1]`, `[S2]`) resolve in the UI to the genuine SearXNG URLs returned for that query.
  - Source cards display title, domain, engine, published date, and extraction status (`Extracted`, `Unavailable`, `Failed`).

### 6. Security & Performance
- **SSRF Protection** ([`server/contentExtractor.ts`](server/contentExtractor.ts)): Outbound extraction requests are guarded against Server-Side Request Forgery:
  - Only `http:` and `https:` protocols allowed.
  - Rejects embedded URL credentials (`user:pass@`), `localhost`, `.localhost`, `.local`, and `.internal`.
  - DNS resolution validation before connection: blocks `0.0.0.0/8`, loopback (`127.0.0.0/8`, `::1`), private networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), link-local (`169.254.0.0/16`, `fe80::/10`), IPv6 unique local (`fc00::/7`), CGNAT (`100.64.0.0/10`), multicast, and reserved/test-net IP ranges.
  - Restricted internal and service ports (`11434`, `8080`, `3001`, `5173`, `22`, `25`, `23`, `3306`, `5432`, `6379`, `27017`).
  - Manual redirect inspection with a maximum limit of `3` hops.
- **Performance Limits** ([`server/searchConfig.ts`](server/searchConfig.ts)):
  - Concurrency pool: at most `3` simultaneous webpage fetch requests.
  - Fetch timeout: `10` seconds per request.
  - Download cap: `2 MB` (`2,097,152` bytes) response stream limit per webpage.

---

## Configuration

Resource limits and search extraction behavior are configured in [`server/searchConfig.ts`](server/searchConfig.ts):

| Setting | Default | Description |
| :--- | :--- | :--- |
| `initialSearchResults` | `10` | Maximum candidate results retrieved from SearXNG |
| `maxSelectedSearchResults` | `8` | Maximum ranked search results selected for extraction |
| `concurrentWebpageRequests` | `3` | Concurrency limit for fetching webpages |
| `requestTimeoutMs` | `10000` | Fetch request timeout (in milliseconds) |
| `maxDownloadedHtmlBytes` | `2097152` | Download stream limit per page (2 MB) |
| `maxExtractedCharsPerPage` | `6000` | Maximum readable characters extracted per webpage |
| `maxSourcesPassedToQwen` | `5` | Maximum sources with extracted content passed to Qwen |
| `totalExtractedContentBudgetChars` | `6000` | Global extracted content character budget (approx. 1,500-token estimate) |
| `maxRedirectHops` | `3` | Maximum HTTP redirect hops permitted with SSRF re-check |

### Environment Variables

| Variable | Native Dev (`.env.development` example) | Docker Production ([`docker-compose.yml`](docker-compose.yml)) | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | `3001` | `3001` | Express API listening port |
| `HOST` | `127.0.0.1` | `0.0.0.0` (container-internal) | Express bind address |
| `CYPHER_PORT` | `5173` (Vite dev server) | `3000` (Nginx on `127.0.0.1`) | Host port serving the frontend |
| `DATABASE_PATH` | `/home/$USER/localmind/database/cypher.db` *(host path)* | `/data/cypher.db` *(in `cypher_data` volume)* | SQLite database file path |
| `OLLAMA_BASE_URL` | `http://172.17.0.1:11434` *(host Docker bridge IP)* | `http://host.docker.internal:11434` | Host Ollama API endpoint |
| `SEARXNG_BASE_URL` | `http://127.0.0.1:8080` | `http://searxng:8080` | SearXNG API endpoint |

> **Note for new installations:** Adjust `DATABASE_PATH` in `.env.development` (for native development) and host bind-mount paths in [`docker-compose.yml`](docker-compose.yml) to match your local machine's directories.

---

## Getting Started

### Prerequisites

1. **Ollama & Qwen 3.5 9B (Native on Host)**:
   Ollama runs natively on the host (not inside Docker) to preserve direct GPU access. Ensure Ollama is running and has `qwen3.5:9b` downloaded:
   ```bash
   ollama pull qwen3.5:9b
   ```
   **Ollama Host Networking**:
   - In the current host setup, Ollama listens on the Docker bridge IP (`172.17.0.1:11434`) rather than public `0.0.0.0` so its API is not exposed externally.
   - Docker containers (`cypher-api`) connect to the host Ollama daemon via `http://host.docker.internal:11434`, mapped through `extra_hosts: ["host.docker.internal:host-gateway"]` in [`docker-compose.yml`](docker-compose.yml).
   - Note that `172.17.0.1` is specific to the current host's Docker bridge interface and may differ on another machine.

2. **Runtime Tooling** (choose based on how you run Cypher):
   - **Docker Production**: The current production deployment uses Docker Compose to run the frontend, backend, and SearXNG services, so Docker Engine and Docker Compose must be installed on the host before following the Docker deployment instructions (see the [official Docker installation documentation](https://docs.docker.com/engine/install/)). SearXNG is included directly in [`docker-compose.yml`](docker-compose.yml) — do not install or run a separate SearXNG instance.
   - **Native Development**: Node.js 22+ and npm (runs the Express backend and Vite frontend directly on the host; Docker is only needed if you launch SearXNG via `docker compose up -d searxng`).

---

### Option A: Docker Compose Deployment (Production)

Cypher manages all three services together on the `cypher-net` bridge network via [`docker-compose.yml`](docker-compose.yml):

- **`cypher-app`** ([`Dockerfile.frontend`](Dockerfile.frontend)): Multi-stage React/Vite build served by `nginx:1.27-alpine` on `127.0.0.1:3000`, proxying `/api/` to `cypher-api:3001` via [`nginx.conf`](nginx.conf) with dynamic Docker DNS resolution (`127.0.0.11`, `valid=10s`) and SSE buffering disabled.
- **`cypher-api`** ([`Dockerfile.backend`](Dockerfile.backend)): Compiled Node.js 22 / Express backend running as non-root `node`, persisting embedded SQLite in the `cypher_data` named volume (`/data/cypher.db`), and connecting to host Ollama (`http://host.docker.internal:11434`) and internal SearXNG (`http://searxng:8080`).
- **`searxng`** (`localmind-searxng`): `searxng/searxng:latest` bound locally to `127.0.0.1:8080:8080` with a `/healthz` health check, mounting host config into `/etc/searxng:rw` and persistent cache in the Compose-managed `searxng_cache` named volume (`/var/cache/searxng`).

#### Before Starting on a Fresh Machine

1. **Prepare the SearXNG configuration directory**:
   - Ensure the host SearXNG config directory exists and contains `settings.yml` with `json` output enabled under `search.formats` (alongside `html`).
   - In [`docker-compose.yml`](docker-compose.yml), the `searxng` service currently mounts `/home/sidharth/localmind/searxng/config:/etc/searxng:rw` as an example/current-machine host path. When deploying on another machine, update the host-side bind-mount path to match your local directory while keeping the container destination `/etc/searxng` unchanged.
   - The `searxng_cache` named volume (`/var/cache/searxng`) is created automatically by Docker Compose on `docker compose up -d --build` and persists across container recreation and normal `docker compose down`.
2. **Prepare the environment file**:
   ```bash
   cd cypher
   cp .env.example .env
   ```
   Review `.env` (see [`.env.example`](.env.example)) and adjust values if needed.

#### Start, Inspect, Update, and Stop

```bash
# Build images and start all three services
docker compose up -d --build

# Check service status and health checks
docker compose ps

# Stream logs across searxng, cypher-api, and cypher-app
docker compose logs -f

# Verify frontend proxy, API, Ollama, SearXNG, and SQLite health
curl -s http://localhost:3000/api/health

# Rebuild and recreate after code updates (preserves cypher_data and searxng_cache)
docker compose up -d --build --force-recreate

# Stop all three services without removing named volumes
docker compose down
```

> [!WARNING]
> **SQLite & Volume Persistence Warning:** Embedded SQLite data is stored in the `cypher_data` Docker named volume (`/data/cypher.db`). Always back up the database before performing destructive Docker volume operations. Normal `docker compose down` preserves named volumes, whereas `docker compose down -v` permanently removes both `cypher_data` and `searxng_cache` — do not run `docker compose down -v` unless you intentionally want to delete all persistent application data.

Open `http://127.0.0.1:3000` in your browser.

---

### Option B: Native Development

Native development runs the Express TypeScript backend (`tsx watch --env-file-if-exists=.env.development`) and Vite dev server (`http://localhost:5173`, proxying `/api` to `127.0.0.1:3001` via [`vite.config.ts`](vite.config.ts)), without needing to run the full production stack (`cypher-app` and `cypher-api`):

1. Ensure `.env.development` is configured for your host with the host-side service URLs (for example, `OLLAMA_BASE_URL=http://172.17.0.1:11434`, `SEARXNG_BASE_URL=http://127.0.0.1:8080`, and a valid `DATABASE_PATH`).
2. Start SearXNG independently on `127.0.0.1:8080` using the project's Docker Compose service (Docker must be running):
   ```bash
   docker compose up -d searxng
   ```
3. Install dependencies and start both native processes:
   ```bash
   cd cypher
   npm install
   npm run dev
   ```

Open `http://localhost:5173`.

---

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, Lucide Icons, KaTeX (`rehype-katex`, `remark-math`, `remark-gfm`).
- **Backend**: Node.js 22, Express 5, TypeScript, Server-Sent Events (SSE).
- **Database**: Embedded SQLite (`better-sqlite3`, WAL mode).
- **Search & Extraction**: SearXNG, `@mozilla/readability`, `linkedom`.
- **Inference Engine**: Ollama REST API (`qwen3.5:9b`).
- **Deployment**: Docker, Docker Compose, Nginx.

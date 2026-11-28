# Cypher - Local AI Interface

A local AI chat application built for **Ollama** (configured for **Qwen 3.5 9B**) with **Think Mode** reasoning, persistent **SQLite** conversation storage, and a multi-stage **Web Search & Content Extraction** pipeline powered by **SearXNG**.

---

## Architecture & Workflow

Cypher combines local model inference with privacy-respecting metasearch, deterministic webpage extraction, and embedded SQLite persistence. When Web Search is enabled, queries pass through a multi-stage pipeline designed around Qwen's context budget before generating an answer with verified citations.

```mermaid
flowchart TD
    User(["User Query"]) --> CheckSearch{"Web Search Enabled?"}
    
    %% Direct Path
    CheckSearch -- "No" --> OllamaDirect["Direct Ollama Query /api/chat"]
    OllamaDirect --> StreamAnswer["Stream Final Answer"]

    %% Web Search Pipeline
    CheckSearch -- "Yes" --> Stage1["Stage 1: Qwen Heading Generation<br/>Date-aware search query"]
    Stage1 --> Stage2["Stage 2: SearXNG Search Query<br/>Retrieve up to 10 results"]
    Stage2 --> FilterRank["Deduplication & Relevance Ranking<br/>Select best 5–8 results"]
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
- **Qwen 3.5 9B Support**: Configured to leverage Qwen's instruction following and reasoning capabilities.
- **Streaming Responses**: Token-by-token SSE streaming with generation metrics (tokens/sec, evaluation time, token count).
- **Think Mode (Reasoning Blocks)**:
  - Dynamic streaming and parsing of internal step-by-step reasoning tokens (`message.thinking` or `<think>...</think>`).
  - Collapsible Thought Process block with execution timers and copy support.
  - Independent toggle switches on both the header and chat input.
- **Model Detection & Settings**:
  - Auto-detects installed Ollama models (`qwen3.5:9b`, `qwen3.5:4b`, etc.).
  - Sampling temperature slider (`0.0` to `1.5`) and custom system prompt support.

### 2. SQLite Conversation Persistence
- **Embedded SQLite (`better-sqlite3`)**: Stores conversations, messages, generation metrics, and web search source metadata in a normalized schema (`conversations`, `messages`, `message_sources`) with WAL mode (`journal_mode = WAL`), foreign key enforcement (`ON DELETE CASCADE`), and a 5-second busy timeout.
- **Chat Pinning**: Pin and unpin conversations in the sidebar (`is_pinned`), keeping pinned chats ordered at the top while preserving chronological sorting for unpinned chats.
- **Streaming Discipline**: Only finalized user and assistant messages are persisted to SQLite; intermediate streaming states are not written as permanent records.
- **Legacy Migration**: One-time idempotent migration imports existing `localStorage` sessions (`cypher_sessions` / `cypher_messages`) into SQLite without deleting legacy browser data.

### 3. Intelligent Web Search Workflow
- **Independent Controls**: Web Search and Think Mode operate independently or simultaneously. Starter cards such as *Real-time Web Search* automatically enable Web Search when clicked.
- **Stage 1 – Date-Aware Search Heading Generation**:
  - The user query is first sent to Qwen with a dedicated query generator instruction.
  - Automatically incorporates temporal modifiers (such as `"latest"` when no date is supplied, or preserves explicit years/dates).
- **Stage 2 – SearXNG Metasearch**:
  - Queries the local SearXNG instance requesting up to 10 results across configured search engines.
- **Deduplication & Relevance Ranking**:
  - URL normalization strips tracking parameters (`utm_*`, `fbclid`, etc.) and removes duplicates.
  - Relevance ranking prioritizes technical documentation, GitHub repositories, developer blogs, tutorials, and working code.
  - Penalizes generic news portals, tabloid aggregators, and results matching only filler words.
  - Selects the best 5–8 results (preferring 4 high-relevance results over filling quotas).

### 4. Webpage Content Extraction
- **Full Content Retrieval**: Retrieves actual webpage text, headings, lists, tables, and formatted code blocks (`<pre><code>`).
- **Mozilla Readability & LinkeDOM**: Lightweight DOM parsing in Node.js without headless browsers or Python scrapers.
- **Specialized Handling**:
  - **GitHub Repositories**: Extracts raw README markdown (`raw.githubusercontent.com`), preserving installation steps and usage examples.
  - **Documentation & Tutorials**: Preserves function signatures, parameter tables, and implementation steps.
- **Deterministic Programmatic Scoring**:
  - Scores sections based on keyword density, presence of code, API definitions, and dates without additional LLM calls.
  - Enforces per-page (`6,000` characters) and total content budgets (`6,000` characters total across up to 5 sources) to fit Qwen's context window.

### 5. AI Answer Generation & Citations
- **Stage 3 Synthesis**: Qwen receives the original user question, generated search heading, excerpts, extracted webpage content, and source identifiers (`[S1]`, `[S2]`).
- **Source Attribution**:
  - Source identifiers in generated markdown (`[S1]`, `[S2]`) resolve to genuine SearXNG URLs.
  - Source cards display title, domain, engine, published date, and extraction status (`Extracted`, `Unavailable`, `Failed`).

### 6. Security & Performance
- **SSRF Protection**: Outbound extraction requests are guarded against Server-Side Request Forgery:
  - Only HTTP and HTTPS protocols allowed.
  - Rejects `localhost`, `.local`, `.internal`, and embedded URL credentials (`user:pass@`).
  - DNS resolution validation before connection: blocks loopback (`127.0.0.0/8`, `::1`), private networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), link-local (`169.254.0.0/16`), CGNAT, and reserved IP ranges.
  - Restricted internal application ports (`11434`, `8080`, `3001`, `5173`).
  - Manual redirect inspection with a maximum limit of 3 hops.
- **Performance Limits**:
  - Concurrency pool: at most 3 simultaneous webpage fetch requests.
  - Fetch timeout: 10 seconds per request.
  - Download cap: 2 MB response stream limit per webpage.

---

## Configuration

Resource limits and search extraction behavior are configured in [`server/searchConfig.ts`](file:///home/sidharth/Documents/cypher/server/searchConfig.ts):

| Setting | Default | Description |
| :--- | :--- | :--- |
| `initialSearchResults` | `10` | Maximum candidate results retrieved from SearXNG |
| `maxSelectedSearchResults` | `8` | Maximum ranked search results chosen for extraction |
| `concurrentWebpageRequests` | `3` | Concurrency limit for fetching webpages |
| `requestTimeoutMs` | `10000` | Fetch request timeout (in milliseconds) |
| `maxDownloadedHtmlBytes` | `2097152` | Download stream limit per page (2 MB) |
| `maxExtractedCharsPerPage` | `6000` | Maximum readable characters extracted per webpage |
| `maxSourcesPassedToQwen` | `5` | Maximum sources with extracted content sent to Qwen |
| `totalExtractedContentBudgetChars` | `6000` | Global extracted content character budget |
| `maxRedirectHops` | `3` | Maximum HTTP redirect hops permitted with SSRF re-check |

### Environment Variables

| Variable | Native Dev (`.env.development`) | Docker Production (`docker-compose.yml`) | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | `3001` | `3001` | Express API listening port |
| `HOST` | `127.0.0.1` | `0.0.0.0` | Express bind address |
| `CYPHER_PORT` | `5173` (Vite) | `3000` (Nginx on `127.0.0.1`) | Frontend host port |
| `DATABASE_PATH` | `/home/sidharth/localmind/database/cypher.db` | `/data/cypher.db` | SQLite database file path |
| `OLLAMA_BASE_URL` | `http://172.17.0.1:11434` | `http://host.docker.internal:11434` | Host Ollama API endpoint |
| `SEARXNG_BASE_URL` | `http://127.0.0.1:8080` | `http://searxng:8080` | SearXNG API endpoint |

---

## Getting Started

### 1. Prerequisites

1. **Ollama & Qwen 3.5 9B (Native Host)**:
   Ensure Ollama is running on the host (listening on `172.17.0.1:11434` so both native dev and Docker containers via `host.docker.internal:11434` can reach it without exposing port `11434` publicly) with `qwen3.5:9b` downloaded:
   ```bash
   ollama pull qwen3.5:9b
   ```
2. **SearXNG Configuration & Cache**:
   SearXNG settings live on the host at `/home/sidharth/localmind/searxng/config/settings.yml` (with `json` format enabled) and its persistent cache volume is mounted at `/var/cache/searxng`.

### 2. Native Development

Install dependencies and launch both the Express backend (loading `.env.development`) and Vite frontend concurrently:

```bash
cd /home/sidharth/Documents/cypher
npm install
npm run dev
```

Open `http://localhost:5173`.

### 3. Docker Compose Deployment (Production)

Cypher manages all three services together on the `cypher-net` bridge network via [`docker-compose.yml`](file:///home/sidharth/Documents/cypher/docker-compose.yml):

- **`cypher-app`** ([`Dockerfile.frontend`](file:///home/sidharth/Documents/cypher/Dockerfile.frontend)): Multi-stage React/Vite build served by `nginx:1.27-alpine` on `127.0.0.1:3000`, proxying `/api/` to `cypher-api:3001` with dynamic Docker DNS resolution (`127.0.0.11`, `valid=10s`) and SSE buffering disabled.
- **`cypher-api`** ([`Dockerfile.backend`](file:///home/sidharth/Documents/cypher/Dockerfile.backend)): Compiled Node.js 22 / Express backend running as non-root `node`, persisting embedded SQLite in the `cypher_data` volume (`/data/cypher.db`), connecting to host Ollama (`http://host.docker.internal:11434` via `host-gateway`) and internal SearXNG (`http://searxng:8080`).
- **`searxng`** (`localmind-searxng`): `searxng/searxng:latest` bound locally to `127.0.0.1:8080`, preserving `/home/sidharth/localmind/searxng/config:/etc/searxng:rw`, the external cache volume at `/var/cache/searxng`, and a `/healthz` health check.

#### Start the full stack

```bash
cd /home/sidharth/Documents/cypher
cp -n .env.example .env
sudo docker compose up -d --build
```

Open `http://127.0.0.1:3000`.

#### Manage, verify, and update

```bash
# Check container status and health
sudo docker compose ps

# Follow logs across all three services
sudo docker compose logs -f

# Verify frontend proxy, API, Ollama, SearXNG, and SQLite health
curl -s http://localhost:3000/api/health

# Rebuild and recreate after code changes (preserves cypher_data and searxng_cache)
sudo docker compose up -d --build --force-recreate

# Stop all three services without removing volumes (never use -v if preserving data)
sudo docker compose down
```

---

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, Lucide Icons, KaTeX (`rehype-katex`, `remark-math`, `remark-gfm`).
- **Backend**: Node.js 22, Express 5, TypeScript, Server-Sent Events (SSE).
- **Database**: Embedded SQLite (`better-sqlite3`, WAL mode).
- **Search & Extraction**: SearXNG, `@mozilla/readability`, `linkedom`.
- **Inference Engine**: Ollama REST API (`qwen3.5:9b`).
- **Deployment**: Docker, Docker Compose, Nginx.

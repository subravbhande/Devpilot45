# DevPilot

**DevPilot** is a full-stack **Chat with Your Codebase** application powered by **Retrieval-Augmented Generation (RAG)**. Connect any public GitHub repository by URL or sign in with GitHub OAuth to sync your repositories, index source files into vector embeddings, and ask natural-language questions to receive grounded, streaming AI answers with file and line-number citations.

---

## Features

- **GitHub Integration:**
  - Add any public repository via URL (no login required), or sign in with **GitHub OAuth** to sync your repositories (`GITHUB_SYNC`).
  - Encrypts stored GitHub OAuth access tokens with AES (`EncryptionService`).
- **Automated RAG Indexing Pipeline:**
  - Recursively fetches repository trees via the GitHub REST API.
  - Filters out build/dependency folders (`node_modules`, `target`, `dist`, `.git`, etc.), binaries, media, lockfiles, and files larger than `100 KB` (`CodeFileFilter`).
  - Splits source files into `1500`-character chunks with `200`-character overlap and line-range metadata (`CodeChunker`).
  - Generates `768`-dimensional embeddings using Gemini (`gemini-embedding-001`) in batches of `32` and stores them in PostgreSQL `pgvector` (`HNSW` index, `COSINE_DISTANCE`).
  - Live progress bar polling (`NEW` → `INDEXING` → `READY` / `FAILED`) in the UI.
- **Streaming AI Code Chat & Citations:**
  - Multi-turn chat sessions per repository (retaining the last 10 messages of conversation history).
  - Repository-isolated semantic search (`repoId` metadata filter, top `8` chunks, similarity threshold `0.5`).
  - Real-time **Server-Sent Events (SSE)** token streaming via Spring WebFlux `Flux` to React.
  - Renders Markdown responses with syntax-highlighted code blocks and **Referenced Files** (`filePath:startLine-endLine`) citations.

---

## Architecture

```text
React + Vite Frontend (:5173)
        |
        | REST + SSE (/api/* Vite proxy)
        v
Spring Boot Backend (:8080)
        |
        +---> GitHub REST API (OAuth2, Repo Tree, Raw Files)
        |
        +---> PostgreSQL 16 (:5433) via JPA / Hibernate
        |       (users, repositories, chat_sessions, chat_messages)
        |
        +---> Spring AI VectorStore -> PostgreSQL + pgvector
        |       (vector_store with 768-D HNSW cosine index)
        |
        +---> Google Gemini (OpenAI-compatible endpoint)
                - gemini-embedding-001 (Embeddings)
                - gemini-2.5-flash     (Streaming Chat)
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, React Router, `react-markdown`, `remark-gfm`, `react-syntax-highlighter` |
| **Backend** | Java 17, Spring Boot 3.4.1 (Web, WebFlux, Data JPA, Security, OAuth2 Client), Spring AI 1.0.0, Lombok, Jackson |
| **AI Models** | Google Gemini via OpenAI-compatible API (`gemini-2.5-flash`, `gemini-embedding-001`) |
| **Database** | PostgreSQL 16 + `pgvector` (`HNSW` index, `COSINE_DISTANCE`, 768 dimensions) |
| **Containerization** | Docker Compose (`pgvector/pgvector:pg16`) |

---

## Project Structure

```text
.
├── backend/                     # Spring Boot 3.4 + Spring AI backend
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/devpilot/
│       │   ├── config/          # AsyncConfig, SecurityConfig, WebConfig
│       │   ├── controller/      # AuthController, RepoController, ChatController
│       │   ├── dto/             # AuthDTO, RepoDTO, ChatDTO
│       │   ├── model/           # JPA entities & enums
│       │   ├── repository/      # Spring Data JPA repositories
│       │   └── service/         # RAG pipeline, GitHub client, auth, encryption
│       └── resources/
│           └── application.yml
├── frontend/                    # React 19 + Vite UI
│   ├── package.json
│   ├── vite.config.js           # Proxies /api -> http://localhost:8080
│   └── src/
│       ├── components/          # AddRepoModal
│       ├── layouts/             # DashboardLayout
│       ├── lib/                 # api.js (REST + SSE fetch helpers)
│       └── pages/               # LandingPage, Dashboard, Repositories, Chat
├── doc/                         # Project explanation & interview Q&A guides
│   ├── PROJECT_EXPLANATION.md
│   └── INTERVIEW_QA.md
├── docker-compose.yml           # PostgreSQL 16 + pgvector container
└── init.sql                     # Enables vector, hstore, uuid-ossp extensions
```

---

## Getting Started

### Prerequisites

- **Java 17+**
- **Node.js 18+ & npm**
- **Docker & Docker Compose** (or a PostgreSQL 16 instance with the `pgvector` extension installed)
- **Google Gemini API Key** (from Google AI Studio)
- **GitHub OAuth App** (optional, required only for GitHub login & private repo sync):
  - Homepage URL: `http://localhost:5173`
  - Authorization callback URL: `http://localhost:8080/api/auth/github/callback`

---

### 1. Start PostgreSQL with `pgvector`

```bash
docker compose up -d
```

This starts `pgvector/pgvector:pg16` on host port **`5433`** (`devpilot` database, user `devpilot`) and runs [`init.sql`](init.sql) to enable `vector`, `hstore`, and `uuid-ossp`.

---

### 2. Configure Environment Variables

Set the required environment variables before running the backend (configured in [`backend/src/main/resources/application.yml`](backend/src/main/resources/application.yml)):

| Variable | Description | Example / Default |
| :--- | :--- | :--- |
| `DB_PASSWORD` | PostgreSQL password | `devpilot123` (matches `docker-compose.yml`) |
| `AI_API_KEY` | Google Gemini API key | *(required for indexing & chat)* |
| `GITHUB_CLIENT_ID` | GitHub OAuth App Client ID | *(required for GitHub login)* |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth App Client Secret | *(required for GitHub login)* |
| `GITHUB_TOKEN` | Optional GitHub PAT for higher public API rate limits | `""` |
| `ENCRYPTION_KEY` | 16+ char secret used to AES-encrypt GitHub tokens | `0123456789abcdef0123456789abcdef` (change in prod) |
| `FRONTEND_URL` | Frontend origin for OAuth redirects & CORS | `http://localhost:5173` |
| `CORS_ORIGINS` | Allowed CORS origin | `http://localhost:5173` |

---

### 3. Run the Backend

From the `backend/` directory:

**Windows (PowerShell / CMD):**
```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

**macOS / Linux:**
```bash
cd backend
./mvnw spring-boot:run
```

The backend API starts on **`http://localhost:8080`**.

---

### 4. Run the Frontend

From the `frontend/` directory:

```bash
cd frontend
npm install
npm run dev
```

Open **`http://localhost:5173`** in your browser.

---

## REST API Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/auth/github` | Redirects to GitHub OAuth authorization page |
| `GET` | `/api/auth/github/callback` | Handles OAuth callback and creates session |
| `GET` | `/api/auth/me` | Returns the currently authenticated user |
| `POST` | `/api/auth/logout` | Invalidates the current HTTP session |
| `POST` | `/api/repos/url` | Adds a public GitHub repository by URL |
| `POST` | `/api/repos/sync` | Syncs repositories for the logged-in GitHub user |
| `GET` | `/api/repos` | Lists all connected repositories and indexing progress |
| `GET` | `/api/repos/{id}` | Fetches a single repository by ID |
| `POST` | `/api/repos/{id}/index` | Triggers repository indexing |
| `DELETE` | `/api/repos/{id}` | Deletes a repository |
| `POST` | `/api/chat/sessions` | Creates a new chat session for a repository |
| `GET` | `/api/chat/sessions?repoId={id}` | Lists chat sessions for a repository |
| `GET` | `/api/chat/sessions/{sessionId}/messages` | Loads message history for a session |
| `POST` | `/api/chat/sessions/{sessionId}/messages` | Sends a prompt and streams RAG tokens & citations via SSE |

---

## Documentation

- [`doc/PROJECT_EXPLANATION.md`](doc/PROJECT_EXPLANATION.md) — Step-by-step architecture and codebase walkthrough.
- [`doc/INTERVIEW_QA.md`](doc/INTERVIEW_QA.md) — Technical Q&A covering RAG, Spring Boot, PostgreSQL/pgvector, and React streaming.

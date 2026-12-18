# DevPilot — Complete Project & Code Explanation

> **How to use this guide (Interview in 2 Days):**
> You do **not** need to memorize every line of code. Focus on understanding **what problem DevPilot solves**, **how data moves step-by-step**, and **which classes handle each step**. For interview questions and answers, see [`INTERVIEW_QA.md`](./INTERVIEW_QA.md).

---

## 1. The Big Picture (Plain English, From Scratch)

### What is DevPilot?
**DevPilot** is a full-stack web application that lets a developer connect a GitHub repository and **chat with its codebase using AI** (Google Gemini), getting answers grounded in the actual source files with **file path and line number citations**.

### Why does this project exist?
Suppose you ask ChatGPT or Gemini: *"Where is authentication handled in my project?"*
1. A normal AI model **cannot see your private GitHub repository** (or a brand-new repository).
2. Even if you tried copy-pasting your whole project into a prompt, repositories have hundreds or thousands of files—it would **exceed the AI's context limit**, be **slow**, and **cost too much**.

**DevPilot solves this using RAG (Retrieval-Augmented Generation):**
Instead of sending the entire repository every time you ask a question, DevPilot prepares the repository **once** (indexing), and then for each question, it **searches and retrieves only the 8 most relevant code snippets** and sends just those snippets to Gemini.

### A Simple Real-Life Analogy for RAG
Think of an **open-book exam**:
- **Without RAG (normal LLM):** You take an exam purely from memory. You might guess or hallucinate if you never read that specific textbook.
- **Fine-Tuning:** You spend weeks memorizing the entire textbook before the exam (expensive, and outdated the moment the textbook changes).
- **RAG (DevPilot):** You organize the textbook with sticky-note index tabs (**Indexing**). When you get a question, you look up the exact relevant pages (**Retrieval**), read them, and write your answer citing page and line numbers (**Generation + Citations**).

### High-Level Architecture

```text
React + Vite Browser (http://localhost:5173)
        |
        | REST API + SSE Streaming (/api/* proxied by Vite)
        v
Spring Boot Backend (http://localhost:8080)
        |
        +---> GitHub REST API (OAuth2, Repo Tree, Raw File Content)
        |
        +---> PostgreSQL (:5433) via JPA / Hibernate
        |       (users, repositories, chat_sessions, chat_messages)
        |
        +---> Spring AI VectorStore -> PostgreSQL + pgvector
        |       (vector_store table with 768-D HNSW cosine index)
        |
        +---> Google Gemini (via OpenAI-compatible API)
                - gemini-embedding-001 (768-dimensional embeddings)
                - gemini-2.5-flash (streaming chat answers)
```

---

## 2. Tech Stack Explained Simply

| Layer | Technology | Version / Config in Project | Why It Is Used |
| :--- | :--- | :--- | :--- |
| **Frontend** | React + Vite | React `19.2.8`, Vite `8.2.0` | Fast single-page UI; Vite proxies `/api` to backend `:8080` so session cookies work cleanly on `:5173`. |
| **Routing & Markdown** | `react-router-dom`, `react-markdown`, `remark-gfm`, `react-syntax-highlighter` | `7.18.2`, `10.1.0`, `4.0.1`, `16.1.1` | Multi-page navigation + rendering AI Markdown replies, tables, and syntax-highlighted code blocks. |
| **Backend** | Java + Spring Boot | Java `17`, Spring Boot `3.4.1` | REST API, dependency injection, JPA ORM, and reactive streaming (`WebFlux` `Flux`). |
| **AI Framework** | Spring AI | `1.0.0` (`spring-ai-starter-model-openai`, `spring-ai-starter-vector-store-pgvector`) | Provides clean Java abstractions (`ChatClient`, `VectorStore`, `Document`, `SearchRequest`) without raw HTTP boilerplate. |
| **LLM & Embeddings** | Google Gemini (via OpenAI-compatible endpoint) | Chat: `gemini-2.5-flash` (temp `0.3`), Embeddings: `gemini-embedding-001` (`768` dims) | Gemini exposes an OpenAI-compatible API (`generativelanguage.googleapis.com/v1beta/openai`), letting Spring AI's OpenAI starter talk to Gemini via config alone. |
| **Database & Vector Store** | PostgreSQL 16 + `pgvector` | Docker `pgvector/pgvector:pg16` on host port `5433` | One database stores both normal relational tables and 768-D embedding vectors (`vector_store` with `HNSW` + `COSINE_DISTANCE`). |

---

## 3. Step-by-Step End-to-End Flows

There are **4 main runtime flows** in DevPilot. Understanding these 4 flows means you understand the entire system.

### Flow A: GitHub Login & Session Management
1. User clicks **Login with GitHub** (`<a href="/api/auth/github">` in `LandingPage.jsx` or `DashboardLayout.jsx`).
2. Vite proxies `/api/auth/github` to `AuthController.githubLogin()`, which calls `AuthService.getGitHubAuthUrl()` and returns HTTP `302 Found` redirecting the browser to `https://github.com/login/oauth/authorize` with `client_id`, `scope=read:user,repo`, and `redirect_uri=http://localhost:8080/api/auth/github/callback`.
3. After the user approves on GitHub, GitHub redirects to `/api/auth/github/callback?code=...`.
4. `AuthController.githubCallback()` calls `AuthService.handleGitHubCallback(code, session)`:
   - Exchanges `code` + `client_id` + `client_secret` at `https://github.com/login/oauth/access_token` for an `access_token`.
   - Calls `https://api.github.com/user` with `Bearer <access_token>` to get `id`, `login`, `name`, `email`, `avatar_url`.
   - Encrypts the GitHub `access_token` using `EncryptionService` (`AES/ECB/PKCS5Padding`) and saves/updates the `User` row in PostgreSQL.
   - Stores `session.setAttribute("userId", user.getId())` in the server's `HttpSession` (cookie-based session).
   - Redirects the user to `http://localhost:5173/dashboard/repositories`.
5. On every dashboard load, `DashboardLayout.jsx` calls `GET /api/auth/me` (`credentials: 'include'`) to check if the user is logged in.

> **Note:** Even though `spring-boot-starter-oauth2-client` is in `pom.xml`, `SecurityConfig` explicitly disables Spring Security's built-in `.oauth2Login()` and `.permitAll()`s endpoints. Authentication is handled manually in `AuthController` + `AuthService` using `HttpSession`.

---

### Flow B: Adding or Syncing Repositories
Users can add repositories in **two ways**:
1. **By Public URL (no login required):**
   - User pastes a URL like `https://github.com/owner/repo` on `LandingPage.jsx` or `AddRepoModal.jsx`.
   - Frontend sends `POST /api/repos/url` -> `RepoController.addByUrl()` -> `RepoService.addByUrl()`.
   - `RepoService` validates the URL with regex `GITHUB_URL_PATTERN`, extracts `owner` and `name` (stripping `.git`), checks `repoRepository.findByOwnerAndName(owner, name)` to avoid duplicates, fetches metadata from GitHub (`GET /repos/{owner}/{name}`), and saves a `Repository` entity with `source = URL_ADDED` and `indexStatus = NEW`.
2. **By Syncing GitHub Account (login required):**
   - User clicks **Sync** in `Repositories.jsx` -> `POST /api/repos/sync`.
   - `RepoController.syncRepos()` checks `authService.getCurrentUser(session)` (returns `401` if not logged in).
   - `RepoService.syncUserRepos(user)` decrypts the user's token and loops through GitHub pages (`page=1`, `per_page=100`, `affiliation=owner`), creating or updating each `Repository` with `source = GITHUB_SYNC`.

---

### Flow C: Repository Indexing (The Offline RAG Pipeline)
When the user clicks **Index** on a repository card in `Repositories.jsx`:

1. Frontend calls `POST /api/repos/{id}/index` -> `RepoController.indexRepo()` -> `IndexingService.startIndexing(id)`.
2. `IndexingService` resets the repository to `indexStatus = INDEXING`, `filesTotal = 0`, `filesProcessed = 0`, `chunkCount = 0`, `errorMessage = null`, `indexedAt = null`.
3. `doIndex(repo)` runs the preparation pipeline:
   - **Clean old vectors:** `deleteExistingVectors(repoId)` removes previous vectors for that repo.
   - **Fetch Git tree:** `GitHubApiClient.getRepoTree(owner, name, defaultBranch, token)` fetches the entire file tree recursively in a single API call (`?recursive=1`).
   - **Filter files:** `CodeFileFilter.filterIndexableFiles(tree)` keeps only `blob` entries `<= 100 KB` and skips build folders (`node_modules`, `target`, `dist`, `.git`), binaries, images, fonts, and lock files (`package-lock.json`, `yarn.lock`, etc.). Saves `filesTotal`.
   - **Download & chunk each file:** Loops through every path:
     - Calls `GitHubApiClient.getFileContent(...)` with `Accept: application/vnd.github.v3.raw`.
     - Skips blank files; catches per-file errors so one bad file doesn't stop the rest.
     - Calls `CodeChunker.chunkFile(filePath, content)` to split files into ~`1500`-character chunks with `200`-character overlap and line numbers (`startLine`, `endLine`).
     - Builds a Spring AI `Document` with formatted text (`File: <path> (lines <start>-<end>)\n\n<code>`) and metadata (`repoId`, `repoName`, `filePath`, `startLine`, `endLine`, `language`).
   - **Batch embed & store:** Every `32` documents (plus any remainder at the end), calls `vectorStore.add(batch)` -> Gemini generates 768-D embeddings -> pgvector saves them.
   - **Progress & rate limit:** Saves progress every `5` files and pauses `500 ms` every `10` files.
   - **Finish:** Marks `indexStatus = READY` and sets `indexedAt = LocalDateTime.now()` (or `FAILED` with a truncated 500-char `errorMessage` on fatal error).

Meanwhile, `Repositories.jsx` detects any repository with `indexStatus === 'INDEXING'` and **polls `GET /api/repos` every 3 seconds** to update the progress bar (`filesProcessed / filesTotal` and `chunkCount`).

---

### Flow D: Chat & Streaming RAG Answer (The Online RAG Pipeline)
When the user clicks **Chat** or **Open →** on a `READY` repository:
1. `Repositories.jsx` calls `POST /api/chat/sessions` with `{ repoId, title }` -> creates a `ChatSession` and navigates to `/dashboard/chat/:sessionId`.
2. `Chat.jsx` loads past messages via `GET /api/chat/sessions/{sessionId}/messages`.
3. When the user types a question and hits **Send**:
   - `Chat.jsx` immediately appends the user's bubble to local React state and sends `POST /api/chat/sessions/{sessionId}/messages` using `fetch()`.
   - `ChatController.sendMessage()` returns `Flux<String>` with `produces = MediaType.TEXT_EVENT_STREAM_VALUE` (Server-Sent Events).
   - Inside `ChatService.sendMessageStreaming(sessionId, userMessage)`:
     1. **Save User Message:** Persists `ChatMessage` (`role = USER`).
     2. **Load History:** Fetches messages for the session and keeps the **last 10 messages** for conversational context.
     3. **Vector Retrieval:** Calls `VectorSearchService.searchRepoContext(repo.getId(), userMessage, 8)`:
        - Embeds `userMessage` using `gemini-embedding-001`.
        - Searches pgvector for up to **8** closest chunks with `similarityThreshold(0.5)` and metadata filter `repoId == '<id>'`.
     4. **Build Prompt & Citations:**
        - Formats retrieved chunks as `--- File: <path> (lines <start>-<end>) ---\n<text>` inside the **system prompt**.
        - Builds a JSON array of citations (`filePath`, `startLine`, `endLine`).
        - Combines previous history + current user message into the **user prompt**.
     5. **Stream from Gemini:** Calls `chatClient.prompt().system(systemPrompt).user(fullPrompt).stream().content()`.
        - Each streamed text chunk is wrapped in `StreamEvent(type="token", content=token)` and pushed immediately to the browser.
     6. **Finalize (`concatWith(Flux.defer(...))`):** Once Gemini finishes streaming:
        - Saves the complete `ASSISTANT` message + `citations` JSON in `chat_messages`.
        - If this was the first message (`history.size() <= 1`), updates the `ChatSession` title to the first 50 characters of the question.
        - Emits a `"citation"` event and a `"done"` event.
   - On the frontend, `Chat.jsx` reads the HTTP response stream using `response.body.getReader()` + `TextDecoder`, splits SSE blocks on `\r?\n\r?\n`, parses `data:` JSON, throttles UI re-renders with `requestAnimationFrame`, renders Markdown + syntax-highlighted code blocks, and displays the **Referenced Files** chips below the answer.

---

## 4. Complete Codebase Reference ("All About Code")

### 4.1 Infrastructure & Configuration

| File | What It Does |
| :--- | :--- |
| [`docker-compose.yml`](../docker-compose.yml) | Runs `pgvector/pgvector:pg16` (`devpilot-db`), DB `devpilot`, user `devpilot`, port `5433:5432`, persistent volume `pgdata`, and runs `init.sql` on first boot. |
| [`init.sql`](../init.sql) | Enables PostgreSQL extensions `vector`, `hstore`, and `uuid-ossp`. |
| [`backend/pom.xml`](../backend/pom.xml) | Maven build for Spring Boot `3.4.1`, Java `17`, Spring AI `1.0.0`, Web + WebFlux, JPA, Security, OAuth2 Client, OpenAI model starter, pgvector store starter, PostgreSQL, Lombok, Jackson. |
| [`application.yml`](../backend/src/main/resources/application.yml) | Configures port `8080`, Postgres datasource (`localhost:5433/devpilot`), Hibernate `ddl-auto: update`, Gemini OpenAI-compatible URL/models (`gemini-2.5-flash`, `gemini-embedding-001`, 768 dims), pgvector (`HNSW`, `COSINE_DISTANCE`, `initialize-schema: true`), encryption key, GitHub token, and CORS frontend URL. |
| [`DevPilotApplication.java`](../backend/src/main/java/com/devpilot/DevPilotApplication.java) | Spring Boot entry point with `@SpringBootApplication` and `@EnableAsync`. |
| [`AsyncConfig.java`](../backend/src/main/java/com/devpilot/config/AsyncConfig.java) | Defines the `"indexingExecutor"` `ThreadPoolTaskExecutor` bean (`corePoolSize=2`, `maxPoolSize=5`, `queueCapacity=25`, thread prefix `"indexing-"`). |
| [`SecurityConfig.java`](../backend/src/main/java/com/devpilot/config/SecurityConfig.java) | Disables CSRF, `oauth2Login`, `formLogin`, and `httpBasic`; sets CORS for `app.frontend-url` with `allowCredentials(true)` and exposed headers (`Content-Type`, `Cache-Control`, `Connection`); permits all requests for dev convenience. |
| [`WebConfig.java`](../backend/src/main/java/com/devpilot/config/WebConfig.java) | Also implements `WebMvcConfigurer.addCorsMappings` for `/api/**` allowing `app.frontend-url` with credentials. |

---

### 4.2 Database Entities, Enums & Repositories

#### Relational Tables (JPA / Hibernate)
1. **`users`** ([`User.java`](../backend/src/main/java/com/devpilot/model/User.java)):
   - Fields: `id`, `githubId` (unique), `username`, `name`, `email`, `avatarUrl`, `encryptedAccessToken` (`TEXT`), `createdAt`, `lastLoginAt`.
   - `@PrePersist` sets `createdAt` and `lastLoginAt`.
2. **`repositories`** ([`Repository.java`](../backend/src/main/java/com/devpilot/model/Repository.java)):
   - Fields: `id`, `githubUrl`, `owner`, `name`, `description`, `language`, `defaultBranch`, `isPrivate`, `source` (`RepoSource`: `GITHUB_SYNC` / `URL_ADDED`), `user` (`@ManyToOne(fetch = FetchType.LAZY)`), `indexStatus` (`IndexStatus`: `NEW` / `INDEXING` / `READY` / `FAILED`), `filesTotal`, `filesProcessed`, `chunkCount`, `errorMessage`, `createdAt`, `indexedAt`.
3. **`chat_sessions`** ([`ChatSession.java`](../backend/src/main/java/com/devpilot/model/ChatSession.java)):
   - Fields: `id`, `title`, `repository` (`repo_id`), `user` (`user_id`), `messages` (`@OneToMany(mappedBy = "session", cascade = CascadeType.ALL, orphanRemoval = true)`, `@OrderBy("createdAt ASC")`), `createdAt`, `updatedAt`.
4. **`chat_messages`** ([`ChatMessage.java`](../backend/src/main/java/com/devpilot/model/ChatMessage.java)):
   - Fields: `id`, `session` (`session_id`), `role` (`MessageRole`: `USER` / `ASSISTANT`), `content` (`TEXT`), `citations` (`TEXT`), `createdAt`.
5. **Vector Table (`vector_store`):**
   - Auto-created by Spring AI (`initialize-schema: true`). Stores UUID `id`, chunk `content`, JSON `metadata` (`repoId`, `repoName`, `filePath`, `startLine`, `endLine`, `language`), and a 768-float `embedding` vector indexed with **HNSW**.

#### Enums & JPA Repositories
- Enums: [`IndexStatus.java`](../backend/src/main/java/com/devpilot/model/enums/IndexStatus.java), [`MessageRole.java`](../backend/src/main/java/com/devpilot/model/enums/MessageRole.java), [`RepoSource.java`](../backend/src/main/java/com/devpilot/model/enums/RepoSource.java).
- [`UserRepository.java`](../backend/src/main/java/com/devpilot/repository/UserRepository.java): `findByGithubId`, `findByUsername`.
- [`RepoRepository.java`](../backend/src/main/java/com/devpilot/repository/RepoRepository.java): `findByUserId`, `findByUserIdAndSource`, `findBySource`, `findByIndexStatus`, `findByOwnerAndName`, `findByUserIdOrSource`.
- [`ChatSessionRepository.java`](../backend/src/main/java/com/devpilot/repository/ChatSessionRepository.java): `findByRepositoryIdOrderByUpdatedAtDesc`, `findByUserIdOrderByUpdatedAtDesc`.
- [`ChatMessageRepository.java`](../backend/src/main/java/com/devpilot/repository/ChatMessageRepository.java): `findBySessionIdOrderByCreatedAtAsc`.

---

### 4.3 Controllers & DTOs (REST API Contract)

| Controller | Endpoints | Purpose & DTOs |
| :--- | :--- | :--- |
| [`AuthController.java`](../backend/src/main/java/com/devpilot/controller/AuthController.java) | `GET /api/auth/github`<br>`GET /api/auth/github/callback?code=...`<br>`GET /api/auth/me`<br>`POST /api/auth/logout` | Starts GitHub OAuth redirect, handles callback & session cookie, returns [`AuthDTO.UserResponse`](../backend/src/main/java/com/devpilot/dto/AuthDTO.java) (excludes `encryptedAccessToken`), invalidates session on logout. |
| [`RepoController.java`](../backend/src/main/java/com/devpilot/controller/RepoController.java) | `POST /api/repos/url`<br>`POST /api/repos/sync`<br>`GET /api/repos`<br>`GET /api/repos/{id}`<br>`POST /api/repos/{id}/index`<br>`DELETE /api/repos/{id}` | Uses [`RepoDTO`](../backend/src/main/java/com/devpilot/dto/RepoDTO.java) (`AddByUrlRequest`, `Response`) including progress fields `filesTotal`, `filesProcessed`, `chunkCount`, `indexStatus`, `errorMessage`. |
| [`ChatController.java`](../backend/src/main/java/com/devpilot/controller/ChatController.java) | `POST /api/chat/sessions`<br>`GET /api/chat/sessions?repoId=...`<br>`GET /api/chat/sessions/{sessionId}/messages`<br>`POST /api/chat/sessions/{sessionId}/messages` | Uses [`ChatDTO`](../backend/src/main/java/com/devpilot/dto/ChatDTO.java) (`CreateSessionRequest`, `SendMessageRequest`, `SessionResponse`, `MessageResponse`, `StreamEvent`). The POST messages endpoint produces `TEXT_EVENT_STREAM_VALUE` and serializes each `StreamEvent` to JSON via `ObjectMapper`. |

---

### 4.4 Backend Services

1. **[`EncryptionService.java`](../backend/src/main/java/com/devpilot/service/EncryptionService.java)**
   - Reads `${app.encryption-key}`, copies up to 16 bytes into an AES `SecretKeySpec`, and encrypts/decrypts strings with `AES/ECB/PKCS5Padding` + Base64.
2. **[`AuthService.java`](../backend/src/main/java/com/devpilot/service/AuthService.java)**
   - Uses `RestTemplate` + `ObjectMapper` to exchange the GitHub OAuth `code` for an access token, fetch `/user`, upsert the `User` with encrypted token, and store `"userId"` in `HttpSession`.
3. **[`GitHubApiClient.java`](../backend/src/main/java/com/devpilot/service/GitHubApiClient.java)**
   - Calls GitHub REST API (`api.github.com`) with `RestTemplate`:
     - `getRepoMetadata(owner, repo, token)`
     - `getUserRepos(token, page, perPage)`
     - `getRepoTree(owner, repo, branch, token)` (`?recursive=1`)
     - `getFileContent(owner, repo, path, branch, token)` using `Accept: application/vnd.github.v3.raw`
   - Falls back to `${app.github.token}` (`serverGitHubToken`) if the repo has no user token.
4. **[`RepoService.java`](../backend/src/main/java/com/devpilot/service/RepoService.java)**
   - Parses GitHub URLs with regex `(?:https?://)?(?:www\.)?github\.com/([^/]+)/([^/\s?#]+)/?.*`.
   - Handles deduplication via `findByOwnerAndName`, paginated syncing (`per_page=100`), lookup, and deletion.
5. **[`CodeFileFilter.java`](../backend/src/main/java/com/devpilot/service/CodeFileFilter.java)**
   - Filters `tree` entries where `type == "blob"` and `size <= 100_000` (100 KB).
   - Skips non-code directories (`node_modules`, `.git`, `dist`, `build`, `target`, `venv`, `.next`, etc.), binary/media/font/archive extensions, and lock/config files (`package-lock.json`, `yarn.lock`, `LICENSE`, `.gitignore`, etc.).
6. **[`CodeChunker.java`](../backend/src/main/java/com/devpilot/service/CodeChunker.java)**
   - `MAX_CHUNK_SIZE = 1500` chars, `OVERLAP_SIZE = 200` chars.
   - Splits line-by-line, keeping track of `startLine` and `endLine`, copying up to 200 trailing characters into the next chunk.
   - `CodeChunk.toEmbeddingText()` prepends `"File: %s (lines %d-%d)\n\n%s"`.
7. **[`IndexingService.java`](../backend/src/main/java/com/devpilot/service/IndexingService.java)**
   - Coordinates `startIndexing` -> `indexAsync` -> `doIndex`, deleting old vectors, downloading/chunking files, batching 32 `Document`s to `vectorStore.add(batch)`, saving progress every 5 files, sleeping `500 ms` every 10 files, and setting `READY` or `FAILED`.
8. **[`VectorSearchService.java`](../backend/src/main/java/com/devpilot/service/VectorSearchService.java)**
   - Calls `vectorStore.similaritySearch` with `SearchRequest.builder().query(query).topK(topK).similarityThreshold(0.5).filterExpression("repoId == '" + repoId + "'").build()`.
9. **[`ChatService.java`](../backend/src/main/java/com/devpilot/service/ChatService.java)**
   - Creates/lists sessions, loads messages, and runs `sendMessageStreaming(sessionId, userMessage)` returning `Flux<ChatDTO.StreamEvent>` (last 10 messages, top 8 vector chunks, auto-titles first message up to 50 chars).

---

### 4.5 Frontend Components & Utilities

| File | Responsibility |
| :--- | :--- |
| [`vite.config.js`](../frontend/vite.config.js) | Runs dev server on port `5173` and proxies `/api` -> `http://localhost:8080`. |
| [`App.jsx`](../frontend/src/App.jsx) | Routes `/` (`LandingPage`), `/dashboard` (`DashboardLayout`) with child routes `index` (`Dashboard`), `repositories` (`Repositories`), and `chat/:sessionId` (`Chat`). |
| [`api.js`](../frontend/src/lib/api.js) | Wrapper around `fetch('/api...')` with `credentials: 'include'`. Contains `authApi`, `repoApi`, `chatApi`, `getLanguageColor`, `getAvatarColor`. |
| [`DashboardLayout.jsx`](../frontend/src/layouts/DashboardLayout.jsx) | Fetches current `user` via `authApi.getMe()`, renders sidebar links, passes `{ user }` via `<Outlet context={{ user }} />`. |
| [`LandingPage.jsx`](../frontend/src/pages/LandingPage.jsx) | Hero page with GitHub login button and "Index & Chat" URL form (`repoApi.addByUrl` -> navigates to `/dashboard/repositories`). |
| [`Dashboard.jsx`](../frontend/src/pages/Dashboard.jsx) | Displays 4 summary stat cards (`Total Repositories`, `Indexed & Ready`, `Currently Indexing`, `Code Chunks Stored`) and the first 6 repositories. |
| [`Repositories.jsx`](../frontend/src/pages/Repositories.jsx) | Search bar, Visibility & Status filters, Sync/Add URL/Index/Chat actions, and **3-second polling** while any repo is `INDEXING`. |
| [`AddRepoModal.jsx`](../frontend/src/components/AddRepoModal.jsx) | Modal dialog calling `repoApi.addByUrl`. |
| [`Chat.jsx`](../frontend/src/pages/Chat.jsx) | Streams SSE responses via `response.body.getReader()` + `TextDecoder`, throttles UI updates with `requestAnimationFrame`, renders Markdown + `SyntaxHighlighter` (`oneDark`), and renders citation pills (`filePath:startLine-endLine`). |

---

## 5. Honest Code Observations & Real Trade-offs (Senior Bonus Points)

If an interviewer asks *"What bugs, limitations, or improvements do you see in this codebase?"*, mentioning these **real details from the code** shows genuine understanding:

1. **`@Async` Self-Invocation Gotcha in `IndexingService`:**
   - `startIndexing(Long repoId)` calls `indexAsync(repoId)` directly inside the same class (`this.indexAsync(repoId)`). In Spring AOP, `@Async` relies on a proxy—self-invocation bypasses the proxy, so `indexAsync` runs on the caller thread unless moved to a separate worker bean.
2. **YAML & OAuth Config Quirks in `application.yml`:**
   - Line 40 (`api-key: ${AI_API_KEY:}`) has 10 spaces of indentation while `base-url:` on line 41 has 6 spaces—this should be aligned cleanly under `openai:`.
   - `spring.security.oauth2...redirect-uri` points to `:5173/api/auth/github/callback`, whereas `AuthService.getGitHubAuthUrl()` manually uses `http://localhost:8080/api/auth/github/callback`.
3. **Security & Access Control in Development Mode:**
   - `SecurityConfig` sets `.anyRequest().permitAll()` and disables CSRF.
   - `RepoController.getAllRepos()` returns `repoService.getAllRepos()` regardless of whether `user` is logged in, and `deleteRepo` / `indexRepo` / `ChatController` do not yet enforce per-user ownership checks.
   - `EncryptionService` uses `AES/ECB/PKCS5Padding` (deterministic); `AES/GCM/NoPadding` with a random IV per token is stronger for production.
4. **Vector Deletion & Retrieval Limitations:**
   - `IndexingService.deleteExistingVectors` queries `vectorStore.similaritySearch` with `"repo"` and `topK(1000)`—if a repo has >1,000 chunks, older chunks wouldn't be deleted on re-index (a SQL delete filtering `metadata->>'repoId'` is deterministic).
   - `CodeChunker` splits by character count (`1500`) rather than AST/syntax, and `countLines(overlap)` can slightly miscalculate `startLine` when `overlap` ends with `\n`.
   - `VectorSearchService` uses fixed `topK = 8` and `similarityThreshold = 0.5` with no reranking or hybrid keyword (BM25) search.

---

## 6. Ready-to-Speak 2-Minute Walkthrough & 2-Day Study Plan

### 2-Minute Spoken Walkthrough (Practice Out Loud)
> *"DevPilot is an AI codebase Q&A app built with Spring Boot, React, PostgreSQL with pgvector, and Gemini. The architecture has two main phases: an **offline indexing phase** and an **online retrieval-and-chat phase**.*
>
> *Users can either paste a public GitHub URL or log in via GitHub OAuth2, where we encrypt their access token with AES and store their session in `HttpSession`. When they trigger indexing on a repository, `IndexingService` fetches the recursive Git tree via `GitHubApiClient`, passes it through `CodeFileFilter` to drop build folders, binaries, lockfiles, and files over 100 KB, and downloads the remaining source files.*
>
> *`CodeChunker` splits each file into ~1,500-character segments with a 200-character overlap and attaches file path and line range metadata. We batch 32 Spring AI `Document`s at a time into `VectorStore`, which generates 768-dimensional embeddings via `gemini-embedding-001` and stores them in PostgreSQL `pgvector` using an HNSW cosine-distance index.*
>
> *During chat, `ChatService` saves the user's question, pulls the last 10 messages for conversation memory, and calls `VectorSearchService` to fetch the top 8 chunks filtered strictly by `repoId` with a 0.5 similarity threshold. It injects those chunks into the system prompt for `gemini-2.5-flash` and streams tokens back to React as Server-Sent Events over a WebFlux `Flux`, followed by file/line citations."*

### 2-Day Study Schedule
- **Day 1 (Understand & Trace):** Read Sections 1–4 of this document and trace `RepoController.java`, `CodeChunker.java`, `IndexingService.java`, `ChatService.java`, and `Chat.jsx` in your editor.
- **Day 2 (Practice Q&A):** Study [`INTERVIEW_QA.md`](./INTERVIEW_QA.md) and practice speaking your 2-minute walkthrough + technical answers out loud.


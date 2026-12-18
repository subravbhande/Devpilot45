# DevPilot — Technical Interview Questions & Answers

> **Tip:** Practice saying these answers **out loud in your own words**. You don't need word-for-word memorization—focus on the **core reason ("why")** and the **exact class/component names** from DevPilot. For the full code walkthrough, see [`PROJECT_EXPLANATION.md`](./PROJECT_EXPLANATION.md).

---

## 1. Project Overview & System Design Questions

### Q1. Give a 60-second pitch of DevPilot.
**Answer:** DevPilot is a full-stack "chat with your codebase" application built with Spring Boot, React, PostgreSQL with pgvector, and Google Gemini. A user can paste a public GitHub URL or sign in via GitHub OAuth to sync repositories. When indexing is triggered, the backend fetches the repository tree from GitHub, filters out binaries, build folders, and files over 100 KB, splits source files into 1,500-character overlapping chunks, generates 768-dimensional Gemini embeddings, and stores them in pgvector with metadata like `repoId`, `filePath`, and line ranges. When a user asks a question, DevPilot embeds the query, retrieves the top 8 matching chunks for that repository, adds them plus the last 10 messages to the prompt, and streams Gemini's Markdown answer with file/line citations to React over Server-Sent Events.

### Q2. What problem does DevPilot solve? Why not send the entire repository to the LLM?
**Answer:** Sending an entire codebase on every question fails for three reasons:
1. **Context Window Limits:** Real repositories easily exceed model token limits.
2. **Latency & Cost:** Sending thousands of lines on every turn is slow and expensive.
3. **Answer Quality ("Lost in the Middle"):** Irrelevant build files and unrelated modules add noise. Retrieving only the top 8 relevant chunks gives the LLM focused context.

### Q3. Why did you use PostgreSQL + `pgvector` instead of a dedicated vector database like Pinecone or Milvus?
**Answer:** DevPilot already needs a relational database for `users`, `repositories`, `chat_sessions`, and `chat_messages`. Using PostgreSQL with the `pgvector` extension allows storing relational data and 768-dimensional vector embeddings in **one database**, simplifying Docker setup, transactions, and deployment while still supporting HNSW indexing and metadata filtering (`repoId`). At massive scale (hundreds of millions of vectors), a dedicated vector database could be separated out later.

### Q4. Why does `application.yml` configure Gemini under `spring.ai.openai`?
**Answer:** Google Gemini provides an OpenAI-compatible API endpoint (`https://generativelanguage.googleapis.com/v1beta/openai`). By configuring `base-url`, `completions-path: /chat/completions`, `gemini-2.5-flash` for chat, and `gemini-embedding-001` (`dimensions: 768`) for embeddings, DevPilot uses Spring AI's standard `ChatClient` and `VectorStore` abstractions without writing custom Gemini HTTP clients.

### Q5. How would you scale DevPilot for thousands of users and large repositories?
**Answer:**
1. **Durable Job Queue:** Replace in-process async indexing with a persistent queue (Kafka, RabbitMQ, or Redis Streams) so jobs survive restarts and scale across worker instances.
2. **Incremental Indexing:** Store the last indexed Git commit SHA and only re-chunk/re-embed added or modified files (and delete vectors for deleted files).
3. **Rate Limiting & Retries:** Add exponential backoff and per-user rate limits for GitHub and Gemini APIs.
4. **Multi-Tenant Security:** Enforce strict user ownership checks on all repository and chat endpoints and move secrets to a secret manager.

---

## 2. RAG, Embeddings & Vector Search Questions

### Q6. What is RAG, and how is it different from fine-tuning?
**Answer:**
- **RAG (Retrieval-Augmented Generation)** keeps the LLM weights frozen and injects relevant external context into the prompt at query time.
- **Fine-tuning** updates the model's weights by training on a dataset.
For codebases, RAG is better because code changes daily, requires no retraining cost, keeps private code out of model weights, and lets us show exact file/line citations.

### Q7. Explain the difference between a chunk, a Spring AI `Document`, and an embedding in this project.
**Answer:**
- **Chunk (`CodeChunker.CodeChunk`):** A raw segment of source code (~1,500 characters) with `filePath`, `startLine`, and `endLine`.
- **`Document` (`org.springframework.ai.document.Document`):** A Spring AI wrapper holding the formatted chunk text (`File: <path> (lines <start>-<end>)\n\n<code>`) plus metadata (`repoId`, `repoName`, `filePath`, `startLine`, `endLine`, `language`).
- **Embedding:** The 768-float vector generated from that document by `gemini-embedding-001`. We search using the embedding vector, and we feed the document's text into Gemini's prompt.

### Q8. Why does `CodeChunker` use a 200-character overlap (`OVERLAP_SIZE = 200`)?
**Answer:** Without overlap, a function signature or important conditional sitting right at the 1,500-character boundary gets split cleanly in two, losing context. Copying the last 200 characters of chunk *N* to the start of chunk *N+1* preserves continuity across boundaries. The trade-off is slightly more tokens stored and embedded.

### Q9. Why do we prepend `File: <filePath> (lines <startLine>-<endLine>)` inside `toEmbeddingText()`?
**Answer:** Putting the file path at the top of the embedded text lets semantic search match queries about file or module names (e.g., *"What does `SecurityConfig` do?"*) and gives Gemini immediate context about which file each snippet belongs to.

### Q10. Why is `CodeFileFilter` necessary before chunking?
**Answer:** Repositories contain folders like `node_modules`, `.git`, `target`, `dist`, binary files (`.jar`, `.png`, `.pdf`), and giant lockfiles (`package-lock.json`, `yarn.lock`). Filtering out non-blob entries, excluded directories/extensions/files, and anything over `100 KB` (`100_000` bytes) prevents wasted GitHub calls, avoids hitting embedding quotas, and keeps noisy files out of search results.

### Q11. What is Cosine Distance, and why is HNSW configured in `application.yml`?
**Answer:**
- **Cosine Distance** (`1 - cosine_similarity`) compares the angle between two vectors, measuring semantic similarity regardless of vector magnitude.
- **HNSW (Hierarchical Navigable Small World)** is a graph-based Approximate Nearest Neighbor (ANN) index in pgvector. Instead of scanning every vector row (`O(N)` exact search), HNSW traverses multi-layer graph shortcuts for very fast similarity search with high recall.

### Q12. How does DevPilot ensure a question in Repository A never retrieves code from Repository B?
**Answer:** Every `Document` added in `IndexingService` includes `"repoId": repo.getId().toString()` in its metadata. In `VectorSearchService.searchRepoContext()`, the `SearchRequest` applies `.filterExpression("repoId == '" + repoId + "'")`, so pgvector only considers vectors belonging to that repository.

### Q13. What does `similarityThreshold(0.5)` do in `VectorSearchService`?
**Answer:** It discards retrieved chunks whose similarity score is below `0.5`. If the user asks something completely unrelated (or not present in the repo), fewer than 8—or even 0—chunks are returned instead of forcing irrelevant code into Gemini's prompt. Gemini's system prompt also instructs it to say honestly when retrieved context is insufficient.

### Q14. How are citations generated and persisted?
**Answer:** `ChatService` builds a JSON array of `{ filePath, startLine, endLine }` directly from the metadata of the retrieved `Document`s—so file paths and line ranges are grounded in actual search results rather than invented by the LLM. This JSON is sent to the frontend in the `"citation"` SSE event and saved in `chat_messages.citations`.

### Q15. Does RAG eliminate LLM hallucinations?
**Answer:** No—it **reduces** hallucinations by grounding the model in real snippets, but the model can still misread code or extrapolate if retrieval misses a key file. Lowering temperature (`0.3` in `application.yml`), instructing the model to admit missing context, and showing citations help mitigate this.

### Q16. How would you improve retrieval quality in DevPilot?
**Answer:**
1. **AST / Syntax-Aware Chunking** (e.g., Tree-sitter) so classes and methods aren't cut in half.
2. **Hybrid Search** combining pgvector semantic search with PostgreSQL full-text search (`tsvector`/BM25) so exact symbol names match reliably.
3. **Reranking:** Fetch top 25 candidates and use a cross-encoder reranker to pick the best 6–8.
4. **Evaluation Pipeline:** Build a test set of repo questions and measure Recall@K and citation accuracy.

---

## 3. Java & Spring Boot Backend Questions

### Q17. Walk through the Spring Boot package structure and why it is layered this way.
**Answer:**
- `controller` (`AuthController`, `RepoController`, `ChatController`): HTTP routing, status codes, SSE output.
- `dto` (`AuthDTO`, `RepoDTO`, `ChatDTO`): API contracts decoupled from database entities (e.g., `AuthDTO.UserResponse` never exposes `encryptedAccessToken`).
- `service` (`AuthService`, `RepoService`, `IndexingService`, `ChatService`, etc.): Business logic, GitHub integration, chunking, RAG orchestration.
- `repository` (`UserRepository`, `RepoRepository`, `ChatSessionRepository`, `ChatMessageRepository`): Spring Data JPA database access.
- `model` (`User`, `Repository`, `ChatSession`, `ChatMessage`): JPA `@Entity` classes mapped to PostgreSQL tables.
- `config` (`SecurityConfig`, `WebConfig`, `AsyncConfig`): Security, CORS, and thread pool setup.

### Q18. Explain how GitHub OAuth2 login works in this app.
**Answer:** DevPilot implements the OAuth 2.0 Authorization Code flow manually in `AuthController` and `AuthService`:
1. `/api/auth/github` redirects the user to GitHub's authorize URL (`client_id`, `scope=read:user,repo`).
2. User logs in on GitHub and is redirected to `/api/auth/github/callback?code=...`.
3. Backend exchanges `code` + `client_secret` on the server side (`https://github.com/login/oauth/access_token`) for an `access_token` (so `client_secret` never reaches the browser).
4. Backend fetches `https://api.github.com/user`, encrypts the token, upserts the `User` row, and stores `"userId"` in `HttpSession`.

### Q19. Why encrypt the GitHub access token, and how can `EncryptionService` be improved?
**Answer:** Storing plaintext OAuth tokens in PostgreSQL is dangerous if the DB or backups leak, because those tokens grant `repo` access. `EncryptionService` encrypts tokens using `AES/ECB/PKCS5Padding` (taking the first 16 bytes of `app.encryption-key` for AES-128) and Base64 encoding. For production, I would upgrade to **`AES/GCM/NoPadding`** with a random 12-byte IV stored alongside each ciphertext so identical plaintexts don't produce identical ciphertexts and integrity is authenticated.

### Q20. How does `GitHubApiClient` download raw file contents without Base64 decoding?
**Answer:** When calling `GET https://api.github.com/repos/{owner}/{repo}/contents/{path}?ref={branch}`, `GitHubApiClient.getFileContent()` sets the header `Accept: application/vnd.github.v3.raw`, which tells GitHub's API to return the raw file text directly instead of a Base64-encoded JSON wrapper.

### Q21. Why does `ChatController.sendMessage` return `Flux<String>` with `MediaType.TEXT_EVENT_STREAM_VALUE`?
**Answer:** Streaming avoids making the user wait 5–15 seconds for a complete LLM response. `Flux<String>` from Project Reactor (Spring WebFlux) pushes Server-Sent Events (SSE) incrementally as Gemini emits tokens. Each event is serialized JSON (`{"type":"token","content":"..."}`, followed by `"citation"` and `"done"`).

### Q22. In `ChatService.sendMessageStreaming`, why is `Flux.defer(...)` used inside `.concatWith(...)`?
**Answer:** `Flux.just(...)` evaluates its arguments immediately when the reactive chain is built—before Gemini has streamed anything, when `fullResponse` is still empty. Wrapping the post-stream database save (`chatMessageRepository.save(assistantMsg)`), session title update, and `"citation"`/`"done"` events inside `Flux.defer(() -> ...)` ensures that code runs **lazily only after** the token stream completes.

### Q23. What does `AsyncConfig` do, and is there any bug with `@Async` in `IndexingService`?
**Answer:** `AsyncConfig` defines a bounded `ThreadPoolTaskExecutor` named `"indexingExecutor"` (`corePoolSize=2`, `maxPoolSize=5`, `queueCapacity=25`, prefix `"indexing-"`). However, in `IndexingService`, `startIndexing(repoId)` calls `indexAsync(repoId)` directly on `this` (self-invocation inside the same bean). Because Spring's `@Async` uses an AOP proxy, self-invocation bypasses the proxy and runs synchronously on the request thread. Moving `indexAsync` into a separate Spring bean (or injecting a self-reference) fixes this so `indexingExecutor` actually runs it asynchronously.

### Q24. Why is `vectorStore.add(batch)` batched in groups of 32 in `IndexingService`?
**Answer:** Calling `vectorStore.add()` once per chunk would make hundreds of individual HTTP requests to Gemini's embedding API and hundreds of single-row database inserts. Batching 32 `Document`s per call reduces network round-trips and speeds up indexing while keeping payload sizes reasonable.

### Q25. Why is CORS configured in both `SecurityConfig` and `WebConfig`?
**Answer:** Spring Security filters execute before Spring MVC (`DispatcherServlet`). If CORS is only configured in `WebConfig` (`WebMvcConfigurer`), preflight `OPTIONS` requests or cross-origin headers can be blocked at the Security filter layer. Configuring `CorsConfigurationSource` in `SecurityConfig` with `allowCredentials(true)` ensures browser cookies (`JSESSIONID`) and SSE headers (`Content-Type`, `Cache-Control`, `Connection`) work across origins.

---

## 4. Database, JPA & SQL Questions

### Q26. Explain the relationships between `User`, `Repository`, `ChatSession`, and `ChatMessage`.
**Answer:**
- `Repository` has `@ManyToOne(fetch = FetchType.LAZY)` to `User` (`user_id` is nullable because public repos can be added by URL without logging in).
- `ChatSession` has `@ManyToOne(fetch = FetchType.LAZY)` to `Repository` (`repo_id`, required) and `User` (`user_id`, nullable).
- `ChatSession` has `@OneToMany(mappedBy = "session", cascade = CascadeType.ALL, orphanRemoval = true)` to `ChatMessage` ordered by `createdAt ASC`, so deleting a session cascades and deletes all its messages.

### Q27. Why is `FetchType.LAZY` used on `@ManyToOne` relationships?
**Answer:** By default, `@ManyToOne` in JPA is `EAGER`, meaning loading a `ChatSession` would always trigger extra queries/joins for `Repository` and `User` even when not needed. Setting `FetchType.LAZY` avoids unnecessary joins unless those getters are accessed inside an active persistence context.

### Q28. How are vectors linked to repositories if `vector_store` is not a JPA entity?
**Answer:** Spring AI's `PgVectorStore` manages the `vector_store` table independently via JDBC. The logical link is the `repoId` key stored inside the `metadata` JSON column of each vector row (`metadata.put("repoId", repo.getId().toString())`).

### Q29. What happens when you re-index an already indexed repository?
**Answer:** `IndexingService.doIndex` first calls `deleteExistingVectors(repo.getId())` so old chunks don't duplicate or return stale code, then re-fetches the tree and re-embeds all files. *(Note: currently `deleteExistingVectors` uses a `similaritySearch` with `topK(1000)`, so for repos with >1,000 chunks, replacing this with a direct SQL `DELETE` on `metadata->>'repoId'` is cleaner.)*

---

## 5. React & Frontend Questions

### Q30. Why does `Chat.jsx` use `fetch()` with `response.body.getReader()` instead of `EventSource`?
**Answer:** The browser's native `EventSource` API only supports HTTP `GET` requests and cannot send a JSON request body. Since DevPilot's endpoint is `POST /api/chat/sessions/{sessionId}/messages` with `{ content }`, `Chat.jsx` uses `fetch()`, reads raw bytes from the `ReadableStream` via `getReader()`, decodes UTF-8 incrementally with `TextDecoder({ stream: true })`, splits SSE frames on `/\r?\n\r?\n/`, and parses each `data:` JSON line.

### Q31. Why does `Chat.jsx` use `requestAnimationFrame` while receiving tokens?
**Answer:** Tokens arrive rapidly during streaming. Calling `setStreamingContent` for every small chunk would force React, `ReactMarkdown`, and `SyntaxHighlighter` to re-parse and re-render dozens of times per second. Buffering text into `pendingContent` and updating state inside `requestAnimationFrame` caps re-renders cleanly at ~60 fps for smooth UI performance.

### Q32. How does the Repositories page show live indexing progress without WebSockets?
**Answer:** `Repositories.jsx` uses a `useEffect` that checks `repos.some(r => r.indexStatus === 'INDEXING')`. Whenever at least one repository is indexing, it starts a `setInterval(loadRepos, 3000)` to poll `GET /api/repos` every 3 seconds, and cleans up the interval (`clearInterval`) when indexing finishes or the component unmounts.

### Q33. Why does `vite.config.js` proxy `/api` to `http://localhost:8080`?
**Answer:** In local development, React runs on `http://localhost:5173` and Spring Boot runs on `http://localhost:8080`. Proxying `/api` through Vite makes browser requests same-origin (`localhost:5173`), preventing cross-site cookie issues with `JSESSIONID` and simplifying frontend API paths (`API_BASE = '/api'`).

---

## 6. Tough Follow-Up & Scenario Questions

### Q34. What if a user indexes a private repository vs. a public URL repository?
**Answer:**
- If synced via GitHub OAuth (`GITHUB_SYNC`), `repo.getUser()` is set, so `IndexingService` decrypts the user's OAuth token (`scope=read:user,repo`) and uses it to fetch private trees and file contents.
- If added by URL (`URL_ADDED`), `repo.getUser()` is null, so `GitHubApiClient` uses the optional `app.github.token` (`serverGitHubToken`) or unauthenticated public requests (which have a lower GitHub rate limit of 60 req/hr).

### Q35. What happens if one file in a 200-file repository fails to download or parse during indexing?
**Answer:** In `IndexingService.doIndex`, the loop over `indexableFiles` wraps each file in a `try/catch`. If a single file throws an error, it logs a warning, increments `filesProcessed`, and continues with the next file. Only a fatal top-level failure (such as `getRepoTree` failing or `vectorStore.add` throwing outside the file catch—Wait: note `vectorStore.add` inside the loop is caught per-file, while the final `vectorStore.add` or `getRepoTree` triggers `markFailed`).

### Q36. What security risks exist in the current prototype before deploying to production?
**Answer:**
1. `SecurityConfig` permits all routes (`.anyRequest().permitAll()`) and disables CSRF—needs proper session/auth enforcement and repository ownership checks.
2. `EncryptionService` uses `AES/ECB/PKCS5Padding` instead of `AES/GCM/NoPadding` with a random IV.
3. Default fallback `encryption-key` in `application.yml` must be replaced by a secure secret in production.
4. Prompt injection risk: malicious comments inside a public repo's code could try to instruct the LLM; untrusted code context should be clearly delimited in prompts.

### Q37. How would you add unit and integration tests for DevPilot?
**Answer:**
- **Unit Tests (JUnit 5 + Mockito):** Test `CodeFileFilter` (ignored dirs, extensions, 100 KB limit), `CodeChunker` (blank files, single chunk, multi-chunk overlap & line numbers), `RepoService` URL regex parsing, and `EncryptionService` round-trip encrypt/decrypt.
- **Integration Tests (Testcontainers):** Spin up a real `pgvector/pgvector:pg16` container to test JPA persistence, HNSW vector insertion/retrieval, `repoId` metadata filtering, and `MockMvc`/`WebTestClient` SSE streaming with a mocked `ChatClient`.


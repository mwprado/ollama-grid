**English** | [Português (Brasil)](ROADMAP.pt-BR.md)

# ROADMAP — OllamaGrid

This roadmap defines the project's evolution from a **stateless** architecture with explicit backend routes to persistent sessions and, eventually, distributed state.

---

## Phase overview

| Phase | Objective | Persistence | Key components | Expected outcome |
|---:|---|---|---|---|
| v1 | Stateless operation with explicit backend selection | No DB | `ollama-grid@{cpu,vulkan,rocm,cuda12,cuda}`, `ollama-grid-balancer` | Independent services, route-based backend selection and basic Ollama client compatibility |
| v2 | Persistent sessions and backend affinity | SQLite/Redis | `ollama-sessiond`, Nginx, OllamaGrid backends | Centralized history, `session_id`, affinity, failover and initial telemetry |
| v3 | Distributed state and semantic retrieval | PostgreSQL + Vector DB | `ollama-sessiond`, Postgres, Qdrant/Milvus/Chroma | Horizontal scaling, long-term retention and context retrieval using embeddings |

---

## Phase v1 — Stateless with Nginx

**Status:** stabilization in progress.

Components:

- multiple `systemd@` services, one per backend;
- dedicated `.conf` files in `/etc/ollama-grid/`;
- Nginx with explicit backend routes;
- backends bound to `127.0.0.1` by default;
- external access centralized through Nginx.

### v1 routes

| Route | Backend |
|---|---|
| `/api/...` | Default CPU |
| `/cpu/api/...` | CPU |
| `/vulkan/api/...` | Vulkan |
| `/rocm/api/...` | ROCm |
| `/cuda12/api/...` | Legacy CUDA 12.9 |
| `/cuda/api/...` | Current CUDA |

### Benefits

- Operational simplicity.
- Direct backend debugging.
- Smaller network exposure because backends listen on localhost.
- Compatibility with basic Ollama clients through `/api/...`.

### Limitations

- No automatic conversation continuity between requests unless the client resends the history.
- No automatic session affinity.
- No intelligent selection based on model, load, memory or availability.
- No semantic failover: Nginx only routes HTTP.

---

## Phase v2 — Semi-stateful with `ollama-sessiond`

**Goal:** centralize conversation state using `session_id` and introduce backend policies.

`ollama-sessiond` should operate as REST middleware:

1. Receive the client request.
2. Retrieve session history.
3. Select an eligible backend.
4. Forward the request to the OllamaGrid backend.
5. Record the response, latency, selected backend and metadata.

### Initial persistence

- SQLite for simple local installations.
- Optional Redis for TTL and higher performance.

### Minimum schema

`sessions` table:

- `id`: UUID, primary key;
- `created_at`: timestamp;
- `updated_at`: timestamp;
- `meta`: JSON.

`messages` table:

- `id`: primary key;
- `session_id`: reference to `sessions.id`;
- `role`: one of `system`, `user`, `assistant` or `tool`;
- `content`: text;
- `meta`: JSON;
- `ts`: timestamp.

### Proposed API

```text
POST   /session                -> creates a session; returns {session_id}
POST   /session/{id}/append    -> appends a message
GET    /session/{id}/history   -> returns messages[] ready for Ollama
POST   /chat                   -> uses session_id, selects a backend and calls Ollama
DELETE /session/{id}           -> closes or removes a session
GET    /healthz                -> sessiond health check
```

### v2 routing rules

- Session affinity: the first request determines the preferred backend.
- Failover: if a backend fails, select the next eligible backend.
- Model policy: some models may be restricted to specific backends.
- Capacity policy: avoid CPU for large models when a GPU is available.

---

## Phase v3 — Distributed stateful architecture + Vector Store

**Objective:** expand persistence, observability and context retrieval.

Planned components:

- PostgreSQL as the primary persistence layer;
- `jsonb` field for metadata;
- Vector DB for semantic search;
- embedding pipeline;
- metrics and tracing.

### Context pipeline

1. Ingestion: messages and documents are chunked and indexed.
2. Query: each `/chat` retrieves the top-k relevant chunks.
3. Composition: retrieved context is appended to `messages[]`.
4. Execution: the request is forwarded to the selected backend.

---

## Security and compliance

- Services must run as `User=ollama-grid`.
- Configuration in `/etc/ollama-grid` must be controlled by `root:ollama-grid`.
- Backends must listen on `127.0.0.1` by default.
- External access must go exclusively through Nginx.
- Use TLS, authentication and rate limiting when exposed outside the local host.
- Validate input size, maximum message count and payload limits.

---

## Immediate technical roadmap

### v1 — stabilization

- [x] Standardize `ollama-grid-*` names.
- [x] Use `ollama-grid@<backend>` as the service naming convention.
- [x] Bind backends to `127.0.0.1` by default.
- [x] Define explicit Nginx backend routes.
- [x] Harden ownership of `/etc/ollama-grid`.
- [x] Create a conservative patch for initial RPM spec stabilization.
- [ ] Apply `packaging/ollama-grid.spec.stabilization.patch` locally and review the result.
- [ ] Validate `rpmbuild -ba packaging/ollama-grid.spec` in a Fedora environment.
- [ ] Validate `nginx -t` in a Fedora environment.
- [ ] Validate `systemctl enable --now ollama-grid@cpu`.
- [ ] Validate smoke tests for each `/api/version` route.
- [ ] Create release `v0.1.0-alpha` after local validation.

### v2 — sessiond

- [ ] Implement a minimal `ollama-sessiond`.
- [ ] Add SQLite storage.
- [ ] Implement the `/chat` endpoint with `session_id`.
- [ ] Add session affinity.
- [ ] Add basic failover.
- [ ] Package `ollama-sessiond` as a separate subpackage.

### v3 — distributed persistence and semantic search

- [ ] Migrate persistence to PostgreSQL.
- [ ] Introduce a Vector DB.
- [ ] Add an embedding pipeline.
- [ ] Add metrics, tracing and dashboards.
- [ ] Define a session retention/archiving policy.

---

## Operational notes

- Sharing `/var/lib/ollama-grid/models` across backends reduces duplication and cold starts.
- Maintain a changelog recording the exact CUDA Toolkit version used in builds.
- Run `restorecon -Rv /etc/ollama-grid /var/lib/ollama-grid /var/log/ollama-grid` on SELinux systems when necessary.

---

## Licenses

- OllamaGrid: MIT.
- Upstream Ollama: check the license of the packaged source code for the version used.
- Models executed by OllamaGrid have their own independent licenses.

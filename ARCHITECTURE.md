**English** | [Português (Brasil)](ARCHITECTURE.pt-BR.md)

# ARCHITECTURE — OllamaGrid

This document describes the architecture of OllamaGrid packages and services.

OllamaGrid is a Fedora/COPR layer for packaging and operating multiple Ollama backends with separate `systemd` services and an Nginx proxy.

---

## 1) Current v1 architecture — Stateless with Nginx

Phase v1 is intentionally simple: each backend runs as an independent instance of `ollama-grid@.service`, and Nginx exposes explicit routes for each backend.

```text
+-------------------+        HTTP        +-------------------------+
|   Client / App    |  ----------------> |   ollama-grid-balancer  |
+-------------------+                    |         Nginx           |
                                         +-----------+-------------+
                                                     |
       /api/            /cpu/          /vulkan/       /rocm/       /cuda12/       /cuda/
        |                 |               |             |             |             |
+-------v------+   +------v------+   +----v-----+   +---v----+   +----v-----+   +---v----+
| CPU default  |   | CPU backend |   | Vulkan   |   | ROCm   |   | CUDA12   |   | CUDA   |
| 127.0.0.1    |   | 127.0.0.1   |   | :11435   |   | :11436 |   | :11437   |   | :11438 |
| :11434       |   | :11434      |   +----------+   +--------+   +----------+   +--------+
+--------------+   +-------------+
```

### Route semantics

| Public route | Internal backend |
|-------------|------------------|
| `/api/...` | Default CPU at `127.0.0.1:11434` |
| `/cpu/api/...` | CPU at `127.0.0.1:11434` |
| `/vulkan/api/...` | Vulkan at `127.0.0.1:11435` |
| `/rocm/api/...` | ROCm at `127.0.0.1:11436` |
| `/cuda12/api/...` | Legacy CUDA 12.9 at `127.0.0.1:11437` |
| `/cuda/api/...` | Current CUDA at `127.0.0.1:11438` |

The `/api/...` route preserves compatibility with basic Ollama clients. Prefixed routes allow debugging and explicit backend selection.

---

## 2) Future v2 architecture — Sessiond + backend affinity

Phase v2 introduces `ollama-sessiond`, a REST layer for maintaining session history and metadata.

```text
+-------------------+     /chat session_id     +-------------------+
|   Client / App    | -----------------------> |  ollama-sessiond  |
+-------------------+                          +---------+---------+
                                                        |
                                                        | history / affinity
                                                        v
                                                +-------+-------+
                                                | SQLite/Redis  |
                                                +-------+-------+
                                                        |
                                                        v
                                                +-------+-------+
                                                |     Nginx     |
                                                +---+---+---+---+
                                                    |   |   |
                                                   CPU ROCm CUDA...
```

The responsibilities of `sessiond` are:

- history persistence;
- session affinity;
- failover among eligible backends;
- backend selection by capacity, model or policy;
- latency, error and throughput metrics.

---

## 3) Directories and conventions

| Resource | Path |
|--------|---------|
| systemd units | `/usr/lib/systemd/system/ollama-grid@.service` |
| Backend-specific binaries | `/usr/libexec/ollama-grid/<backend>/bin/` |
| Backend-specific libraries | `/usr/libexec/ollama-grid/<backend>/lib/ollama/` |
| Public wrappers | `/usr/bin/ollama-grid-<backend>` |
| Backend-specific configuration | `/etc/ollama-grid/<backend>.conf` |
| Data/models | `/var/lib/ollama-grid/models` |
| Logs | `/var/log/ollama-grid/` |
| Nginx | `/etc/nginx/conf.d/ollama-grid.conf` |

**User/Group:** `ollama-grid` via `sysusers.d`.

---

## 4) Default ports

| Backend | Port |
|---------|-------|
| CPU | `127.0.0.1:11434` |
| Vulkan | `127.0.0.1:11435` |
| ROCm | `127.0.0.1:11436` |
| CUDA 12.9 | `127.0.0.1:11437` |
| Current CUDA | `127.0.0.1:11438` |
| Nginx | `0.0.0.0:8080` |

---

## 5) Operational notes

- Backends listen on `127.0.0.1` by default.
- External access must go through Nginx.
- Use TLS, authentication and rate limiting before exposing services outside the local machine.
- Removing RPATH/RUNPATH from `.so` files during builds reduces coupling to the build environment.
- On SELinux systems, run `restorecon -Rv /etc/ollama-grid /var/lib/ollama-grid /var/log/ollama-grid` after installation if necessary.
- Sharing the model directory across backends reduces cold starts and disk duplication.

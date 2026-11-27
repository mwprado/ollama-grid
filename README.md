[**English**](README.md) | [Português (Brasil)](README.pt-BR.md)

<p align="center">
  <img src="docs/mascot_chimera.png" width="280" alt="OllamaGrid — Chimera Mascot">
</p>

<h1 align="center">OllamaGrid</h1>
<p align="center">
  <b>One brain, many architectures.</b><br>
  Modular Ollama packaging and local backend routing for Fedora/COPR.
</p>

<p align="center">
  <a href="ARCHITECTURE.md">Architecture</a> •
  <a href="ROADMAP.md">Roadmap</a> •
  <a href="CONTRIBUTING.md">Contributing</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-orange" alt="Status: In development">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License: MIT">
  <img src="https://img.shields.io/badge/Fedora-43-informational" alt="Fedora 43">
  <img src="https://img.shields.io/badge/GCC-14-blue" alt="GCC 14">
</p>

---

> ⚠️ **Status: In development (Alpha)**
>
> This project is under active development.  
> Its structure, packaging and documentation may change until the first public release is stabilized.

---

## Objective

OllamaGrid is a community-driven packaging and operational layer for Ollama on Fedora/COPR. It organizes backend-specific builds, independent `systemd` services and an Nginx proxy for explicit backend selection.

The project does not replace upstream Ollama. It organizes builds and services for heterogeneous environments, including CPU, Vulkan, ROCm, modern CUDA and legacy CUDA.

---

## 📦 Package structure

Packages use the `ollama-grid-*` prefix to avoid naming collisions with upstream Ollama.

| Package | Description |
|---|---|
| `ollama-grid-common` | Shared files: user, group, tmpfiles, systemd units and directories. |
| `ollama-grid-cpu` | Generic CPU/fallback backend. |
| `ollama-grid-vulkan` | Universal Vulkan-based backend. |
| `ollama-grid-rocm` | AMD GPU backend using ROCm. |
| `ollama-grid-cuda` | Backend for modern NVIDIA GPUs. |
| `ollama-grid-cuda12` | Legacy CUDA 12.9 backend, useful for compute capability 6.1 GPUs such as Tesla P4. |
| `ollama-grid-balancer` | Nginx configuration for proxying and routing between backends. |

---

## ⚙️ Recommended installation layout

```text
/usr/lib/systemd/system/ollama-grid@.service
/usr/lib/systemd/system/ollama-grid-balancer.service
/etc/ollama-grid/                  ← backend-specific configuration
/etc/nginx/conf.d/ollama-grid.conf ← main proxy/balancer
/var/lib/ollama-grid/              ← data and models
/var/log/ollama-grid/              ← service logs
/run/ollama-grid/                  ← PID and sockets, when needed
```

> **Note:** The correct directory is `tmpfiles.d`, not `tempfiles.d`.

---

## 🔐 Post-installation: firewall and SELinux

After installing `ollama-grid-balancer`, **verify that ports 11434–11438 are isolated**, expose only the Nginx API (`8080/tcp`) to authorized networks, and check that SELinux permits Nginx connections to the backends.

The guide covers `firewalld` configuration, diagnosis of `502 Bad Gateway` caused by `httpd_can_network_connect=off`, verification and security considerations. **The package does not automatically modify firewall or SELinux settings in `%post`.**

See **[Post-installation: firewall and SELinux](docs/POST_INSTALL.md)**.

---

## 🌐 Nginx balancer

The `ollama-grid-balancer` package installs the default Nginx configuration at:

```text
/etc/nginx/conf.d/ollama-grid.conf
```

Phase v1 uses explicit path-based routing:

| Route | Backend |
|---|---|
| `/api/...` | Default CPU, compatible with basic Ollama clients |
| `/cpu/api/...` | `ollama-grid@cpu` |
| `/vulkan/api/...` | `ollama-grid@vulkan` |
| `/rocm/api/...` | `ollama-grid@rocm` |
| `/cuda/api/...` | `ollama-grid@cuda` |
| `/cuda12/api/...` | `ollama-grid@cuda12` |

Backends listen on `127.0.0.1` by default. External access should be provided through Nginx, preferably with TLS, authentication and rate limiting where applicable.

Reload after editing:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## 💬 Recommended clients

Ollama-Grid exposes the native Ollama API through **Nginx on port `8080`**. Two useful clients for interacting with models are:

| Client | Profile | Recommended configuration |
|---|---|---|
| **[Moose](https://github.com/moooossee/moose)** | Native Linux desktop application (GTK/libadwaita) with chats and local files | Select the option to connect to an **existing Ollama instance** and enter the Ollama-Grid address |
| **[Open WebUI](https://github.com/open-webui/open-webui)** | Self-hosted web interface with history, model management and multi-user features | Configure an **Ollama** connection using the Nginx base URL |

In both cases, use **`http://127.0.0.1:8080`** when the client runs directly on the same host and can access its local network. On another machine, replace `127.0.0.1` with the server address and ensure authorized firewall access. **Do not point clients directly at ports 11434–11438**: doing so bypasses failover and the centralized model write policy.

### Moose

- Available on [Flathub](https://flathub.org/apps/io.github.moooossee.Moose) and the project repository.
- Select **existing/external Ollama**, rather than the Ollama instance managed by Moose, to use Ollama-Grid.
- If a privacy mode permits only application-managed Ollama, adjust it according to the Moose documentation to enable external connections to Ollama-Grid.

### Open WebUI

- Under **Admin → Settings → Connections**, configure an **Ollama** connection pointing to the Ollama-Grid API, for example `http://servidor:8080`.
- You can also use `OLLAMA_BASE_URL=http://servidor:8080` during initial setup. This variable specifies the **base** URL, without the `/api` suffix.
- When Open WebUI runs in Docker/Podman, `localhost` refers to the **container**, not the host. Use a host address accessible from the container, such as `host.containers.internal` in Podman when available.
- If both run on the same machine, avoid HTTP port conflicts between **Open WebUI** and **Ollama-Grid Nginx** (which uses port `8080`).

The public Ollama-Grid URL is sufficient to list models, perform inference and request downloads: Nginx forwards write operations (`/api/pull`, `/api/create`, etc.) to the CPU backend and prioritizes GPUs for inference. These clients are **optional** and are not Ollama-Grid RPM dependencies.

---

## 🧩 Backends and ports

| Backend | Service | Default port |
|---|---|---|
| CPU | `ollama-grid@cpu` | `127.0.0.1:11434` |
| Vulkan | `ollama-grid@vulkan` | `127.0.0.1:11435` |
| ROCm | `ollama-grid@rocm` | `127.0.0.1:11436` |
| Legacy CUDA 12.9 | `ollama-grid@cuda12` | `127.0.0.1:11437` |
| Current CUDA | `ollama-grid@cuda` | `127.0.0.1:11438` |
| Nginx | `ollama-grid-balancer` | `0.0.0.0:8080` |

---

## 🔭 Future evolution: execution affinity

Phase v1 retains explicit route-based backend selection. In later releases, `ollama-sessiond` is expected to introduce automatic selection among eligible backends, considering different types of affinity:

- **Session affinity:** preferably keep a conversation on the backend already used.
- **Model affinity:** direct each model to compatible or policy-defined backends.
- **Capacity affinity:** consider available memory, architecture, load, latency, throughput and health.
- **Residency affinity:** prefer the backend where the model is already loaded in RAM or VRAM.

Affinity will be treated as a preference, not an absolute constraint. Compatibility, available capacity and failover will take precedence when the preferred backend cannot serve a request.

Initially, model residency may be recorded only as metadata to guide routing. In a later phase, this mechanism may evolve into active cache management with retention, unloading, prefetching and possible model replication across equivalent backends.

See [`ARCHITECTURE.md`](ARCHITECTURE.md) and [`ROADMAP.md`](ROADMAP.md) for the planned evolution of `ollama-sessiond`.

---

## 🔧 Services

```bash
# Main services
sudo systemctl enable --now ollama-grid@cpu
sudo systemctl enable --now ollama-grid@vulkan
sudo systemctl enable --now ollama-grid@rocm
sudo systemctl enable --now ollama-grid@cuda
sudo systemctl enable --now ollama-grid@cuda12

# Balancer
sudo systemctl enable --now ollama-grid-balancer
```

---

## ✅ Tests

```bash
curl -sSf http://localhost:8080/health
curl -sSf http://localhost:8080/api/version
curl -sSf http://localhost:8080/cpu/api/version
curl -sSf http://localhost:8080/vulkan/api/version
curl -sSf http://localhost:8080/rocm/api/version
curl -sSf http://localhost:8080/cuda/api/version
curl -sSf http://localhost:8080/cuda12/api/version
```

Use only the routes corresponding to installed and active backends.

---

## Licenses

- OllamaGrid: MIT.
- Upstream Ollama: see the upstream project license for the packaged version.
- Models executed by OllamaGrid have their own independent licenses.

---

### Disclaimer

OllamaGrid is an independent community project and is not affiliated with, endorsed by or sponsored by NVIDIA, AMD, Khronos Group or Ollama.  
The logos and trademarks mentioned are the property of their respective owners.  
The symbols used in illustrations and graphic materials are original artistic representations, created solely for illustrative and educational purposes to demonstrate technical compatibility across different architectures.

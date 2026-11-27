**English** | [Português (Brasil)](POST_INSTALL.pt-BR.md)

# Post-installation: firewall and SELinux

This procedure is **manual**, after installing `ollama-grid-balancer` and the required backends. The RPM does not open firewall ports or automatically modify SELinux policies.

## 1. Isolate backend ports

Ollama processes must listen **only on loopback** (`127.0.0.1`), using the corresponding ports:

| TCP port | Service | Recommended exposure |
| --- | --- | --- |
| 11434 | CPU (model store writes and backup) | Loopback only |
| 11435 | Vulkan | Loopback only |
| 11436 | ROCm | Loopback only |
| 11437 | CUDA 12.9 | Loopback only |
| 11438 | CUDA 13 | Loopback only |
| 8080 | Nginx / Ollama-Grid API | Authorized network, if needed |

Check the listeners:

```bash
sudo ss -lntp | grep -E ':(8080|1143[4-8])\b'
```

If a backend listens on `0.0.0.0` or an external IP, set its `OLLAMA_HOST` to `127.0.0.1:<port>` before exposing the service. **Nginx does not protect requests sent directly to backend ports.**

## 2. firewalld (Fedora / systems using firewalld)

Check whether firewalld is active and identify the zone of the interface through which clients connect:

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=public --list-all
```

**Replace `public` with the correct zone.** If the API requires network access and the zone is appropriately restricted, allow only the frontend:

```bash
sudo firewall-cmd --permanent --zone=public --add-port=8080/tcp
sudo firewall-cmd --reload
```

To remove any *explicit port permissions* for backends in that zone:

```bash
for port in 11434 11435 11436 11437 11438; do
    sudo firewall-cmd --permanent --zone=public --remove-port="${port}/tcp"
done
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-all
```

The removal above does not replace an audit of allowed services, rich rules, policies, other zones or external rules. `firewalld` also does not prevent local access to `127.0.0.1`.

**If the API must be local only, do not open port 8080 in the firewall**; also restrict the Nginx `listen` directive to `127.0.0.1:8080`. For external access, consider limiting the source to a trusted subnet and using TLS/authentication, especially on untrusted networks.

## 3. SELinux (Nginx returning 502)

In `Enforcing` mode, SELinux may block Nginx connections to Ollama services, including on `127.0.0.1`. One confirmed symptom is:

```text
connect() to 127.0.0.1:11434 failed (13: Permission denied) while connecting to upstream
```

Diagnose the issue before changing the policy:

```bash
getenforce
getsebool httpd_can_network_connect
sudo tail -n 30 /var/log/nginx/error.log
sudo ausearch -m AVC -ts recent
```

If Nginx is experiencing connection denials and the boolean is `off`, enable it persistently:

```bash
sudo setsebool -P httpd_can_network_connect on
getsebool httpd_can_network_connect
```

This **does not disable SELinux** and does not require restarting Nginx. However, `httpd_can_network_connect` grants **broad network connection permissions to processes covered by the HTTPD policy**, not just to the five local Ollama-Grid ports. For installations with stricter isolation requirements, prefer developing and auditing a service-specific SELinux policy.

## 4. Validate

With at least one active backend:

```bash
sudo nginx -t
curl -i http://127.0.0.1:8080/api/version
curl -i http://127.0.0.1:8080/api/tags
```

To verify explicit routes, use only the backends that are actually active:

```bash
curl -i http://127.0.0.1:8080/cpu/api/version
curl -i http://127.0.0.1:8080/cuda12/api/version
```

If `502 Bad Gateway` occurs, inspect `/var/log/nginx/error.log`: `Permission denied (13)` indicates a possible SELinux denial; `Connection refused (111)` indicates an attempt to connect to a port without a listener; `no live upstreams` indicates that Nginx considers the upstream targets unavailable.

## 5. Write policy limitations

Nginx forwards `/api/pull`, `/api/create`, `/api/copy`, `/api/delete`, `/api/push` and `/api/blobs/...` to the CPU, according to `/etc/ollama-grid/nginx/write-policy.conf`. Inference operations prioritize GPUs and use CPU as a fallback.

These rules apply only to clients connecting through port 8080. **Firewalls, loopback binding and Nginx routing do not prevent authorized local processes from calling another backend's API directly**. Centralizing writes at the proxy also does not replace the atomicity and integrity guarantees provided by Ollama.

> Packaging note: the changes above are system administration decisions and are not applied by the RPM `%post` script. Nginx files packaged as `%config(noreplace)` may generate `.rpmnew` files during upgrades; review them before reloading the service.

# Local AI Setup with Ollama, Open WebUI & Docker

A self-hosted AI environment that allows you to run Large Language Models (LLMs) locally using **Ollama**, interact with them through **Open WebUI**, and manage the web interface using **Docker**.

This setup provides a ChatGPT-like experience through a locally hosted web interface while keeping model execution on your own machine.

## Architecture

The environment consists of three primary components:

| Component | Purpose |
|---|---|
| **Ollama** | Runs and manages local AI models. |
| **Open WebUI** | Provides a browser-based interface for interacting with AI models. |
| **Docker** | Runs Open WebUI in an isolated container. |

### Request Flow

```text
┌──────────────────┐
│     Browser      │
│ localhost:3000   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│    Open WebUI    │
│  Docker Container│
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│      Ollama      │
│ localhost:11434  │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Local LLMs     │
│ Qwen / Llama     │
└──────────────────┘
```

### Service Endpoints

| Service | Endpoint |
|---|---|
| Open WebUI | http://localhost:3000 |
| Ollama API | http://localhost:11434 |

---

## 1. Prerequisites

Before starting, ensure the following requirements are met:

- Linux-based operating system.
- Sufficient RAM and disk space for the selected AI models.
- Internet connectivity for downloading software and models.
- Docker Engine.
- `curl` and `openssl` utilities.
- Sudo privileges for system configuration.

**Note:** Model performance depends on available system resources, including RAM, CPU and GPU capabilities.

---

## 2. Install Ollama

Ollama provides the runtime required to download, manage and execute AI models locally.

### Installation

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Verify Installation

```bash
ollama --version
```

### Enable and Start Ollama

Enable automatic startup:

```bash
sudo systemctl enable ollama
```

Start the service:

```bash
sudo systemctl start ollama
```

Check service status:

```bash
sudo systemctl status ollama --no-pager
```

Official documentation: https://ollama.com/

---

## 3. Download AI Models

Ollama supports multiple open-weight models that can be downloaded and executed locally.

### Download Qwen

```bash
ollama pull qwen3.5:latest
```

### Download Llama

```bash
ollama pull llama3.1:latest
```

### List Installed Models

```bash
ollama list
```

### Run Models from the Terminal

Start Qwen:

```bash
ollama run qwen3.5:latest
```

Start Llama:

```bash
ollama run llama3.1:latest
```

To exit an interactive model session:

```text
/bye
```

**Note:** Model tags and availability may change. Refer to the Ollama model library for currently supported models and tags.

Model library: https://ollama.com/library

---

## 4. Install and Configure Docker

Docker is used to run Open WebUI in a container.

### Verify Docker Installation

```bash
docker --version
```

### Start Docker

If Docker is installed but the Docker daemon is not running:

```bash
sudo systemctl enable --now docker
```

### Verify Docker Service

```bash
sudo systemctl status docker --no-pager
```

### List Containers

```bash
sudo docker ps -a
```

**Troubleshooting: Docker Socket Connection**

If you encounter an error similar to:

```text
Cannot connect to the Docker daemon at unix:///var/run/docker.sock
```

Ensure that the Docker service is running:

```bash
sudo systemctl start docker
```

Official documentation: https://docs.docker.com/engine/install/

---

## 5. Deploy Open WebUI Using Docker

Open WebUI provides a browser-based interface for interacting with locally hosted AI models.

### Docker Image

```text
ghcr.io/open-webui/open-webui:main
```

### Generate a Secret Key

Generate a secure secret key:

```bash
openssl rand -hex 32
```

Save the generated key securely. It will be used as the `WEBUI_SECRET_KEY` environment variable.

### Run Open WebUI

Execute the following command:

```bash
sudo docker run -d \
  --name open-webui \
  --restart unless-stopped \
  -p 127.0.0.1:3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  -e WEBUI_SECRET_KEY='YOUR_GENERATED_SECRET_KEY' \
  ghcr.io/open-webui/open-webui:main
```

### Configuration Breakdown

| Parameter | Description |
|---|---|
| `-d` | Runs the container in detached mode. |
| `--name open-webui` | Assigns a name to the container. |
| `--restart unless-stopped` | Automatically restarts the container unless manually stopped. |
| `-p 127.0.0.1:3000:8080` | Maps host port 3000 to container port 8080, bound to localhost. |
| `--add-host` | Makes the Docker host accessible through `host.docker.internal`. |
| `-v open-webui:/app/backend/data` | Persists Open WebUI application data using a Docker volume. |
| `WEBUI_SECRET_KEY` | Configures the application's secret key. |

### Docker-to-Host Connectivity

Open WebUI runs inside a Docker container, whereas Ollama runs directly on the Linux host.

To allow Open WebUI to communicate with Ollama, the following configuration is used:

```bash
--add-host=host.docker.internal:host-gateway
```

This creates a hostname mapping that allows the container to resolve the Docker host.

Ollama must also listen on an address reachable from the container. Its default localhost-only binding may not be sufficient. Configure Ollama's `OLLAMA_HOST` appropriately for your environment (for example, the Docker bridge gateway address on the host), then restart Ollama.

Do not expose the Ollama API publicly. Restrict access to the required Docker network or trusted host interface.

---

## 6. Verify Open WebUI Deployment

### Check Container Status

```bash
sudo docker ps --filter name=open-webui
```

### Verify Port Mapping

```bash
sudo docker port open-webui
```

Expected output:

```text
8080/tcp -> 127.0.0.1:3000
```

### Check Container Logs

```bash
sudo docker logs open-webui
```

Follow logs in real time:

```bash
sudo docker logs -f open-webui
```

### Access the Web Interface

Open the following URL in your browser:

http://localhost:3000

Complete the initial account setup and verify that the available Ollama models are accessible.

---

## 7. Useful Docker Commands

| Operation | Command |
|---|---|
| List running containers | `sudo docker ps` |
| List all containers | `sudo docker ps -a` |
| Stop Open WebUI | `sudo docker stop open-webui` |
| Start Open WebUI | `sudo docker start open-webui` |
| Restart Open WebUI | `sudo docker restart open-webui` |
| View container logs | `sudo docker logs open-webui` |
| Follow container logs | `sudo docker logs -f open-webui` |
| Inspect container | `sudo docker inspect open-webui` |
| Remove container | `sudo docker rm -f open-webui` |

**Important:** Removing the container does not automatically remove the named Docker volume containing persistent application data.

---

## 8. Troubleshooting

### Open WebUI Cannot Connect to Ollama

Check whether Ollama is running:

```bash
sudo systemctl status ollama
```

Verify API availability on the host:

```bash
curl http://localhost:11434/api/tags
```

If the API is accessible on the host but not from Open WebUI, verify:

- Docker host gateway configuration.
- Ollama listening address (`OLLAMA_HOST`).
- Firewall rules.
- Open WebUI's Ollama connection URL.

For this Docker configuration, the connection URL is typically:

```text
http://host.docker.internal:11434
```

### Open WebUI Is Not Accessible

Check the container:

```bash
sudo docker ps -a
```

Inspect logs:

```bash
sudo docker logs open-webui
```

Check port mapping:

```bash
sudo docker port open-webui
```

### Ollama Models Are Not Listed

Check installed models:

```bash
ollama list
```

Verify API response:

```bash
curl http://localhost:11434/api/tags
```

Ensure Open WebUI is configured to use the correct Ollama API endpoint.

---

## 9. Final Architecture Summary

Once deployment is complete, the local AI environment operates as follows:

1. Ollama manages and executes the locally downloaded AI models.
2. Docker runs Open WebUI as a containerized application.
3. Open WebUI communicates with Ollama through the Docker host gateway.
4. Users interact with AI models through a browser.
5. Open WebUI stores its persistent application data in a Docker volume.

The resulting environment provides a self-hosted AI platform with local model execution and a browser-based interface.

## References

- [Ollama – Official Website](https://ollama.com/)
- [Ollama – Model Library](https://ollama.com/library)
- [Open WebUI – GitHub Repository](https://github.com/open-webui/open-webui)
- [Open WebUI – Documentation](https://docs.openwebui.com/)
- [Docker Engine – Official Documentation](https://docs.docker.com/engine/)

---

**Project:** Local AI Setup  
**Components:** Ollama · Open WebUI · Docker  
**Platform:** Linux  
**Access:** Localhost

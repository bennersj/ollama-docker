# Architecture & Tech Stack

## Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| LLM Runtime | [Ollama](https://ollama.com/) | Serves local LLM models via REST API |
| Container Runtime | Docker / Docker Compose | Cross-platform containerization |
| Model Loader | `curlimages/curl` (sidecar) | One-shot container that pulls the model on first start |
| Web UI (optional) | [Open WebUI](https://github.com/open-webui/open-webui) | Browser-based chat interface |
| Configuration | `.env` file | User-configurable settings |

## Architecture

### Container Topology

```
┌─────────────────────────────────────────────────┐
│  docker compose                                 │
│                                                 │
│  ┌──────────────┐    ┌──────────────────────┐   │
│  │   ollama      │◄───│   model-loader       │   │
│  │  (persistent) │    │  (one-shot, exits)   │   │
│  │  port: 11434  │    │  pulls model via API │   │
│  └──────┬───────┘    └──────────────────────┘   │
│         │                                       │
│         │ (volume: ollama_models)                │
│         │                                       │
│  ┌──────┴───────┐                               │
│  │  open-webui   │  ← optional profile          │
│  │  port: 3000   │                              │
│  └──────────────┘                               │
└─────────────────────────────────────────────────┘
```

### Key Decisions

**1. Sidecar model-loader instead of entrypoint scripts**

A separate `curlimages/curl` container waits for Ollama's healthcheck, then calls the REST API to pull the model. This avoids shell script differences between Windows and macOS and keeps the Ollama container image unmodified.

**2. Named Docker volumes for persistence**

Models are stored in a Docker-managed volume (`ollama_models`), not a bind mount. This avoids filesystem permission issues across platforms and survives container recreation.

**3. Open WebUI as optional profile**

The web UI is defined under a Docker Compose profile so it doesn't start by default. This keeps the default setup lightweight and fast. Users opt in with `--profile ui`.

**4. Configuration via `.env` only**

All user-facing configuration lives in a single `.env` file. No YAML editing required. Defaults are baked into the compose file via `${VAR:-default}` syntax.

**5. Healthcheck-based orchestration**

The `model-loader` and `open-webui` containers use `depends_on: condition: service_healthy` to wait for Ollama to be ready. This replaces fragile sleep-based waits or polling scripts.

### Ports

| Service | Default Port | Configurable Via |
|---------|-------------|-----------------|
| Ollama API | 11434 | `OLLAMA_PORT` in `.env` |
| Open WebUI | 3000 | `WEBUI_PORT` in `.env` |

### Volumes

| Volume | Purpose |
|--------|---------|
| `ollama_models` | Persists downloaded model weights |
| `open_webui_data` | Persists WebUI settings/history (only when UI profile is active) |

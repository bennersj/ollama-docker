# Product Requirements Document

## Purpose

Provide a self-contained, portable Docker-based environment that runs a local LLM via Ollama. The project should be easy to clone, configure, and run on both Windows and macOS with minimal setup.

## Goals

- **Zero-friction setup**: A developer with Docker Desktop and Git installed should go from clone to working LLM API in under 5 minutes (excluding model download time).
- **Cross-platform**: Must work identically on Windows (with WSL 2 / Docker Desktop) and macOS (Intel and Apple Silicon).
- **Self-contained**: No external API keys, cloud services, or accounts required. Everything runs locally.
- **Configurable model**: Users can choose which Ollama model to run without editing infrastructure files.
- **Persistent models**: Downloaded models survive container restarts and `docker compose down` (without `-v`).
- **Clear verification path**: Users should be able to confirm the environment is working via a simple command or script.

## Requirements

### R1 — Local LLM API

The environment must expose an Ollama-compatible REST API on a configurable port (default `11434`). The API must support:

- `/api/generate` — text generation
- `/api/chat` — chat completions
- `/v1/chat/completions` — OpenAI-compatible endpoint

### R2 — Automatic Model Download

On first startup, the configured model must download automatically without manual intervention. The user should be able to monitor download progress.

### R3 — Configuration via Environment File

All user-configurable values (model name, ports) must live in a single `.env` file copied from a provided `.env.example` template.

### R4 — Model Persistence

Downloaded models must persist in a Docker-managed volume so they are not re-downloaded on restart.

### R5 — Documentation

A README must guide users through:

- Prerequisites (Docker Desktop, Git)
- Setup steps (clone, copy `.env`, `docker compose up`)
- Verification (curl command or script)
- Common commands (stop, start, change model)
- Troubleshooting (port conflicts, slow responses, Docker issues)

### R6 — Optional Web UI

A browser-based chat interface (Open WebUI) should be available as an optional component, not included in the default startup. Users who want it can opt in.

### R7 — Portability

The project must not depend on host-installed tools beyond Docker Desktop and Git. No `make`, `bash`, or language runtimes required on the host.

## Out of Scope

- GPU passthrough configuration (document the limitation, don't solve it)
- Production deployment or scaling
- Authentication or multi-user access control
- Custom model training or fine-tuning

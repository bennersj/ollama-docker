# Project Context

Read this file at the start of every session before doing any planning or implementation.

## Project Summary

A portable, self-contained Docker Compose environment for running local LLMs via Ollama. Designed to be cloned and running in minutes on Windows or macOS.

## Tech Stack

- **Docker / Docker Compose** — container runtime and orchestration
- **Ollama** — local LLM server
- **curlimages/curl** — lightweight sidecar for model loading
- **Open WebUI** — optional browser-based chat interface

## Core Documents (`aiDocs/`)

- **PRD.md** — Business requirements. What the project must do and why.
- **architecture.md** — Tech stack, container topology, and key architectural decisions.
- **context.md** — This file. Session instructions, folder layout, and current focus.

## Project Folders

| Folder | Purpose |
|--------|---------|
| `aiDocs/` | Project documents (committed to repo) |
| `ai/guides/` | Reference documentation, external research, notes |
| `ai/roadmaps/` | Roadmaps, plans, and the project overview |
| `ai/changelog.md` | Change log — update with every change |

## Instructions

### Before Any Work

Read the relevant files in `aiDocs/` and `ai/roadmaps/` before starting any planning or implementation task. Do not assume context from prior sessions.

### Roadmap & Plan Files

Each implementation stage should have a **pair** of files in `ai/roadmaps/`:

- `stage_N_roadmap.md` — A checklist of items to complete. References the corresponding plan file.
- `stage_N_plan.md` — Technical implementation specifics. References the corresponding roadmap file.

Both files must cross-reference each other.

### Changelog

Update `ai/changelog.md` with every change. Newest entries at the top. Format: date and brief description.

### Engineering Principles

- **Keep it simple.** This is a greenfield project — no legacy constraints.
- **Do not over-engineer.** Build what is needed now, not what might be needed later.
- **No cruft.** No unused code, dead abstractions, or speculative features.
- **No backward-compatibility baggage.** Make clean decisions without shims or workarounds.
- **Verify before assuming.** Test healthcheck commands, image capabilities, and cross-platform behavior.

## Current Focus

**Project Planning** — Creating project documents, defining architecture, and building the implementation roadmap.

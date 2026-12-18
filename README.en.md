# FateBound (宿命之下) · ai-narrative-engine

[简体中文](./README.md) | **English** | [Live Demo](https://story.justvibe.cloud/)

**FateBound (宿命之下)** is an LLM-driven interactive narrative & text-adventure game and underlying engine built with **Go + Vue 3**. Rather than wrapping a single chat prompt, the backend implements a dedicated game engine with **deterministic state progression, entity tracking, long-context memory compression, narrative validation, pluggable story mods (`mods/FateBound`), and multi-provider AI routing**.

---

## Architecture

```mermaid
flowchart LR
  FE["Vue 3.5 + TypeScript<br/>Pinia + Element Plus + Marked"] -->|HTTP / WebSocket| API["Go Backend :8182<br/>Gin + JWT/OAuth + CORS"]
  API --> Engine["Game Engine Core"]
  subgraph Engine["Game Engine (backend/game_engine)"]
    Mod["Mod Loader<br/>Pluggable story modules"]
    State["State Manager<br/>Deterministic game state"]
    Entity["Entity Manager<br/>Characters / items / relations"]
    Comp["Compression Manager<br/>Long-context summarization"]
    Valid["Narrative Validator<br/>Output structure & rule checks"]
  end
  API --> Router["Multi-Provider AI Router<br/>OpenAI / Anthropic / Google / Custom"]
  API --> DB["SQLite (GORM)<br/>Sessions / Saves / Users / Models"]
```

---

## Core Capabilities

- **Modular Story Engine (`mod_loader.go`)**: World settings, stat rules, opening events, and character templates live in mounted mod directories (`./mods`), allowing new genres without modifying engine code.
- **Structured State & Entity Management (`state_manager.go`, `entity_manager.go`)**: Decouples free-form LLM prose from deterministic game state, tracking attributes, locations, inventory, and relationships with unit tests.
- **Long-Context Compression (`compression_manager.go`)**: Summarizes older turns as sessions grow, keeping token usage bounded while retaining plot-critical facts.
- **Narrative Validation (`narrative_validator.go`)**: Validates model-generated narrative and state patches to reduce hallucination-driven save corruption.
- **Multi-Provider Routing & Admin Console**: Supports OpenAI, Anthropic, Google, and custom OpenAI-compatible endpoints, JWT + OAuth auth, an admin dashboard, and Docker Compose deployment.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| Backend | Go 1.24, Gin, GORM + SQLite, Gorilla WebSocket, JWT |
| Frontend | Vue 3.5, TypeScript 5.6, Vite 6, Pinia, Vue Router, Element Plus, Marked |
| Deployment | Docker, Docker Compose (healthchecks + read-only mod mounts), Nginx |

---

## Directory Layout

```text
.
├── backend/
│   ├── main.go                 # Entrypoint, CORS & server startup (:8182)
│   ├── game_engine/            # Core engine (state, entity, compression, validator, mod loader)
│   ├── controllers/            # game / chat / ai / provider / model / auth / admin
│   ├── services/               # AI provider clients & orchestration
│   ├── models/                 # GORM models & auto-migration
│   └── routes/                 # REST & WebSocket route registration
├── frontend/                   # Vue 3 + TypeScript client
├── mods/                       # Pluggable story modules (mounted read-only)
├── deploy/                     # Nginx reverse proxy config
├── docker-compose.yml          # Container orchestration & healthchecks
└── DEPLOYMENT.md               # Production deployment runbook
```

---

## Quick Start

### 1. Environment Variables

```bash
cp .env.example .env
# Set JWT_SECRET and at least one provider key (OPENAI_API_KEY / ANTHROPIC_API_KEY / GOOGLE_API_KEY)
```

### 2. Option A: Docker Compose (Recommended)

```bash
docker compose up -d --build
```

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:8182` (health check: `/health`)

### 3. Option B: Local Development

```bash
# Backend
cd backend
go run main.go

# Frontend (new terminal)
cd frontend
npm install
npm run dev
```

---

## Running Tests

```bash
cd backend
go test ./...
```

---

## License

MIT

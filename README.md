# PrakVerse

**A local-first personal AI operating environment.**

PrakVerse gives you a durable, privacy-respecting personal AI workspace that runs on your own machine—without paid APIs, cloud lock-in, or sending personal documents to third-party services. **Priyumvada** (*Priyu*) is the default assistant persona that operates through it.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg)](pyproject.toml)

---

## Why PrakVerse?

Most personal AI assistants trade away privacy and durability: your notes live on someone else's servers, tools break when subscriptions or APIs change, and automations run without clear boundaries or audit trails.

PrakVerse solves this with a modular, local-first core:

- **Zero-cloud core:** Memory, search, planning, and audit logging run entirely locally with Python's standard library—no API keys or accounts required.
- **Persistent, cited memory:** Your facts and indexed project documents stay in local SQLite (FTS5) databases with source and line-number citations.
- **Safe local automation:** Tool invocations pass through a mandatory deny-list and write to an append-only JSONL audit log (`data/audit.jsonl`).
- **Replaceable adapters:** Local model inference (Ollama), semantic embeddings (ChromaDB), browser control (Playwright), GUI control (PyAutoGUI), voice (faster-whisper / Piper / openWakeWord), terminal UI (Textual), and stdio MCP servers are all optional, swappable layers.

---

## Key Features

- **Durable Memory & Knowledge Pipelines:** Store manual memories and confirmed facts in SQLite FTS5, ingest local folders (`.txt`, `.md`, `.py`, `.js`, `.ts`, `.json`, `.yaml`, `.toml`, `.html`, `.pdf`, `.docx`, and more), and recall snippets with exact file and line citations. Secret-like paths (`.env`, SSH keys, cloud credentials, tokens, passwords, private keys) are automatically skipped.
- **Central Intel:** Organize multiple local repositories and document folders as a named project catalog (`intel_projects.json`), sync them into the shared knowledge store, and track file/chunk counts and sync status.
- **Model Orchestration:** Hardware-aware doctor checks (`prak doctor`) detect available RAM and GPUs to recommend safe local models (e.g., `qwen2.5:3b` on machines with <16 GiB RAM, `qwen2.5:7b` on ≥16 GiB RAM) served via Ollama alongside `nomic-embed-text` embeddings.
- **Safety-Gated Tool Registry & Bounded Autonomy:** Execute shell, file, clipboard, app, browser, and GUI actions through a unified registry enforced by a permanent deny-list (`sudo`, disk formatting, credential/SSH paths, destructive root deletions). Plans are capped by an action budget (`--max-actions`), skills can be dropped into `skills/` as YAML/JSON/Python, and recurring jobs run via a persistent SQLite scheduler.
- **Multiple Interfaces:** Use the CLI (`prak`), the Textual terminal dashboard (`prak up`), the local browser/PWA interface (`prak app` / `prakverse`), or the native Tk desktop app packaged for Debian (`prakverse-app`).
- **Voice Ready:** Optional local speech-to-text (`faster-whisper`), text-to-speech (`Piper`), and wake-word pipeline targeting **Hey Priyumvada**, with graceful fallback to typed chat (`prak chat`).
- **MCP Integration:** Minimal stdio Model Context Protocol client (`src/prakverse/control/mcp.py`) configured via `mcp.json` to connect local tool servers without hosted services.

---

## Architecture Overview

```mermaid
flowchart TD
    UI["Interfaces: CLI (prak) · Textual Dashboard · Local Web App · Native Tk App"] --> Brain["Model Orchestration (Ollama Client + Persona + Session History)"]
    Voice["Voice Layer (faster-whisper · Piper · Wake Word)"] --> Brain
    Brain --> Agent["Bounded Autonomy (TaskPlan · SkillLoader · Scheduler)"]
    Agent --> Registry["Safety-Gated Tool Registry (Deny-List + Dry-Run Support)"]
    Registry --> Tools["Local Tools · Browser (Playwright) · GUI (PyAutoGUI) · MCP (stdio)"]
    Registry --> Audit["Append-Only Audit Log (data/audit.jsonl)"]
    Brain --> Memory["Memory Pipeline (SQLite FTS5 Facts + Knowledge Store + Optional ChromaDB)"]
    Memory --> Intel["Central Intel Catalog (intel_projects.json)"]
    Intel --> Sources["Local Documents & Project Repositories"]
```

### Repository Structure

```text
PrakVerse/
├── src/prakverse/
│   ├── cli.py              # Main CLI entry point (`prak`, `prakverse`, `prak-verse`)
│   ├── config.py           # Environment-variable & path configuration
│   ├── doctor.py           # Hardware, Ollama, and model diagnostics
│   ├── safety.py           # Mandatory deny-list & execution risk policy
│   ├── memory_store.py     # SQLite FTS5 memory store
│   ├── knowledge.py        # Document ingestion, secret filtering, citations & facts
│   ├── intel.py            # Central Intel multi-project catalog & sync
│   ├── web.py              # Local HTTP server + web UI (`web_assets/`)
│   ├── native_app.py       # Native Tk desktop client
│   ├── brain/              # Ollama client, persona loader, session & history
│   ├── agent/              # Bounded planner, YAML/JSON/Python skill loader, scheduler
│   ├── tools/              # Safety-gated registry, local tools, browser, GUI, audit log
│   ├── voice/              # Local STT/TTS and wake-word pipeline
│   ├── ui/                 # Textual terminal dashboard
│   └── control/            # Local stdio MCP client
├── tests/                  # Pytest test suite (12 modules)
├── packaging/              # Debian `.deb` builder, launchers, and `.desktop` file
├── scripts/                # User-level systemd installer
├── systemd/                # User-scoped systemd service unit
├── config.yaml             # Assistant persona, runtime defaults & safety config
├── intel_projects.json     # Example Central Intel project catalog
├── mcp.json                # Local stdio MCP server definitions
├── pyproject.toml          # Packaging, extras, script entry points & pytest config
├── ARCHITECTURE.md         # Concise architecture notes
├── DECISIONS.md            # Phase 0 design decisions
└── USER_GUIDE.md           # Quick command reference
```

---

## Quickstart

### Prerequisites

- **Python 3.11+**
- **Git**
- *(Optional, for local LLM chat and embeddings)* **[Ollama](https://ollama.com/download)**

### 1. Clone and Install

**Linux / macOS:**

```bash
git clone https://github.com/prak05/PrakVerse.git
cd PrakVerse

python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/prak05/PrakVerse.git
cd PrakVerse

python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
```

### 2. Install Optional Extras (as needed)

```bash
pip install -e ".[memory]"   # ChromaDB vector store, PDF & DOCX ingestion
pip install -e ".[skills]"   # YAML skill definitions (PyYAML)
pip install -e ".[ui]"       # Textual terminal dashboard (`prak up`)
pip install -e ".[browser]"  # Playwright browser tools (then run: playwright install chromium)
pip install -e ".[gui]"      # PyAutoGUI desktop control (Wayland / X11)
pip install -e ".[voice]"    # faster-whisper, openWakeWord, sounddevice, soundfile
```

### 3. Set Up Local Models with Ollama (Optional)

The core memory, ingestion, planning, and audit features work without Ollama. To enable chat and embeddings:

1. Install Ollama for your platform from [ollama.com/download](https://ollama.com/download).
2. Start the server and pull the recommended models:

```bash
ollama serve
ollama pull qwen2.5:3b        # CPU-safe default (<16 GiB RAM); use qwen2.5:7b with 16+ GiB RAM
ollama pull nomic-embed-text  # Embedding model for semantic search
```

### 4. Verify & Run

```bash
prak doctor          # Inspect hardware, Ollama status, and configured models
prak status          # Show local core status and memory count
prak chat            # Start interactive chat with Priyumvada
prak up              # Launch the Textual dashboard (requires `.[ui]`)
prak app             # Launch the local web UI on http://127.0.0.1:8765
```

> **Tip:** Invoking `prakverse` or `prak-verse` directly launches the local web UI (`--host`, `--port`, `--no-browser`). Use `prak` for all CLI subcommands.

### Common Workflows

```bash
# Memories & knowledge ingestion
prak remember "PrakVerse is local-first." --source project
prak search "local-first"
prak ingest ~/Documents
prak recall "project architecture"
prak fact remember "Prefer local CPU-safe models." --source confirmed
prak fact list
prak memory export /tmp/prakverse-memory.json

# Central Intel multi-project sync
prak intel list
prak intel sync
prak intel status

# Bounded plans, skills & scheduling
prak plan system_info list_apps
prak skill list
prak skill run my-skill
prak schedule add morning-notes 86400 my-skill
prak schedule list
prak schedule run-due

# Voice transcription on a local audio file (requires `.[voice]`)
prak listen --audio recording.wav
```

### Debian Package & User Service (Linux)

To build and install the native Tk desktop package (requires `dpkg-deb` and `python3-tk`):

```bash
./packaging/build-deb.sh
sudo apt install ./dist/prakverse_0.2.0_amd64.deb
prakverse-app
```

To run the dashboard as a user-scoped systemd service (no `sudo` required):

```bash
./scripts/install-user-service.sh
systemctl --user enable --now prakverse.service
```

---

## Configuration

PrakVerse is configured through **environment variables** and local config files.

### API Keys & Secrets

**No API keys or cloud credentials are required.** `cloud_apis_enabled` defaults to `false` in `config.yaml`, and all core components run locally.

If you connect optional external tools or MCP servers that need secrets:
- Store them in your shell environment or a local `.env` file (excluded by `.gitignore`).
- **Never** commit `.env`, API keys, tokens, SSH keys, or personal runtime databases (`data/*`, `*.sqlite3`, `audit.jsonl`).
- The ingestion layer automatically skips `.env*`, SSH/AWS directories, and filenames matching secret, token, password, API-key, or private-key patterns.

### Environment Variables

All runtime paths, models, and persona settings can be overridden via environment variables (see [`src/prakverse/config.py`](src/prakverse/config.py) and [`src/prakverse/brain/persona.py`](src/prakverse/brain/persona.py)):

| Variable | Default | Description |
| --- | --- | --- |
| `PRAKVERSE_DATA_DIR` | `./data` | Base directory for local databases, knowledge index, and logs |
| `PRAKVERSE_MEMORY_DB` | `<data_dir>/memory.sqlite3` | Path to the SQLite FTS5 memory database |
| `PRAKVERSE_MEMORY_DIR` | `<data_dir>/knowledge` | Directory for the knowledge store and Central Intel state |
| `PRAKVERSE_AUDIT_LOG` | `<data_dir>/audit.jsonl` | Path to the append-only JSONL tool audit log |
| `PRAKVERSE_SCHEDULE_DB` | `<data_dir>/schedules.sqlite3` | Path to the persistent scheduler database |
| `PRAKVERSE_SKILLS_DIR` | `./skills` | Directory scanned for YAML, JSON, and Python skills |
| `PRAKVERSE_MCP_CONFIG` | `./mcp.json` | Path to local stdio MCP server definitions |
| `PRAKVERSE_INTEL_CATALOG` | `./intel_projects.json` | Path to the Central Intel project catalog JSON |
| `PRAKVERSE_OLLAMA_URL` | Auto-detected (`127.0.0.1:11435` or `11434`) | Local Ollama server base URL |
| `PRAKVERSE_CHAT_MODEL` | `qwen2.5:3b` | Ollama model used for chat |
| `PRAKVERSE_EMBED_MODEL` | `nomic-embed-text` | Ollama model used for embeddings |
| `PRAKVERSE_WHISPER_MODEL` | `base` | `faster-whisper` model size for local STT |
| `PRAKVERSE_PIPER_MODEL` | `""` | Path to a local Piper TTS voice model (optional) |
| `PRAKVERSE_ASSISTANT_NAME` | `Priyumvada` | Assistant display name |
| `PRAKVERSE_SYSTEM_PROMPT` | Value in `config.yaml` | Override the assistant system prompt |

### Local Configuration Files

- **`config.yaml`:** Editable assistant persona (`name`, `nickname`, `pronouns`, `system_prompt`), runtime defaults (`ollama_url`, `chat_model`, `embedding_model`, `cloud_apis_enabled`, `dry_run`, voice settings), and safety deny-list categories.
- **`intel_projects.json`:** Named list of local project directories (`name`, `path`, `domain`) synced by `prak intel sync`. **Note:** The default file contains example absolute paths from the author's machine—update it or point `PRAKVERSE_INTEL_CATALOG` at your own copy before syncing.
- **`mcp.json`:** Local stdio MCP servers in the format `{"servers": {"name": {"command": "...", "args": [], "cwd": "..."}}}`.

---

## Contributing

Contributions are welcome! PrakVerse is designed around small, modular, well-tested layers.

### Development Setup & Checks

1. Fork the repository and create a feature branch from the default branch (`master`).
2. Install in editable mode inside a virtual environment (`python -m pip install -e .`).
3. Run the test suite:

```bash
python -m pytest
```

4. Format and lint with Ruff (configured in [`.pre-commit-config.yaml`](.pre-commit-config.yaml)):

```bash
ruff check --fix .
ruff format .
```

*(Optional)* Install pre-commit hooks with `pre-commit install` so checks run automatically before each commit.

### Guidelines & Design Invariants

- **Keep the core dependency-free:** Core features should rely on Python's standard library. Place heavy integrations (vector DBs, browser automation, GUI, voice, UI frameworks) behind optional extras in `pyproject.toml`.
- **Respect safety boundaries:** Every new tool must register through `ToolRegistry` so it passes `SafetyPolicy.check()` and writes to `AuditLog`. Never bypass the deny-list or add silent permissions for deleting files, sending messages, publishing, spending money, or modifying system settings.
- **No secrets or personal paths in commits:** Double-check diffs before opening a PR to avoid committing `.env` files, API keys, local databases, or machine-specific runtime logs.
- **Write focused tests:** Add or update unit tests under `tests/` (mocking external binaries, Ollama, or GUI/browser layers so `python -m pytest` stays fast and offline).
- **Document user-facing changes:** Update `README.md`, `USER_GUIDE.md`, or `ARCHITECTURE.md` when adding CLI commands, env vars, or adapters.

---

## Roadmap

### Completed Milestones
- **Phase 0 — Core & Diagnostics:** SQLite FTS5 memory store, hardware/Ollama doctor, safety policy foundation.
- **Phase 1 — Local Brain:** Ollama streaming client, editable persona (`Priyumvada`), conversation history.
- **Phase 2 — Safety-Gated Tools:** Local tool registry, mandatory deny-list, append-only JSONL audit log.
- **Phase 3 — Local Knowledge & Central Intel:** Document ingestion with secret filtering and citations, confirmed facts, optional ChromaDB/Ollama embeddings, multi-project catalog sync.
- **Phase 4 — Browser & Desktop Tools:** Optional Playwright and PyAutoGUI adapters routed through the audited registry.
- **Phase 5 — Local Voice Layer:** Optional `faster-whisper` STT, Piper TTS, and wake-word architecture.
- **Phase 6 — Bounded Autonomy:** Action-budgeted task plans, YAML/JSON/Python skill loader, persistent interval scheduler, stdio MCP client.
- **Phase 7 — Interfaces & Packaging (`v0.2.0`):** Textual dashboard, local web/PWA app, native Tk desktop app, Debian `.deb` packaging, and user-level systemd service.

### Upcoming / Open for Contributors
- **Cross-platform doctor & tool polish:** Add macOS and Windows hardware detection in `doctor.py` and native clipboard/app adapters alongside Linux (`wl-copy`/`xclip`, `uname`, `ps`).
- **Config file unification:** Load all runtime settings (`dry_run`, `chat_model`, `ollama_url`, voice config) consistently from `config.yaml` with env-var precedence.
- **Live microphone & wake-word loop:** Complete streaming audio capture in `prak listen` using `sounddevice` and `openWakeWord` for hands-free **Hey Priyumvada**.
- **Template Central Intel catalog:** Ship a portable `intel_projects.example.json` so new users aren't tied to author-specific paths.
- **Packaging & CI:** Add GitHub Actions for `pytest` + `ruff` across Linux/macOS/Windows, plus macOS/Windows installer instructions.
- **Richer MCP & skill ecosystem:** Wire MCP server tools directly into `ToolRegistry` and add example YAML/Python skills with documentation.

---

## License

PrakVerse is released under the [MIT License](LICENSE) — Copyright (c) 2026 Prakhar Sharma.

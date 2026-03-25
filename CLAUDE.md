# CLAUDE.md - OpenViking Codebase Guide

## Project Overview

OpenViking is an open-source **Context Database for AI Agents** by ByteDance. It replaces fragmented vector storage with a filesystem-based paradigm using `viking://` protocol URIs and a virtual filesystem hierarchy. Key concepts:

- **Filesystem Management Paradigm**: Unified context organization via virtual directories
- **Tiered Context Loading**: L0/L1/L2 three-level structure for efficient context management
- **Directory Recursive Retrieval**: Hierarchical semantic search
- **VikingBot**: AI agent framework built on top of OpenViking

## Repository Structure

```
openviking/          # Core Python package
  core/              # Data models, context definitions, building_tree
  server/            # FastAPI HTTP server (routers/, auth, config, models)
  storage/           # Storage layer (viking_fs, vectordb adapters, transactions)
  retrieve/          # Retrieval system (hierarchical_retriever, intent_analyzer)
  parse/             # Document parsers (PDF, Markdown, Word, Excel, HTML, Code, etc.)
  session/           # Session management (compressor, memory_extractor)
  models/            # Data models and embedding
  message/           # Message types
  utils/             # Utilities and configuration
  prompts/           # Prompt templates (YAML)
  client.py          # LocalClient
  async_client.py    # AsyncOpenViking singleton client
  sync_client.py     # SyncOpenViking client
  pyagfs/            # AGFS Python bindings
  console/           # Web console UI
openviking_cli/      # CLI client (HTTP client, session, config, exceptions)
bot/vikingbot/       # VikingBot agent framework
  agent/             # Agent core loop
  channels/          # Chat integrations (Telegram, Slack, Feishu, DingTalk, QQ)
  cli/               # Typer CLI commands
  config/            # Configuration management
  skills/            # Agent skills
  sandbox/           # Code execution sandbox
  bridge/            # Node.js bridge
crates/ov_cli/       # Rust CLI tool (clap + tokio + ratatui TUI)
src/                 # C++ extensions (pybind11, built via CMake)
third_party/         # AGFS (Go), croaring, leveldb, rapidjson, spdlog
tests/               # Test suite (mirrors source structure)
docs/                # Documentation (en/ and zh/)
examples/            # Example implementations
```

## Prerequisites

- **Python** 3.10+
- **Go** 1.22+ (for AGFS components)
- **Rust** 1.88+ (for `ov_cli`)
- **CMake** 3.12+
- **C++ Compiler**: GCC 9+ or Clang 11+ (C++17 required)

## Common Commands

```bash
# Setup
uv sync --all-extras                    # Install all dependencies
source .venv/bin/activate               # Activate virtualenv

# Build (compiles Go AGFS + Rust CLI + C++ extensions)
make build                              # Full build via setup.py
make check-deps                         # Verify all build prerequisites
make clean                              # Remove build artifacts

# Rebuild after modifying AGFS/C++ code
uv pip install -e . --force-reinstall

# Build Rust CLI separately
cargo install --path crates/ov_cli

# Run server
openviking-server                       # Start FastAPI HTTP server

# Run CLI
ov <command>                            # Rust CLI (or `openviking <command>`)
vikingbot                               # VikingBot CLI

# Test
pytest                                  # Run all tests with coverage
pytest tests/server/                    # Run specific test directory
pytest tests/server/test_health.py      # Run specific test file
pytest -k "test_name"                   # Run specific test by name

# Lint & Format
ruff check .                            # Lint
ruff check --fix .                      # Lint with auto-fix
ruff format .                           # Format code
mypy openviking/                        # Type check
```

## Code Conventions

### Copyright Header (mandatory on all Python files)

```python
# Copyright (c) 2026 Beijing Volcano Engine Technology Co., Ltd.
# SPDX-License-Identifier: Apache-2.0
```

### Python Style

- **Line length**: 100 characters
- **Formatter/Linter**: Ruff (configured in `pyproject.toml`)
- **Quote style**: Double quotes
- **Imports**: `from __future__ import annotations` at top; grouped as stdlib, third-party, local; no wildcard imports; explicit `__all__` exports
- **Type hints**: Use `typing` types; `TYPE_CHECKING` guard for circular imports
- **Naming**: `PascalCase` classes, `snake_case` functions, `_leading_underscore` private, `UPPER_SNAKE_CASE` constants
- **Docstrings**: Google-style with Args/Returns sections
- **Error handling**: Custom exception hierarchy from `OpenVikingError`; exception classes carry `message`, `code`, `details`; error codes follow gRPC conventions
- **Async**: async/await patterns throughout; `asyncio_mode = "auto"` for tests

### Ruff Rules

Enabled: E (pycodestyle errors), W (warnings), F (pyflakes), I (isort), C (flake8-comprehensions), B (flake8-bugbear). Ignored: E501, B008, C901, B006, B904, E741, E722, B027. `__init__.py` allows F401 (unused imports).

### C++ Style

`.clang-format`: Google style, C++11, 2-space indent, 80-char columns.

### Pre-commit Hooks

Ruff auto-fix and format run on commit (`.pre-commit-config.yaml`).

## Testing

- **Framework**: pytest with pytest-asyncio (`asyncio_mode = "auto"`)
- **Coverage**: `--cov=openviking --cov-report=term-missing` (default in addopts)
- **Test paths**: `tests/` directory, mirroring source structure
- **Naming**: Files `test_*.py`, classes `Test*`, functions `test_*`
- **Fixtures**: Shared in `conftest.py` files at each level; function-scoped for isolation
- **Async tests**: Write as `async def test_*()` - auto-detected by pytest-asyncio
- **Test pattern**: Use `httpx.AsyncClient` for server endpoint tests

## Git Conventions

- **Commit format**: Conventional Commits - `<type>(<scope>): <subject> (#<PR>)`
- **Types**: `feat`, `fix`, `refactor`, `docs`, `ci`, `chore`
- **Scope**: Component or module affected (e.g., `server`, `bot`, `resource`, `config`)
- **Subject**: Imperative mood, concise

## Entry Points

| Command | Source | Description |
|---------|--------|-------------|
| `ov` / `openviking` | `openviking_cli.rust_cli:main` | Rust CLI wrapper |
| `openviking-server` | `openviking_cli.server_bootstrap:main` | FastAPI HTTP server |
| `vikingbot` | `vikingbot.cli.commands:app` | VikingBot CLI (Typer) |

## Key Dependencies

- **HTTP/API**: FastAPI, uvicorn, httpx
- **Data**: Pydantic, protobuf, msgpack
- **AI/LLM**: OpenAI SDK, LiteLLM (multi-provider)
- **Embedding**: Volcengine SDK
- **Document parsing**: pdfplumber, python-docx, python-pptx, openpyxl, ebooklib, tree-sitter (multi-language)
- **Async**: asyncio, aiohttp, websockets
- **Logging**: loguru
- **CLI**: Typer (Python), Clap (Rust)

## Configuration

Main config file: `~/.openviking/ov.conf` (JSON) - contains embedding provider settings, VLM config, and API keys. See `CONTRIBUTING.md` for full config example.

## Architecture Notes

- **Multi-language build**: `setup.py` orchestrates Go (AGFS binary + C binding), Rust (ov CLI), and C++ (pybind11 extensions) compilation into the Python package
- **Dual mode**: SDK can run embedded (LocalClient) or as HTTP server/client
- **Storage**: Virtual filesystem (`viking_fs.py`) with pluggable vector DB backends
- **URI scheme**: All resources addressed via `viking://` protocol URIs

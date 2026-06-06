# Hermes Agent

A multi-provider AI agent framework with gateway integrations, tool orchestration, plugin system, and 17k+ test coverage. Supports Claude, OpenAI, OpenRouter, and many other providers.

## Development Environment

```bash
source .venv/bin/activate   # or: source venv/bin/activate
```

`scripts/run_tests.sh` probes `.venv` first, then `venv`, then `$HOME/.hermes/hermes-agent/venv`.

## Project Structure

```
hermes-agent/
├── run_agent.py         # AIAgent class — core conversation loop (~12k LOC)
├── model_tools.py       # Tool orchestration, discover_builtin_tools()
├── toolsets.py          # Toolset definitions
├── cli.py               # HermesCLI class (~11k LOC)
├── hermes_state.py      # SessionDB — SQLite with FTS5 search
├── hermes_constants.py  # get_hermes_home(), profile-aware paths
├── hermes_logging.py    # setup_logging() — agent.log / errors.log / gateway.log
├── batch_runner.py      # Parallel batch processing
├── agent/               # Provider adapters, memory, caching, compression
├── hermes_cli/          # CLI subcommands, setup wizard, plugins, skin engine
├── tools/               # Tool implementations (auto-discovered via tools/registry.py)
│   └── environments/    # Terminal backends (local, docker, ssh, modal, etc.)
├── gateway/             # Messaging gateway — run.py + session.py + platforms/
│   └── platforms/       # Telegram, Discord, Slack, WhatsApp, Matrix, etc.
├── plugins/             # Plugin system
│   ├── memory/          # Memory providers (honcho, mem0, supermemory, ...)
│   ├── model-providers/ # Inference backends (openrouter, anthropic, gmi, ...)
│   └── kanban/          # Multi-agent board dispatcher + worker plugin
├── skills/              # Built-in skills
├── optional-skills/     # Heavier skills (NOT active by default)
├── ui-tui/              # Ink (React) terminal UI — `hermes --tui`
├── cron/                # Scheduler — jobs.py, scheduler.py
├── scripts/             # run_tests.sh, release.py
├── website/             # Docusaurus docs site
└── tests/               # Pytest suite (~17k tests across ~900 files)
```

**User config:** `~/.hermes/config.yaml` (settings), `~/.hermes/.env` (API keys only).
**Logs:** `~/.hermes/logs/` — `agent.log` (INFO+), `errors.log` (WARNING+), `gateway.log`.

## File Dependency Chain

```
tools/registry.py → tools/*.py → model_tools.py → run_agent.py / cli.py
```

## Running Tests

```bash
./scripts/run_tests.sh                     # full suite
pytest tests/path/to/test_file.py -v       # single file
pytest -k "test_name_pattern"              # pattern match
```

## Adding a Gateway Platform

See `gateway/platforms/` for existing adapters and `ADDING_A_PLATFORM.md` for the step-by-step guide.

## API Keys

Store all credentials in `~/.hermes/.env`. Never hardcode keys in source files.

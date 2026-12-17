# taskpilot

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/taskpilot/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/taskpilot/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

**TaskPilot** is a lightweight automation & task-scheduling toolkit for Python.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
CONTRIBUTING.md
docs/ (index.html)
examples/ (tasks.yaml)
pyproject.toml
src/ (taskpilot)
tests/ (test_actions.py, test_config.py, test_cron.py, test_scheduler.py...)
```

## Quick start

```bash
pip install -e .
taskpilot --help
```

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)

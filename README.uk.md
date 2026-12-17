# taskpilot

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/taskpilot/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/taskpilot/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Легкий інструмент планування задач і автоматизації на Python із підтримкою cron-виразів, плагінних дій (`log`, `shell`, `http`, `webhook`), YAML-конфігурації та CLI. Перевірено в CI на Python **3.10–3.12**.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
CONTRIBUTING.md
docs/ (index.html)
examples/ (tasks.yaml)
pyproject.toml
src/ (taskpilot)
tests/ (test_actions.py, test_config.py, test_cron.py, test_scheduler.py...)
```

## Швидкий старт

```bash
pip install -e .
taskpilot --help
```

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)

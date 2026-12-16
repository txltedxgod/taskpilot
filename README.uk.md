# TaskPilot

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/taskpilot/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/taskpilot/actions/workflows/ci.yml)

Легкий інструмент планування задач і автоматизації на Python із підтримкою cron-виразів, плагінних дій (`log`, `shell`, `http`, `webhook`), YAML-конфігурації та CLI.

## Швидкий старт

```bash
git clone https://github.com/txltedxgod/taskpilot.git
cd taskpilot
pip install -e ".[dev]"
```

```bash
taskpilot list -c examples/tasks.yaml
taskpilot next -c examples/tasks.yaml
taskpilot run -c examples/tasks.yaml --task heartbeat --dry-run
taskpilot serve -c examples/tasks.yaml --poll 60
```

Локальна візуалізація розкладу доступна в `docs/index.html`.

## Тести

```bash
pytest
```

## Ліцензія

[MIT](LICENSE)

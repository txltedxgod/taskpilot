# TaskPilot

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/taskpilot/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/taskpilot/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Code style: ruff](https://img.shields.io/badge/lint-ruff-261230.svg)](https://github.com/astral-sh/ruff)

Легкий інструмент планування задач і автоматизації на Python із підтримкою cron-виразів, плагінних дій (`log`, `shell`, `http`, `webhook`), YAML-конфігурації та CLI. Перевірено в CI на Python **3.10–3.12**.

## Демо — Flight Deck

Локальна візуалізація розкладу з [`examples/tasks.yaml`](examples/tasks.yaml) доступна в [`docs/index.html`](docs/index.html): таймери зворотного відліку, перемикання стану задач, ручний запуск, журнал подій, світла/темна тема та інтерфейс EN/UK.

```bash
open docs/index.html      # macOS
start docs\index.html     # Windows
```

## Встановлення

Потрібен Python 3.10–3.12.

```bash
git clone https://github.com/txltedxgod/taskpilot.git
cd taskpilot
pip install -e ".[dev]"
```

## Швидкий старт

```bash
taskpilot list -c examples/tasks.yaml
taskpilot next -c examples/tasks.yaml
taskpilot run -c examples/tasks.yaml --task heartbeat --dry-run
taskpilot serve -c examples/tasks.yaml --poll 60
```

## Тести та перевірки

```bash
ruff check .
mypy
pytest --cov=taskpilot --cov-report=term-missing
```

## Ліцензія

[MIT](LICENSE)

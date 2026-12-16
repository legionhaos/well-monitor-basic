# Well Monitor (расширенный трек — Вариант Б)

## Назначение
Учебный проект мониторинга нефтяной скважины с настроенным рабочим местом разработчика (Лабораторная работа № 1 курса «Программирование и прототипирование ИТ-решений»).

Подробный отчёт о выполнении работы находится в **[REPORT.md](REPORT.md)**.

## Требования
- Python 3.11+ (`Python 3.14.8`)
- Visual Studio Code с расширениями Python и Python Debugger
- Git (`git version 2.56.0`)

## Создание окружения
```bash
python -m venv .venv
source .venv/bin/activate      # Linux / macOS
# .\.venv\Scripts\Activate.ps1 # Windows PowerShell
```

## Запуск из терминала
```bash
PYTHONPATH=src python -m well_monitor.main
```

## Запуск через VS Code
Нажмите `F5` (конфигурация в `.vscode/launch.json`) или `Ctrl + Shift + B` (задача сборки в `.vscode/tasks.json`).

## Отладка
Поставьте точку останова в `src/well_monitor/main.py` внутри `print_well_card()` и нажмите `F5`.

## Структура проекта
```text
well-monitor-basic/
├── .gitignore
├── README.md
├── REPORT.md
├── pyproject.toml
├── .vscode/
│   ├── settings.json    # Настройки редактора и extraPaths
│   ├── launch.json      # Конфигурация запуска и отладки (F5)
│   └── tasks.json       # Задача запуска (Ctrl+Shift+B)
└── src/
    └── well_monitor/
        ├── __init__.py  # Метаданные пакета (__version__)
        ├── config.py    # Конфигурация и параметры скважины
        └── main.py      # Точка входа (print_well_card)
```

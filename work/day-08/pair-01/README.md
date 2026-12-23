День 08 · Пара 01 — Аннотации типов и статическая проверка (Pylance · mypy · pytest)


Цель работы

Освоить синтаксис аннотаций типов в Python (str, int, Path, list[str], dict[str, int], -> None), настройку статической проверки типов в редакторе VS Code (Pylance basic) и через анализатор mypy, а также выполнить расстановку пропущенных аннотаций в учебном проекте «Отчёт кафе».

Выполненные шаги

1. Проверка работы статического анализатора (otchet-kafe-start, главы 4.1–4.4):
	• развёрнуто виртуальное окружение .venv, установлены зависимости (mypy, ruff, pytest) и запущен консольный отчёт смены (python main.py, итог смены 4 937,50 ₽);
	• в параметрах рабочей области VS Code активирован режим python.analysis.typeCheckingMode = "basic";
	• создан тестовый модуль proba.py с намеренными ошибками типов (format_title(40) и format_kopeks("1250")) — анализатор mypy обнаружил обе ошибки (Found 2 errors in 1 file, коды [arg-type]);
	• после исправления аргументов (format_title("Итог"), format_kopeks(125000)) проверка всего пакета mypy app прошла без замечаний (Success: no issues found in 15 source files).
2. Практика: расстановка аннотаций в проекте без типов (otchet-kafe-bez-tipov, глава 4.5):
	• при первичном запуске mypy app на проекте без аннотаций обнаружено 17 ошибок [no-untyped-def] в 10 файлах из 15;
	• во все функции, методы и параметры модулей app/ и main.py добавлены аннотации типов и возвращаемых значений;
	• итоговая проверка mypy app подтвердила отсутствие ошибок типов (Success: no issues found in 15 source files), а модульные тесты python -m pytest -q успешно пройдены (12 passed in 0.04s).

Состав файлов в папке

• README.md — описание выполненной работы, настроек и результатов проверок;
• screens/01-pair1-errors.png — обнаружение ошибок несовместимых типов в proba.py (Found 2 errors);
• screens/02-pair1-success.png — чистая проверка mypy app (Success: no issues found in 15 source files);
• screens/03-pair1-untyped.png — первичная диагностика проекта без типов (Found 17 errors in 10 files);
• screens/04-pair1-pract45-done.png — прохождение модульных тестов (12 passed) и проверки типов после расстановки аннотаций.

Скриншоты работы
1)https://github.com/Edgar777730/winter-practice-2026-template/blob/main/work/day-08/pair-01/01-pair1-errors.png
2)https://github.com/Edgar777730/winter-practice-2026-template/blob/main/work/day-08/pair-01/02-pair1-success.png
3)https://github.com/Edgar777730/winter-practice-2026-template/blob/main/work/day-08/pair-01/03-pair1-untyped.png
4)https://github.com/Edgar777730/winter-practice-2026-template/blob/main/work/day-08/pair-01/04-pair1-pract45-done.png

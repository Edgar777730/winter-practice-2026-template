День 08 · Пара 02 — Докстринги в формате Google и doctest (PEP 257 · help · Pylance)


Цель работы

Освоить пять видов документации кода в Python, правила оформления однострочных и многострочных строк документации по стандарту PEP 257 в принятом в курсе формате Google (Args:, Returns:, Raises:, Examples:), проверку докстрингов через встроенную справку help(), подсказки VS Code (Pylance) и запуск исполняемых примеров через модуль doctest.

Выполненные шаги

1. Документирование модуля app/utils/formatter.py в формате Google (главы 4.6–4.8):
	• первой строкой файла до кода добавлен докстринг модуля ("""Форматирование денежных сумм и заголовков отчёта.""");
	• для функций format_kopeks и format_title написаны многострочные докстринги с глаголом в третьем лице в первой строке и разделами Args:, Returns:, а также разделом Examples: со строками интерактивного режима >>>.
2. Проверка через help(), doctest и подсказки редактора VS Code:
	• при вызове python -c "import app.utils.formatter as f; help(f)" Python сформировал справку по модулю с разделами NAME и FUNCTIONS, включив описания и разделы обеих функций;
	• запущена проверка примеров из докстринга командой python -m doctest app/utils/formatter.py -v — оба примера (format_kopeks(125000) и format_kopeks(0)) совпали с ожидаемым выводом (2 passed and 0 failed);
	• в файле main.py проверена всплывающая подсказка VS Code при наведении на вызов format_kopeks: редактор отобразил подпись с аннотациями и отформатированные заголовки Args, Returns и Examples.

Состав файлов в папке

• README.md — описание выполненной работы, сравнение форматов и результаты проверок;
• screens/01-pair2-doctest-help.png — докстринги в formatter.py и вывод встроенной справки help();
• screens/02-pair2-hover.png — всплывающая подсказка Pylance с разделами Args, Returns и Examples в main.py.

Скриншоты работы

https://github.com/Edgar777730/winter-practice-2026-template/blob/main/work/day-08/pair-03/01-pair3-ruff-before.png
https://github.com/Edgar777730/winter-practice-2026-template/blob/main/work/day-08/pair-03/02-pair3-ruff-passed.png

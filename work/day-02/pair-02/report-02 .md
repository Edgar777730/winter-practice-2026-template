# День 2 · Как проверить реестр заявок · Пара 2 · 3 курс РПО

## Какие действия вы выполнили и на каких данных?

1. Создал Google Таблицу «GA4 Analytics Lab — Leads» с листом leads и заголовками A1:I1 (request_id, created_at, name, email, direction, utm_source, utm_medium, utm_campaign, status), настроил приёмник на Google Apps Script (Code.gs) и опубликовал его как веб-приложение.
2. Обновил форму обратной связи (#lead-form) на опубликованном сайте (https://ga4-analytics-lab-edgar777730-eerp1.vercel.app/contacts.html?utm_source=telegram&utm_medium=social&utm_campaign=winter_post) и выполнил две тестовые отправки:
   - Попытка 1: Имя «Анна Смирнова», Email «anna.smirnova@example.com», направление «Frontend».
   - Попытка 2: Имя «Иван Петров», Email «ivan.petrov@example.com», направление «Data».
3. Выполнил очистку и нормализацию учебного реестра заявок из файлов leads_dirty.csv (5 строк) и обновлённого leads_dirty_v2.csv (8 строк): убрал лишние пробелы, разделил source_medium на utm_source и utm_medium, привёл сокращение TG к telegram, унифицировал регистр кампаний и статусов и экспортировал итоговый файл leads_clean.csv.

## Какие записи появились и в каких строках ошибочные даты?

1. В листе leads Google Таблицы появились 2 тестовые записи (строки 2 и 3):
   - Строка 2: REQ-363A0359-A4FA-475D-B4C0-E99ADF6B836A, Анна Смирнова, anna.smirnova@example.com, направление frontend, utm_source = telegram, utm_medium = social, utm_campaign = winter_post, status = new.
   - Строка 3: REQ-73D70B59-91C4-409C-89C4-BA3D0D6C6B43, Иван Петров, ivan.petrov@example.com, направление data, utm_source = telegram, utm_medium = social, utm_campaign = winter_post, status = new.
2. После импорта и обновления реестра leads_dirty_v2.csv в итоговой таблице leads_clean.csv сформировано 8 записей (REQ-001 — REQ-008). Ошибочные даты (wrong_date) обнаружены в двух записях — в строке 4 (идентификатор REQ-003, Петр) и в строке 9 (идентификатор REQ-008, Ирина); для них проставлен флаг проверки review_date.

## Что подтверждают ваши файлы и что осталось проверить?

Подготовленные файлы report-02.md, leads_clean.csv (8 нормализованных записей) и обезличенный скриншот 01-leads-sheet.png (две тестовые записи в листе leads) подтверждают корректную сквозную передачу данных из веб-формы с UTM-метками в Google Sheets с серверной валидацией полей и автоматическую очистку сырого реестра заявок. Осталось проверить ежедневную синхронизацию сводки по очищенным заявкам с отчётами Google Analytics 4 по идентификаторам кампаний (winter_post, lesson07, lesson08).
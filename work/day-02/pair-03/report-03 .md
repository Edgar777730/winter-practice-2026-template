# День 2 · От комментария до заявки · Пара 3 · 3 курс РПО

## Какой пост вы подготовили, что запускает правило и какие ответы вы получили?

1. Подготовлен макет поста для Instagram (backend-guide.png) с предложением получить чек-лист по backend-разработке и призывом написать кодовое слово «ГАЙД» в комментарии.
2. Схема воронки и ожидаемых ответов ManyChat (выполнено по сценарию «Без доступа», публикация и живая доставка через Instagram/ManyChat не проверялись):
   - Триггер правила: комментарий под постом со словом «ГАЙД» (без учёта регистра).
   - Публичный ответ в комментарии: «Отправили чек-лист в Direct! Проверьте входящие сообщения.»
   - Личное сообщение в Direct: «Привет! Вот обещанный чек-лист по backend-разработке и форма для консультации» с кнопкой «Открыть гайд →», ведущей на https://ga4-analytics-lab-edgar777730-eerp1.vercel.app/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01.
3. Проверку перехода по размеченной ссылке выполнил вручную в браузере на опубликованном сайте (guide.html -> contacts.html).

## Какие метки дошли до формы и какие попали в реестр?

1. Проход 1 (все 4 UTM-метки):
   - На странице материала (guide.html): utm_source = instagram, utm_medium = social, utm_campaign = backend_guide, utm_content = reel01.
   - На странице формы (contacts.html): скрипт guide.js перенёс все 4 метки в адресную строку (utm_source = instagram, utm_medium = social, utm_campaign = backend_guide, utm_content = reel01).
   - В реестре Google Sheets (лист leads, строка 4, заявка «Тест 2», направление backend): записались utm_source = instagram, utm_medium = social, utm_campaign = backend_guide; поле utm_content в схеме таблицы отсутствует, поэтому не записывается.
2. Проход 2 (проверка без метки кампании):
   - На guide.html и contacts.html: utm_source = instagram, utm_medium = social, utm_content = reel01 (utm_campaign отсутствует).
   - В реестре Google Sheets (лист leads, строка 5, заявка «Тест 3», направление backend): приёмник автоматически подставил utm_campaign = not_set.

## Что подтверждают ваши файлы и что осталось проверить?

Скачанный отчёт report-03.md, макет поста backend-guide.png и три обезличенных скриншота (01-guide-utm.png с 4 UTM-метками на странице материала, 02-contacts-utm.png с перенесёнными метками на форме и 03-leads-backend-guide.png с записями backend_guide и not_set в листе leads) подтверждают корректный сквозной перенос UTM-меток со страницы материала до формы и в реестр Google Sheets. Осталось при появлении доступа к рабочему аккаунту Instagram и ManyChat протестировать живое срабатывание триггера по комментарию «ГАЙД» и отправку кнопки в Direct.
# Зимняя академия · 3 курс · День 01 · Пара 04

**Результат проверки**  
Подтверждено в Realtime

**Репозиторий сайта на GitHub**  
https://github.com/Edgar777730/ga4-analytics-lab-edgar777730

**Production URL**  
https://ga4-analytics-lab-edgar777730-eerp1.vercel.app

**Ссылка Telegram с метками**  
https://ga4-analytics-lab-edgar777730-eerp1.vercel.app/?utm_source=telegram&utm_medium=social&utm_campaign=winter_post

**Ссылка VK с метками**  
https://ga4-analytics-lab-edgar777730-eerp1.vercel.app/?utm_source=vk&utm_medium=social&utm_campaign=winter_post

**Проверка трёх файлов и ID**  
В index.html, about.html и contacts.html сразу после <head> установлен тег gtag.js с Measurement ID G-XKLLBL8PW3.

**Что увидели в Realtime? Какие подтверждения отсутствуют?**  
В отчёте Realtime отобразился 1 активный пользователь, зафиксированы события page_view и просмотры всех трёх страниц: Home — GA4 Lab, About — GA4 Lab и Contacts — GA4 Lab. В карточке источника трафика в Realtime (Источник, связанный с первым взаимодействием) данные по UTM-меткам ещё не успели обновиться, так как стандартные отчёты по каналам и кампаниям формируются с задержкой (до 24–48 часов), при этом в запросах collect во вкладке Network параметры utm_source=telegram, utm_medium=social и utm_campaign=winter_post передаются корректно.

**Что показала проверка? Если нашли ошибку, как изменился результат после исправления?**  
Проверка показала, что тег GA4 с идентификатором G-XKLLBL8PW3 установлен на всех трёх страницах опубликованного на Vercel сайта, сборка и маршрутизация работают без ошибок. Первоначально при вставке кода в HTML-файлы обрезалась часть URL скрипта gtag/js?id=G-XKLLBL8PW3, из-за чего счётчик не отправлял данные; после исправления ссылки в теге на полную во всех трёх файлах и повторной сборки на Vercel в Realtime появились активный пользователь, события page_view и просмотры всех трёх страниц.

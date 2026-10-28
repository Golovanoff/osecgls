OneScript External Check Gitlab Service

Сервис проверок (status checks) для Gitlab. Принимает запрос status check (или веб-хука с изменением запроса на слияние),  запускает проверки из app/checks, формирует ответ как результат status check и отправляет назад на Gitlab.

Для работы нужны библиотеки onescript, подключенные подмодулем в oscript_modules:
- autumn
- winow
- autumn-logos
- reflector
- configor
- 1connector
- gitlab
- 1bdd
и их зависимости. с осенью без зависимостей никак.

В checks лежат примеры (рабочие) проверок.

# Бэклог проекта StudyPulse

Задачи находятся в разделе Issues: https://github.com/et2314cea04/project/issues

Каждая задача связана с элементом [[WBS]], помечена лейблами (фаза, архитектура, релиз) и приоритизирована по методу MoSCoW.

## Лейблы
- **Архитектура:** `bot`, `db`, `scheduler`, `integration`
- **Фазы:** `analysis`, `design`, `implementation`, `testing`, `deployment`
- **Релизы:** `MVP`, `Release-1`, `Release-2`
- **Приоритеты (MoSCoW):** `must`, `should`, `could`, `wont`

## Задачи

| Задача | Элемент WBS | Релиз | Приоритет |
|---|---|---|---|
| Каркас бота: запуск, /start, /help | 1.1 | MVP | must |
| Схема БД и модели | 1.2.1 | MVP | must |
| Добавление дедлайна (/add) | 1.3.1 | MVP | must |
| Список дедлайнов (/deadlines) | 1.3.2 | MVP | must |
| Изменение, завершение и удаление дедлайна | 1.3.3 | MVP | should |
| Планировщик напоминаний | 1.4.1 | MVP | must |
| Настройки часового пояса и времени напоминаний | 1.4.2 | MVP | should |
| Тесты дедлайнов и напоминаний | 1.5.1 | MVP | should |
| Развёртывание бота | 1.6.1 | MVP | should |
| Ежедневное резервное копирование БД | 1.6.2 | MVP | should |
| Создание привычек | 2.1.1 | Release-1 | should |
| Отметки привычек и серии | 2.1.2 | Release-1 | should |
| Статистика (/stats) | 2.2.1 | Release-1 | should |
| Метрики для администратора | 3.1.1 | Release-2 | could |
| Экспорт дедлайнов в Google Calendar | 3.2.1 | Release-2 | wont |
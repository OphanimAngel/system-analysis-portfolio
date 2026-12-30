# Otium - стриминговый сервис (командный проект)

## Контекст и задача
Доработка API стримингового сервиса: фильтрация контента по эксклюзивности и сортировка по рейтингу кинокритиков.

## Моя роль
Системный аналитик в команде: описание изменений API, Use Case, контракты запросов/ответов, XSD-схемы.

## Что сделано
- Тикет на фильтрацию по `exclusive` (WebServer/FilmsServer/SeriesServer API)
- XSD-схемы `GetContentListRequest` / `GetContentListResponse` (исправление ошибок и дополнение)
- Тикет на сортировку по `criticsRating` с параметрами `sortBy` и `direction`

## Стек
REST/SOAP, XML/XSD, JSON, Swagger/OpenAPI, Postman

## Выводы
Изменения в API требуют согласования контрактов между несколькими сервисами (Web/Films/Series); схемы XSD и примеры JSON помогают разработчикам однозначно реализовать фильтрацию и сортировку.

## Как посмотреть / системные требования
- Документы тикетов и XSD — в Google Drive: <https://drive.google.com/drive/folders/12k8iXoZt9QAcGCWffw_dzk3BLD4TrNhD?usp=sharing>; XML-схемы можно проверить в любом XSD-валидаторе.

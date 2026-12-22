---
title: RequestEventResult — результат сборки HTTP-запроса
description: Класс Bitrix\Main\Web\Http\RequestEventResult хранит запрос, который HTTP-клиент отправит вместо исходного. Тип результата всегда SUCCESS.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\Http`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `RequestEventResult` возвращает обработчик события [OnHttpClientBuildRequest](../request-event/index.md). В объекте обработчик передает запрос, который [HttpClient](../../http-client/index.md) отправит вместо исходного.

Тип результата всегда `EventResult::SUCCESS`: конструктор задает его сам и параметр типа не принимает. Клиент берет запрос из каждого результата события по очереди, поэтому побеждает последний обработчик.

Как подписаться на событие и изменить запрос, описано в разделе [Настроить запросы через события](../../../../../advanced/http-client.md) статьи об HTTP-клиенте.

## Унаследованные методы {#inherited-methods}

Класс наследует [Bitrix\Main\EventResult](../../../event-result/index.md). Методы `getType`, `getResultType`, `getModuleId`, `getHandler` и `getParameters` работают как у родителя.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает результат с готовым запросом | |
| [getRequest](get-request.md) | Возвращает запрос для отправки | |

## Смотрите также

- [RequestEvent](../request-event/index.md)
- [HTTP-клиент](../../../../../advanced/http-client.md)
- [EventResult](../../../event-result/index.md)

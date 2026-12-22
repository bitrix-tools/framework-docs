---
title: RequestEvent — событие сборки HTTP-запроса
description: Класс Bitrix\Main\Web\Http\RequestEvent описывает событие OnHttpClientBuildRequest. HttpClient отправляет его перед каждым запросом и берет из результата готовый запрос.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\Http`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `RequestEvent` описывает событие `OnHttpClientBuildRequest` модуля `main`. [HttpClient](../../http-client/index.md) создает и отправляет его перед каждым запросом, когда включена опция `sendEvents`.

Обработчик события получает клиент и запрос и может изменить заголовки, метод или адрес. Готовый запрос обработчик возвращает объектом [RequestEventResult](../request-event-result/index.md).

Подписка на событие и пример обработчика описаны в разделе [Настроить запросы через события](../../../../../advanced/http-client.md) статьи об HTTP-клиенте.

Клиент читает запрос из каждого результата по очереди. Побеждает последний обработчик, который вернул результат с запросом.

{% note warning "" %}

Клиент вызывает у каждого результата метод `getRequest`. Если обработчик вернет обычный `Bitrix\Main\EventResult` или другое непустое значение, например `true`, вызов завершится ошибкой PHP. Возвращайте [RequestEventResult](../request-event-result/index.md), а если менять запрос не нужно — `null`.

{% endnote %}

## Унаследованные методы {#inherited-methods}

Класс наследует [Bitrix\Main\Event](../../../event/index.md). Методы события работают как у родителя: `send` отправляет событие обработчикам, `getModuleId` возвращает модуль, `getEventType` — тип события.

Метод `getResults` возвращает массив результатов обработчиков. У класса он объявлен комментарием `@method RequestEventResult[] getResults()`, поэтому в редакторе результат имеет тип [RequestEventResult](../request-event-result/index.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает событие с клиентом и запросом | |
| [getClient](get-client.md) | Возвращает HTTP-клиент | |
| [getRequest](get-request.md) | Возвращает запрос до обработчиков | |

## Смотрите также

- [HTTP-клиент](../../../../../advanced/http-client.md)
- [RequestEventResult](../request-event-result/index.md)
- [HttpClient](../../http-client/index.md)

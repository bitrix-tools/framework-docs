---
title: Grid\UI\GridResponse — ответ грида для компонента main.ui.grid
description: 'Класс Bitrix\Main\Grid\UI\GridResponse хранит сообщения и данные ответа грида и отправляет их клиенту в JSON.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\UI`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `GridResponse` — реализация интерфейса [GridResponse](../../grid-response/index.md) для компонента `main.ui.grid`. Действия грида возвращают объект `Result`, а фабрика [GridResponseFactory](../response/grid-response-factory/index.md) превращает его в ответ этого класса. Ошибки результата становятся сообщениями, данные — данными ответа.

Своими методами класс дополняет ответ вручную. Метод [addMessage](add-message.md) добавляет сообщение для пользователя, метод [setPayload](set-payload.md) задает данные. Метод [isSendable](is-sendable.md) проверяет, есть ли что отправить, а метод [send](send.md) отдает ответ клиенту в JSON и завершает скрипт.

Тип сообщения задают константой класса `Bitrix\Main\Grid\MessageType`. Своей страницы у него нет, значения констант — `MESSAGE`, `ERROR`, `WARNING`, `INFO` и `SUCCESS`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [addMessage](add-message.md) | Добавляет сообщение для пользователя | |
| [setPayload](set-payload.md) | Задает данные ответа | |
| [isSendable](is-sendable.md) | Проверяет, есть ли в ответе сообщения или данные | |
| [send](send.md) | Отправляет ответ клиенту в JSON и завершает скрипт | |

## Смотрите также

- [Bitrix\Main\Grid\GridResponse](../../grid-response/index.md) — интерфейс ответа грида
- [GridResponseFactory](../response/grid-response-factory/index.md)
- [Grid::processRequest](../../grid/process-request.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md#server-actions)

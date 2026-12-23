---
title: Добавить сообщение в ответ грида UI\GridResponse::addMessage
description: 'Метод Grid\UI\GridResponse::addMessage добавляет в ответ сообщение с заданным типом — ошибку, предупреждение или уведомление.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridResponse::addMessage` добавляет сообщение в ответ грида. Клиент `main.ui.grid` показывает сообщения пользователю после обработки действия. Метод интерфейсом [GridResponse](../../grid-response/index.md) не предусмотрен, он есть только в классе `UI\GridResponse`.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridResponse`:

```php
public function addMessage(string $message, string $type): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| message\* | `string` | Задает текст сообщения |
| type\* | `string` | Задает тип сообщения. Передайте константу класса `Bitrix\Main\Grid\MessageType`, например `MessageType::ERROR` или `MessageType::SUCCESS` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод сохраняет сообщение массивом из двух ключей — `TYPE` с типом и `TEXT` с текстом. Именно в таком виде сообщение попадает в JSON ответа.

Сообщения накапливаются. Каждый вызов добавляет новое сообщение в конец списка, порядок вызовов задает порядок сообщений в ответе.

Метод не проверяет тип и текст. Второй аргумент объявлен как строка, поэтому принять он может любую строку, а не только константу `MessageType`. Клиент различает сообщения по известным ему значениям типа.

## Примеры

**Пример.** Код добавляет в ответ два сообщения с разными типами и отправляет ответ. Метод [send](send.md) завершает скрипт, поэтому вызывайте его последним:

```php
<?php
use Bitrix\Main\Grid\MessageType;
use Bitrix\Main\Grid\UI\GridResponse;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new GridResponse();
$response->addMessage('Unit 5 is locked', MessageType::ERROR);
$response->addMessage('Unit 6 was saved', MessageType::SUCCESS);

$response->send();
```

Код выведет `{"messages":[{"TYPE":"ERROR","TEXT":"Unit 5 is locked"},{"TYPE":"SUCCESS","TEXT":"Unit 6 was saved"}]}`.

## Смотрите также

- [UI\GridResponse::isSendable](is-sendable.md)
- [UI\GridResponse::send](send.md)
- [GridResponseFactory::createFromResult](../response/grid-response-factory/create-from-result.md)

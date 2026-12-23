---
title: Задать данные ответа грида UI\GridResponse::setPayload
description: 'Метод Grid\UI\GridResponse::setPayload задает данные ответа грида — они уходят клиенту в ключе payload.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridResponse::setPayload` задает данные ответа грида. Клиент `main.ui.grid` получает их в ключе `payload` вместе с сообщениями. Метод интерфейсом [GridResponse](../../grid-response/index.md) не предусмотрен, он есть только в классе `UI\GridResponse`.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridResponse`:

```php
public function setPayload(mixed $payload): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| payload\* | `mixed` | Задает данные ответа в любом типе, который умеет закодировать класс `Bitrix\Main\Engine\Response\Json`. Чаще всего передают массив |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод заменяет данные, а не дополняет их. Каждый вызов записывает новое значение, предыдущее теряется.

Если данные пустые, ключа `payload` в ответе нет. Пустыми метод [send](send.md) считает значения, для которых функция `empty` возвращает `true`, например `null`, `0`, `""` и `[]`.

Метод сам данные не преобразует. Преобразование выполняет класс [Json](../../../engine/response/json/index.md), когда метод [send](send.md) отправляет ответ.

## Примеры

**Пример.** Код задает данные дважды и отправляет ответ. В JSON попадает только второе значение:

```php
<?php
use Bitrix\Main\Grid\UI\GridResponse;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new GridResponse();
$response->setPayload(['count' => 2]);
$response->setPayload(['count' => 7, 'saved' => [5, 6]]);

$response->send();
```

Код выведет `{"messages":[],"payload":{"count":7,"saved":[5,6]}}`.

## Смотрите также

- [UI\GridResponse::addMessage](add-message.md)
- [UI\GridResponse::send](send.md)
- [GridResponseFactory::createFromResult](../response/grid-response-factory/create-from-result.md)

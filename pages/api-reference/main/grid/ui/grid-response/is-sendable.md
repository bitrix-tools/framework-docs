---
title: Проверить, есть ли что отправить UI\GridResponse::isSendable
description: 'Метод Grid\UI\GridResponse::isSendable проверяет, есть ли в ответе сообщения или непустые данные.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridResponse::isSendable` проверяет, есть ли в ответе что отправить клиенту. Метод реализует требование интерфейса [GridResponse](../../grid-response/index.md) и повторяет поведение, описанное на странице [GridResponse::isSendable](../../grid-response/is-sendable.md). Метод [Grid::processRequest](../../grid/process-request.md) вызывает [send](send.md), только если метод вернул `true`.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridResponse`:

```php
public function isSendable(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если в ответе есть хотя бы одно сообщение или непустые данные. Если сообщений нет и данные пустые, метод возвращает `false`.

## Особенности

Метод проверяет данные функцией `empty`. Поэтому одни и те же значения дают разный результат в зависимости от сообщений.

- Ответ без сообщений и с данными `null`, `0`, `""`, `"0"` или `[]` метод считает пустым и возвращает `false`.
- Ответ без сообщений и с данными `['count' => 0]` метод считает непустым и возвращает `true`, массив с ключом не пустой.
- Одно сообщение делает ответ отправимым при любых данных, в том числе при пустых.

## Примеры

**Пример.** Код проверяет ответ с разными данными и с сообщением:

```php
<?php
use Bitrix\Main\Grid\MessageType;
use Bitrix\Main\Grid\UI\GridResponse;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new GridResponse();

var_dump($response->isSendable());

foreach ([0, '', '0', [], ['count' => 0]] as $payload)
{
    $response->setPayload($payload);

    var_dump($response->isSendable());
}

$response->setPayload(null);
$response->addMessage('Unit 5 was saved', MessageType::SUCCESS);

var_dump($response->isSendable());
```

Код выведет `bool(false)`, затем `bool(false)` четыре раза, затем `bool(true)` и в конце `bool(true)`.

## Смотрите также

- [UI\GridResponse::send](send.md)
- [GridResponse::isSendable](../../grid-response/is-sendable.md)
- [Grid::processRequest](../../grid/process-request.md)

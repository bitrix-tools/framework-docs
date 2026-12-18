---
title: Получить идентификатор письма Mail::getMessageId
description: Метод Mail::getMessageId возвращает идентификатор письма из параметра MESSAGE_ID. Если ключ не передан, метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::getMessageId` возвращает идентификатор письма, который конструктор взял из ключа `MESSAGE_ID`. Идентификатор нужен для служебных заголовков и для строки `MID` в теле письма.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function getMessageId()
```

## Возвращаемое значение

Метод возвращает строку из ключа `MESSAGE_ID`. Если ключ не передан, метод возвращает `null`.

## Особенности

При включенной опции `send_mid` идентификатор попадает в заголовок `X-MID`, а [setBody](set-body.md) дописывает в тело строку `MID #…`.

## Примеры

**Пример.** Код выводит идентификатор для письма без ключа и с ключом `MESSAGE_ID`:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
];

$mail = new Mail($params);
var_dump($mail->getMessageId());

$mail = new Mail($params + ['MESSAGE_ID' => 'demo-message-42']);
echo $mail->getMessageId() . PHP_EOL;
```

Код выведет:

```text
NULL
demo-message-42
```

## Смотрите также

- [__construct](construct.md)
- [getHeaders](get-headers.md)
- [setBody](set-body.md)

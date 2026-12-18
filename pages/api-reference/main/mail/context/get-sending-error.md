---
title: Получить ошибку отправки Context::getSendingError
description: Метод Context::getSendingError возвращает ошибку отправки или null, если ошибку не записали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getSendingError` возвращает ошибку отправки. Если ошибку не записали, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function getSendingError(): ?Error
```

## Возвращаемое значение

Метод возвращает объект `Error` или `null`. Значение берется из свойства `sendingError`, которое записывает [setSendingError](set-sending-error.md).

## Особенности

Метод [sendResult](../mail/send-result.md) класса `Mail` берет ошибку из контекста, когда отправка не удалась, и добавляет ее в результат. Если ошибки нет, результат получает стандартную ошибку `MAIL_SEND_FAILED`.

Модуль `mail` проверяет наличие метода перед вызовом, потому что контекст может прийти от другой версии ядра.

## Примеры

**Пример.** Код проверяет ошибку нового контекста, затем записывает ее:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context();
var_dump($context->getSendingError());

$context->setSendingError(new Error('Transport is not available', 'DEMO_TRANSPORT_ERROR'));

echo $context->getSendingError()->getMessage() . PHP_EOL;
```

Код выведет:

```text
NULL
Transport is not available
```

## Смотрите также

- [Context::setSendingError](set-sending-error.md)
- [Context](index.md)

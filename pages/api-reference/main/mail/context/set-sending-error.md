---
title: Записать ошибку отправки Context::setSendingError
description: Метод Context::setSendingError записывает ошибку отправки, которую Mail::sendResult возвращает вызывающему коду.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setSendingError` записывает ошибку отправки. Ошибку создают объектом `Error` с кодом и текстом.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function setSendingError(?Error $error): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| error | `Error`, `null` | Ошибка отправки. `null` очищает значение |

## Возвращаемое значение

Метод возвращает объект `Context`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод [sendResult](../mail/send-result.md) класса `Mail` сбрасывает ошибку перед отправкой и берет ее из контекста, если отправка не удалась. Поэтому ошибку в контексте записывает обработчик отправки, а не вызывающий код.

Функция `bxmail` проверяет ошибку сразу после события `OnBeforePhpMail` и возвращает `false`, если ошибка записана. Обработчик может так остановить отправку.

## Примеры

**Пример.** Код записывает ошибку и выводит ее код и текст:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())->setSendingError(
    new Error('Send is not allowed', 'DEMO_SEND_ERROR')
);
$error = $context->getSendingError();

echo $error->getCode() . PHP_EOL;
echo $error->getMessage() . PHP_EOL;
```

Код выведет:

```text
DEMO_SEND_ERROR
Send is not allowed
```

## Смотрите также

- [Context::getSendingError](get-sending-error.md)
- [Context::setSmtp](set-smtp.md)

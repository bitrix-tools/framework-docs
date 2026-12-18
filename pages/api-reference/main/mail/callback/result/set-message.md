---
title: Задать текст сообщения Result::setMessage
description: Метод Result::setMessage записывает текст сообщения сервиса отправки в результат доставки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setMessage` записывает текст сообщения, которое сервис отправки передал вместе со статусом. Текст бывает на английском и повторяет ответ почтового сервера.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function setMessage($message)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| message\* | `string` | Текст сообщения сервиса отправки |

## Возвращаемое значение

Метод возвращает объект `Result`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет текст как есть и не очищает его. Пустое значение записывается как пустая строка, а не как `null`.

## Примеры

**Пример.** Код задает текст сообщения и выводит его:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setMessage('Message accepted');

echo $result->getMessage() . PHP_EOL;
```

Код выведет:

```text
Message accepted
```

## Смотрите также

- [getMessage](get-message.md)
- [setDescription](set-description.md)

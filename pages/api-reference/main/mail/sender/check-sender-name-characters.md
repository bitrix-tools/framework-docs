---
title: Проверить имя отправителя Sender::checkSenderNameCharacters
description: Метод Sender::checkSenderNameCharacters проверяет имя отправителя на символы, которых не должно быть в поле From.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::checkSenderNameCharacters` проверяет имя отправителя на недопустимые символы. Его вызывают [add](add.md) и [updateSender](update-sender.md) перед сохранением имени.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
\Bitrix\Main\Result public static
\Bitrix\Main\Mail\Sender::checkSenderNameCharacters(
    string $name
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя отправителя |

## Возвращаемое значение

Метод возвращает объект `\Bitrix\Main\Result`. Ошибка в объекте означает, что имя содержит недопустимые символы.

## Особенности

Метод разрешает буквы любого алфавита, цифры, пробелы и символы `-`, `.`, `'`, `(`, `)`, `,`. Любой другой символ дает ошибку с текстом `MAIN_MAIL_SENDER_INVALID_NAME`.

Пустое имя метод считает допустимым, недопустимых символов в нем нет.

## Примеры

**Пример.** Метод принимает имя с пробелом и отклоняет имя со знаком доллара:

```php
<?php
use Bitrix\Main\Mail\Sender;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Sender::checkSenderNameCharacters('Demo Sender')->isSuccess());

$result = Sender::checkSenderNameCharacters('Demo $ Sender');
print_r($result->getErrorMessages());
```

Код выведет:

```text
bool(true)
Array
(
    [0] => Имя отправителя может содержать буквы любого алфавита, цифры, пробелы и символы , ' . - ( )
)
```

## Смотрите также

- [Sender::add](add.md)
- [Sender::updateSender](update-sender.md)

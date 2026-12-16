---
title: Получить исходную строку PhoneNumber::getRawNumber
description: Метод PhoneNumber::getRawNumber возвращает строку, которую получил метод Parser::parse, без изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::getRawNumber` возвращает строку с номером в том виде, в каком ее получил метод [Parser::parse](../parser/parse.md). Метод `parse` записывает строку и для невалидного номера.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function getRawNumber()
```

## Возвращаемое значение

Метод возвращает исходную строку. У объекта, созданного через `new`, до вызова [setRawNumber](set-raw-number.md) метод возвращает `null`.

## Примеры

**Пример.** Код выводит исходную строку для номера, который не удалось разобрать:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000 ext. 45', 'GB');

if (!$number->isValid())
{
    echo 'Check the number: ' . htmlspecialcharsbx($number->getRawNumber());
}
```

Код выведет `Check the number: +44 20 0000 0000 ext. 45`.

## Смотрите также

- [PhoneNumber::setRawNumber](set-raw-number.md)
- [PhoneNumber::isValid](is-valid.md)

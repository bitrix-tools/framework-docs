---
title: Получить национальный номер PhoneNumber::getNationalNumber
description: Метод PhoneNumber::getNationalNumber возвращает цифры номера без кода страны и национального префикса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::getNationalNumber` возвращает национальный номер — цифры без кода страны, национального префикса и добавочного номера.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function getNationalNumber()
```

## Возвращаемое значение

Для валидного номера метод возвращает строку из цифр, например `2000000000` для номеров `+44 20 0000 0000` и `020 0000 0000`.

Для невалидного номера метод может вернуть фрагмент исходной строки с пробелами, скобками и дефисами. Если разбор остановился до отделения добавочного номера, например на строке с буквами, метод возвращает `null`. Причины остановки разбора — на странице [Parser::parse](../parser/parse.md). Сначала проверьте номер методом [isValid](is-valid.md).

## Примеры

**Пример.** Код выводит национальный номер для двух записей одного номера:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['+44 20 0000 0000', '020 0000 0000'] as $rawNumber)
{
    echo $parser->parse($rawNumber, 'GB')->getNationalNumber() . PHP_EOL;
}
```

Код выведет:

```text
2000000000
2000000000
```

## Смотрите также

- [PhoneNumber::getCountryCode](get-country-code.md)
- [PhoneNumber::getNationalPrefix](get-national-prefix.md)
- [PhoneNumber::setNationalNumber](set-national-number.md)

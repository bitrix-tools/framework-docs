---
title: Проверить международный формат PhoneNumber::isInternational
description: Метод PhoneNumber::isInternational возвращает true, если исходная строка начиналась со знака + и кода страны или если номер без знака + метод Parser::parse разобрал как номер с кодом страны.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::isInternational` проверяет, записан ли номер в исходной строке в международном формате, то есть с кодом страны. Признак влияет на результат [PhoneNumber::format](format.md) без аргументов.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function isInternational()
```

## Возвращаемое значение

Метод возвращает `true`, если номер валиден и исходная строка:

- начиналась со знака `+` и кода страны,
- начиналась с кода страны из аргумента `defaultCountry` метода [Parser::parse](../parser/parse.md) без знака `+`, при этом все цифры номера не подходят под общий шаблон номеров страны, а цифры после кода страны подходят, например `442000000000` для `GB`.

В остальных случаях, в том числе для невалидного номера, метод возвращает `false`.

## Примеры

**Пример.** Код проверяет три записи одного номера:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['+44 20 0000 0000', '442000000000', '020 0000 0000'] as $rawNumber)
{
    $number = $parser->parse($rawNumber, 'GB');
    echo $rawNumber . ': ' . var_export($number->isInternational(), true) . PHP_EOL;
}
```

Код выведет:

```text
+44 20 0000 0000: true
442000000000: true
020 0000 0000: false
```

## Смотрите также

- [PhoneNumber::hasPlus](has-plus.md)
- [PhoneNumber::setInternational](set-international.md)

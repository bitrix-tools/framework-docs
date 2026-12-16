---
title: Получить страну номера PhoneNumber::getCountry
description: Метод PhoneNumber::getCountry возвращает двухбуквенный код страны, которую определил метод Parser::parse.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::getCountry` возвращает двухбуквенный код страны номера, например `GB` или `US`.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function getCountry()
```

## Возвращаемое значение

Метод возвращает двухбуквенный код страны:

- для номера со знаком `+` — страну по телефонному коду. Если один телефонный код принадлежит нескольким странам, например `1`, метод [Parser::parse](../parser/parse.md) выбирает страну по самому номеру,
- для номера без знака `+` — страну из аргумента `defaultCountry` метода `Parser::parse` или из [Parser::getDefaultCountry](../parser/get-default-country.md). Метод возвращает код в том регистре, в каком его передали, например `gb`.

Если номер не прошел проверку по общему шаблону номеров страны или разбор остановился раньше, метод возвращает `null`. Причины остановки разбора — на странице [Parser::parse](../parser/parse.md). Для невалидного номера страна может быть заполнена, поэтому сначала проверьте номер методом [isValid](is-valid.md).

## Примеры

**Пример.** Код разбирает британский номер и номер США с аргументом `GB` и выводит страну. Оба номера начинаются со знака `+`, поэтому метод `Parser::parse` определяет страну по телефонному коду, а не по аргументу:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['+44 20 0000 0000', '+1 202 555 0000'] as $rawNumber)
{
    echo $parser->parse($rawNumber, 'GB')->getCountry() . PHP_EOL;
}
```

Код выведет:

```text
GB
US
```

## Смотрите также

- [PhoneNumber::getCountryCode](get-country-code.md)
- [PhoneNumber::setCountry](set-country.md)

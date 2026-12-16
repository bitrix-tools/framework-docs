---
title: Записать исходную строку PhoneNumber::setRawNumber
description: Метод PhoneNumber::setRawNumber записывает исходную строку номера. Метод не разбирает номер заново.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setRawNumber` записывает исходную строку номера.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setRawNumber($rawNumber)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rawNumber\* | `string` | Задает исходную строку номера |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не разбирает новую строку и не меняет остальные свойства объекта. Чтобы получить объект для другой строки, вызовите `Parser::parse`.

Метод [format](format.md) без аргументов вернет новую исходную строку без изменений, если в ней другие цифры, чем в номере. Для невалидного номера исходную строку возвращает и вызов `format` с форматом.

## Примеры

**Пример.** Код заменяет исходную строку у разобранного номера. Национальный номер и результат в формате E.164 остаются прежними:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000', 'GB');
$number->setRawNumber('+44 20 0000 0001');

echo $number->getRawNumber() . PHP_EOL;
echo $number->format(Format::E164);
```

Код выведет:

```text
+44 20 0000 0001
+442000000000
```

## Смотрите также

- [PhoneNumber::getRawNumber](get-raw-number.md)
- [Parser::parse](../parser/parse.md)

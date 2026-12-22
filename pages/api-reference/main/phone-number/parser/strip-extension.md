---
title: Отделить добавочный номер Parser::stripExtension
description: 'Метод Parser::stripExtension отрезает от строки с номером добавочный номер после знака ; или # и возвращает разделитель и добавочный номер.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parser::stripExtension` отделяет добавочный номер от строки с телефонным номером. Разделителем метод считает первый знак `;` или `#` в строке.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\Parser`:

```php
public function stripExtension(&$phoneNumber)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| phoneNumber\* | `string` | Задает строку с номером. Метод принимает аргумент по ссылке и отрезает от него разделитель и все, что после него |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив из двух строк — разделитель и добавочный номер. Если в строке нет знаков `;` и `#`, обе строки пустые, а аргумент не меняется.

Метод не убирает пробелы вокруг разделителя.

## Примеры

**Пример.** Код отделяет добавочный номер `45` от строки и выводит три части:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$phoneNumber = '+44 20 0000 0000#45';
[$separator, $extension] = Parser::getInstance()->stripExtension($phoneNumber);

echo $phoneNumber . ' | ' . $separator . ' | ' . $extension;
```

Код выведет `+44 20 0000 0000 | # | 45`.

## Смотрите также

- [Parser::parse](parse.md)
- [PhoneNumber::getExtension](../phone-number/get-extension.md)
- [PhoneNumber::getExtensionSeparator](../phone-number/get-extension-separator.md)

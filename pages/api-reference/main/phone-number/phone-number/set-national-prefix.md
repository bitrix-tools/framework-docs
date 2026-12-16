---
title: Записать национальный префикс PhoneNumber::setNationalPrefix
description: Метод PhoneNumber::setNationalPrefix записывает национальный префикс, который метод Parser::parse отрезал от исходной строки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setNationalPrefix` записывает национальный префикс.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setNationalPrefix($nationalPrefix)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| nationalPrefix\* | `string` | Задает национальный префикс, например `0`. Пустая строка означает, что префикса нет |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не меняет национальный номер и исходную строку. Префикс влияет на результат [Formatter::formatOriginal](../formatter/format-original.md) для номера в национальном формате.

## Примеры

**Пример.** Код очищает национальный префикс и выводит его до и после:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('020 0000 0000', 'GB');
echo '"' . $number->getNationalPrefix() . '"' . PHP_EOL;

$number->setNationalPrefix('');
echo '"' . $number->getNationalPrefix() . '"';
```

Код выведет:

```text
"0"
""
```

## Смотрите также

- [PhoneNumber::getNationalPrefix](get-national-prefix.md)

---
title: Записать тип номера PhoneNumber::setNumberType
description: Метод PhoneNumber::setNumberType записывает тип номера. Метод не проверяет значение и не меняет признак валидности.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setNumberType` записывает тип номера.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setNumberType($numberType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numberType\* | `string` | Задает тип номера, например `mobile`. Значения — на странице [getNumberType](get-number-type.md#types) |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не проверяет, что номер подходит под тип, и не меняет признак валидности из [isValid](is-valid.md).

## Примеры

**Пример.** Код меняет тип разобранного номера и выводит старый и новый тип:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000', 'GB');
echo $number->getNumberType() . PHP_EOL;

$number->setNumberType('voip');
echo $number->getNumberType();
```

Код выведет:

```text
fixedLine
voip
```

## Смотрите также

- [PhoneNumber::getNumberType](get-number-type.md)

---
title: Записать признак международного формата PhoneNumber::setInternational
description: Метод PhoneNumber::setInternational записывает признак того, что номер в исходной строке записан с кодом страны.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setInternational` записывает признак того, что номер в исходной строке записан с кодом страны. Номер без знака `+` метод [Parser::parse](../parser/parse.md) считает записанным с кодом страны, только если все цифры номера не подходят под общий шаблон номеров страны, а цифры после кода страны подходят.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setInternational($international)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| international\* | `bool` | Задает признак международного формата. Значение `true` — номер в исходной строке записан с кодом страны |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не меняет признак знака `+` из [hasPlus](has-plus.md) и исходную строку. Признак международного формата влияет на результат [format](format.md) без аргументов. Если цифры результата не совпадают с цифрами исходной строки, метод `format` возвращает исходную строку.

## Примеры

**Пример.** Код снимает признак международного формата и выводит признак до и после:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000', 'GB');
echo var_export($number->isInternational(), true) . PHP_EOL;

$number->setInternational(false);
echo var_export($number->isInternational(), true);
```

Код выведет:

```text
true
false
```

## Смотрите также

- [PhoneNumber::isInternational](is-international.md)
- [PhoneNumber::setHasPlus](set-has-plus.md)

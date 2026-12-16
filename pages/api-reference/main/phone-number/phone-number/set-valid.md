---
title: Записать признак валидности PhoneNumber::setValid
description: Метод PhoneNumber::setValid записывает признак валидности номера. Метод не проверяет номер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setValid` записывает признак валидности номера.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setValid($valid)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| valid\* | `bool` | Задает признак валидности. Значение `true` — номер валиден |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не проверяет номер. По признаку методы [format](format.md), [Formatter::format](../formatter/format.md) и [Formatter::formatOriginal](../formatter/format-original.md) решают, форматировать номер или вернуть исходную строку.

## Примеры

**Пример.** Код снимает признак валидности у разобранного номера. После этого метод `format` возвращает исходную строку вместо формата E.164:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000', 'GB');
echo $number->format(Format::E164) . PHP_EOL;

$number->setValid(false);
echo $number->format(Format::E164);
```

Код выведет:

```text
+442000000000
+44 20 0000 0000
```

## Смотрите также

- [PhoneNumber::isValid](is-valid.md)
- [PhoneNumber::format](format.md)

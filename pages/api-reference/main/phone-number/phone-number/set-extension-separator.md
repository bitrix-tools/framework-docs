---
title: Записать разделитель добавочного номера PhoneNumber::setExtensionSeparator
description: Метод PhoneNumber::setExtensionSeparator записывает знак, который методы форматирования выводят перед добавочным номером.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setExtensionSeparator` записывает знак, который методы форматирования выводят перед добавочным номером.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setExtensionSeparator($extensionSeparator)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| extensionSeparator\* | `string` | Задает разделитель, например `#` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не проверяет значение. Методы [Formatter::format](../formatter/format.md) и [Formatter::formatOriginal](../formatter/format-original.md) выводят разделитель, затем пробел и добавочный номер, только если добавочный номер не пустой.

## Примеры

**Пример.** Код добавляет к разобранному номеру разделитель `#` и добавочный номер `46` и выводит номер в международном формате:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000', 'GB');
$number->setExtensionSeparator('#');
$number->setExtension('46');

echo $number->format(Format::INTERNATIONAL);
```

Код выведет `+44 20 0000 0000# 46`.

## Смотрите также

- [PhoneNumber::getExtensionSeparator](get-extension-separator.md)
- [PhoneNumber::setExtension](set-extension.md)

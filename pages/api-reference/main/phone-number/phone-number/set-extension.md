---
title: Записать добавочный номер PhoneNumber::setExtension
description: Метод PhoneNumber::setExtension записывает добавочный номер. Разделитель задает отдельный метод setExtensionSeparator.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setExtension` записывает добавочный номер.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setExtension($extension)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| extension\* | `string` | Задает добавочный номер, например `46`. Пустая строка означает, что добавочного номера нет |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не меняет разделитель. Если у номера не было добавочного номера, разделитель — пустая строка. Задайте его методом [setExtensionSeparator](set-extension-separator.md), иначе в результате форматирования добавочный номер окажется после пробела без разделителя.
- Метод не меняет исходную строку. Метод [format](format.md) без аргументов вернет исходную строку, потому что в ней нет нового добавочного номера. Чтобы вывести добавочный номер, передайте формат.

## Примеры

**Пример.** Код добавляет к разобранному номеру добавочный номер `46` и выводит номер без аргументов и в международном формате:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000', 'GB');
$number->setExtensionSeparator('#');
$number->setExtension('46');

echo $number->format() . PHP_EOL;
echo $number->format(Format::INTERNATIONAL);
```

Код выведет:

```text
+44 20 0000 0000
+44 20 0000 0000# 46
```

## Смотрите также

- [PhoneNumber::getExtension](get-extension.md)
- [PhoneNumber::setExtensionSeparator](set-extension-separator.md)

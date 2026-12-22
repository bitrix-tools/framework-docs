---
title: Получить разделитель добавочного номера PhoneNumber::getExtensionSeparator
description: 'Метод PhoneNumber::getExtensionSeparator возвращает знак ; или #, который отделял добавочный номер в исходной строке.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::getExtensionSeparator` возвращает знак, который отделял добавочный номер в исходной строке, — `;` или `#`. Методы форматирования выводят этот знак перед добавочным номером.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function getExtensionSeparator()
```

## Возвращаемое значение

Метод возвращает строку `;` или `#`. Если разделителя в строке нет, метод возвращает пустую строку. Если строка заканчивается разделителем, метод возвращает разделитель и при пустом добавочном номере.

Если разбор остановился до отделения добавочного номера, например на строке с буквами, метод возвращает `null`. Причины остановки разбора — на странице [Parser::parse](../parser/parse.md).

## Примеры

**Пример.** Код выводит разделитель для двух записей добавочного номера:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['+44 20 0000 0000#45', '+44 20 0000 0000;45'] as $rawNumber)
{
    echo $parser->parse($rawNumber, 'GB')->getExtensionSeparator() . PHP_EOL;
}
```

Код выведет:

```text
#
;
```

## Смотрите также

- [PhoneNumber::getExtension](get-extension.md)
- [PhoneNumber::setExtensionSeparator](set-extension-separator.md)

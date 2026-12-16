---
title: Проверить наличие добавочного номера PhoneNumber::hasExtension
description: Метод PhoneNumber::hasExtension возвращает true, если у номера есть добавочный номер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::hasExtension` проверяет, есть ли у номера добавочный номер. Метод [Parser::parse](../parser/parse.md) находит добавочный номер после знака `;` или `#`.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function hasExtension()
```

## Возвращаемое значение

Метод возвращает `true`, если добавочный номер из [getExtension](get-extension.md) не пустой, и `false` в остальных случаях.

## Примеры

**Пример.** Код выводит добавочный номер, если он есть:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['+44 20 0000 0000#45', '+44 20 0000 0000'] as $rawNumber)
{
    $number = $parser->parse($rawNumber, 'GB');
    echo $number->hasExtension() ? 'ext. ' . $number->getExtension() : 'no extension';
    echo PHP_EOL;
}
```

Код выведет:

```text
ext. 45
no extension
```

## Смотрите также

- [PhoneNumber::getExtension](get-extension.md)
- [PhoneNumber::getExtensionSeparator](get-extension-separator.md)

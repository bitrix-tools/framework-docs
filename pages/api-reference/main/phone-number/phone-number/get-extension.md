---
title: Получить добавочный номер PhoneNumber::getExtension
description: 'Метод PhoneNumber::getExtension возвращает добавочный номер — часть строки после знака ; или #.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::getExtension` возвращает добавочный номер. Метод [Parser::parse](../parser/parse.md) берет его из части строки после первого знака `;` или `#`.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function getExtension()
```

## Возвращаемое значение

Метод возвращает строку с добавочным номером, например `45`. Если добавочного номера нет, метод возвращает пустую строку.

## Примеры

**Пример.** Код выводит добавочный номер и разделитель:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000;45', 'GB');

echo $number->getExtensionSeparator() . ' ' . $number->getExtension();
```

Код выведет `; 45`.

## Смотрите также

- [PhoneNumber::hasExtension](has-extension.md)
- [PhoneNumber::setExtension](set-extension.md)
- [Parser::stripExtension](../parser/strip-extension.md)

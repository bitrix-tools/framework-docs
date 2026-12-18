---
title: Получить перевод строки методом Part::getEol
description: Метод Part::getEol возвращает перевод строки, который часть использует в заголовках и в теле.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::getEol` возвращает перевод строки части. Это значение часть ставит в конце каждого заголовка и использует при сборке тела.

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function getEol()
```

## Возвращаемое значение

Метод возвращает строку с переводом строки. Конструктор записывает в нее значение `Mail::getMailEol`, а метод [setEol](set-eol.md) может заменить его.

## Примеры

**Пример.** Код выводит перевод строки в шестнадцатеричном виде:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = new Part();

var_dump(bin2hex($part->getEol()));
```

На PHP 8 и выше код выведет `string(4) "0d0a"`, то есть символы `\r\n`.

## Смотрите также

- [setEol](set-eol.md)
- [__construct](construct.md)
- [Mail::getMailEol](../mail/get-mail-eol.md)

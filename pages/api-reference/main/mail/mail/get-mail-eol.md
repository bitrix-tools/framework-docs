---
title: Получить перевод строки методом Mail::getMailEol
description: Метод Mail::getMailEol возвращает символ перевода строки для письма. На PHP 8 и выше метод всегда возвращает \r\n.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::getMailEol` возвращает символ перевода строки, который письмо использует в заголовках и в MIME-разделителях.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public static function getMailEol()
```

## Возвращаемое значение

На PHP 8 и выше метод всегда возвращает `\r\n`. На более старых версиях PHP метод возвращает `\r\n` в Windows, `\n` в Unix и `\r` в macOS.

## Особенности

Метод запоминает результат в статической переменной и при повторных вызовах возвращает его без новых проверок.

## Примеры

**Пример.** Код выводит символ перевода строки в шестнадцатеричном виде:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(bin2hex(Mail::getMailEol()));
```

Код выведет `string(4) "0d0a"`, то есть символы `\r\n`.

## Смотрите также

- [getHeaders](get-headers.md)
- [getBody](get-body.md)
- [Mail](index.md)

---
title: Кодировать заголовок методом Mail::encodeMimeString
description: Метод Mail::encodeMimeString кодирует строку заголовка в MIME-формат. Строки из ASCII он возвращает без изменений, длинные строки делит на части.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::encodeMimeString` кодирует строку заголовка в MIME-формат. Он кодирует в base64 и делит длинные строки на части, чтобы каждая часть оставалась в пределах допустимой длины строки заголовка. Метод вызывается из [getHeaders](get-headers.md) при включенной опции `convert_mail_header`.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public static function encodeMimeString($text, $charset)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text\* | `string` | Строка заголовка |
| charset\* | `string` | Кодировка строки, например `UTF-8` |

## Возвращаемое значение

Метод возвращает исходную строку, если в ней нет байтов вне ASCII. Иначе метод возвращает одну или несколько частей вида `=?charset?B?…?=`, разделенных переводом строки и знаком табуляции.

## Особенности

Метод делит строку на части по 40 символов в исходной кодировке. Каждую часть он кодирует в base64 через `mb_substr`, поэтому многобайтовые символы не разрезаются.

## Примеры

**Пример.** Код кодирует строку из ASCII и строку с кириллицей:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Mail::encodeMimeString('order-42', 'UTF-8') . PHP_EOL;
echo Mail::encodeMimeString('Заказ №42', 'UTF-8') . PHP_EOL;
```

Код выведет:

```text
order-42
=?UTF-8?B?0JfQsNC60LDQtyDihJY0Mg==?=
```

## Смотрите также

- [is8Bit](is-8-bit.md)
- [encodeSubject](encode-subject.md)
- [getHeaders](get-headers.md)

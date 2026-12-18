---
title: Кодировать начало заголовка методом Mail::encodeHeaderFrom
description: Метод Mail::encodeHeaderFrom кодирует в MIME-формат начало строки до последнего символа вне ASCII. Строку без таких символов он возвращает без изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::encodeHeaderFrom` кодирует начало строки заголовка в MIME-формат. Он ищет с конца строки последний символ вне ASCII и кодирует в base64 все символы от начала строки до этого символа включительно, а остаток оставляет как есть. Метод вызывается из [getHeaders](get-headers.md) и [getTo](get-to.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public static function encodeHeaderFrom($text, $charset)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text\* | `string` | Строка заголовка с адресом, например `Магазин <shop@example.ru>` |
| charset\* | `string` | Кодировка строки, например `UTF-8` |

## Возвращаемое значение

Метод возвращает исходную строку, если в ней нет байтов вне ASCII. Иначе метод возвращает закодированное начало строки и незакодированный остаток.

## Особенности

Метод идет по строке с конца и останавливается на первом байте вне ASCII. Кодируется весь отрезок от начала строки до этого байта включительно. Для строки `Имя <адрес>` в base64 попадает имя, а адрес и угловые скобки остаются открытым текстом. Если символ вне ASCII есть в самом адресе, в base64 попадет и часть адреса вместе с собакой и началом домена.

## Примеры

**Пример.** Код кодирует заголовок с именем, строку с одним адресом и заголовок с кириллическим доменом:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Mail::encodeHeaderFrom('Магазин <shop@example.ru>', 'UTF-8') . PHP_EOL;
echo Mail::encodeHeaderFrom('shop@example.ru', 'UTF-8') . PHP_EOL;
echo Mail::encodeHeaderFrom('Магазин <info@почта.example.ru>', 'UTF-8') . PHP_EOL;
```

Код выведет:

```text
=?UTF-8?B?0JzQsNCz0LDQt9C40L0=?= <shop@example.ru>
shop@example.ru
=?UTF-8?B?0JzQsNCz0LDQt9C40L0gPGluZm9A0L/QvtGH0YLQsA==?=.example.ru>
```

В последней строке видно, что кодирование дошло до символов кириллического домена: часть адреса попала в base64, а домен `example.ru` остался открытым текстом.

## Смотрите также

- [encodeMimeString](encode-mime-string.md)
- [getTo](get-to.md)
- [getHeaders](get-headers.md)

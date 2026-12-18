---
title: Перевести домен в Punycode методом Mail::toPunycode
description: Метод Mail::toPunycode переводит домен в адресе электронной почты в Punycode. Адрес с именем он обрабатывает так же и сохраняет имя в угловых скобках.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::toPunycode` переводит домен в адресе электронной почты в Punycode. Это нужно, чтобы международный домен попал в заголовки письма в виде, который понимают почтовые серверы. Метод вызывается из [getTo](get-to.md), а также из функции `check_email` в файле `main/tools.php` при проверке домена адреса.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public static function toPunycode($to)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| to\* | `string` | Адрес электронной почты. Допускается адрес с именем в угловых скобках |

## Возвращаемое значение

Метод возвращает адрес с доменом в Punycode или исходную строку, если преобразование вернуло ошибки.

## Особенности

Адрес с именем метод берет из угловых скобок, а имя возвращает на место после преобразования. Домен переводит метод `ToASCII` класса `\CBXPunycode` из классического API.

## Примеры

**Пример.** Код переводит домен в адресе и в адресе с именем:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Mail::toPunycode('info@почта.example.ru') . PHP_EOL;
echo Mail::toPunycode('Магазин <info@почта.example.ru>') . PHP_EOL;
```

Код выведет:

```text
info@xn--80a1acny.example.ru
Магазин <info@xn--80a1acny.example.ru>
```

## Смотрите также

- [getTo](get-to.md)
- [setTo](set-to.md)
- [Mail](index.md)

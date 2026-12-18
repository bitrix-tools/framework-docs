---
title: Собрать тело с кодированием методом Part::toStringBody
description: Метод Part::toStringBody кодирует тело по заголовку Content-Transfer-Encoding, разбивает строки и добавляет переводы строки в конце.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::toStringBody` собирает тело части для письма. Кодирование метод выбирает по заголовку `Content-Transfer-Encoding`, а в конце добавляет переводы строки.

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function toStringBody()
```

## Возвращаемое значение

Метод возвращает строку с телом части и переводами строки в конце. Для значений `base64` и `quoted-printable` в конце стоят два перевода строки, для остальных значений — три.

## Особенности

Заголовок `Content-Transfer-Encoding` метод читает через [getHeader](get-header.md), поэтому имя заголовка указывают в том же регистре.

Для значения `base64` метод кодирует тело через `base64_encode` и разбивает результат на строки по 76 символов. Завершающий перевод строки из `chunk_split` метод обрезает вызовом `rtrim`, а затем добавляет два перевода строки.

Для значения `quoted-printable` метод кодирует тело через `quoted_printable_encode`. Если перевод строки части отличается от `\r\n`, мягкие переносы `=\r\n` метод заменяет на `=` и перевод строки части.

Для остальных значений заголовка метод разбивает тело на куски не длиннее 990 байт. Длина считается в байтах, поэтому строка кириллицы в UTF-8 разбивается по 495 символов. Границей куска служит пробельный символ или конец строки, а сам разделитель метод заменяет переводом строки. Пробел в месте переноса в результат не попадает, а перевод строки после последнего куска добавляется к двум переводам строки в конце.

Перевод строки метод берет из [getEol](get-eol.md), поэтому значение из [setEol](set-eol.md) меняет и переводы строки в теле.

## Примеры

В выводе переводы строки невидимы, поэтому пример печатает результат через `json_encode`. Символы `\r\n` в выводе означают перевод строки, а последние два из них метод добавил в конце тела.

**Пример.** Код собирает тело с кодировкой `base64` и `quoted-printable`:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$base64 = (new Part())
    ->addHeader('Content-Type', 'text/plain; charset=UTF-8')
    ->addHeader('Content-Transfer-Encoding', 'base64')
    ->setBody('Заказ №42 принят');

$quotedPrintable = (new Part())
    ->addHeader('Content-Type', 'text/plain; charset=UTF-8')
    ->addHeader('Content-Transfer-Encoding', 'quoted-printable')
    ->setBody('Заказ №42 принят');

echo json_encode($base64->toStringBody(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
echo json_encode($quotedPrintable->toStringBody(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
"0JfQsNC60LDQtyDihJY0MiDQv9GA0LjQvdGP0YI=\r\n\r\n"
"=D0=97=D0=B0=D0=BA=D0=B0=D0=B7 =E2=84=9642 =D0=BF=D1=80=D0=B8=D0=BD=D1=\r\n=8F=D1=82\r\n\r\n"
```

Вторая строка показывает мягкий перенос `=\r\n` внутри значения `quoted-printable`.

## Смотрите также

- [toString](to-string.md)
- [setBody](set-body.md)
- [getEol](get-eol.md)

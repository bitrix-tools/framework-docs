---
title: Собрать тело письма Mail::setBody
description: Метод Mail::setBody собирает тело письма из текста или HTML. Он готовит MIME-части, текстовую версию, связанные картинки и вложения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::setBody` собирает тело письма из текста или HTML. Конструктор вызывает его с ключом `BODY`. Для HTML-письма метод дополняет адреса картинок и ссылок, добавляет пиксель отслеживания прочтения и собирает MIME-структуру.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function setBody($bodyPart)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| bodyPart\* | `string` | Текст или HTML-код письма |

## Возвращаемое значение

Метод ничего не возвращает. Собранное тело возвращает [getBody](get-body.md).

## Особенности

При значении `CONTENT_TYPE` равном `html` метод вызывает [replaceImages](replace-images.md), [replaceHrefs](replace-hrefs.md) и добавляет пиксель отслеживания прочтения. Текстовую версию для HTML-письма метод получает из [Converter::htmlToText](../converter/html-to-text.md).

Из частей метод собирает три вида MIME-структуры.

- При включенной опции `mail_gen_text_version` текстовая и HTML-части объединяются в `multipart/alternative`.
- При включенной опции `attach_images` картинки из тела становятся связанными частями `multipart/related`.
- В остальных случаях HTML-часть добавляется в основное тело напрямую.

Способ кодирования частей задают опции `mail_encode_base64` и `mail_encode_quoted_printable`. Если обе выключены, части кодируются в `8bit`.

Метод вызывает [setAttachment](set-attachment.md), поэтому вложения попадают в тело сразу при создании объекта. Переводы строк в собранном теле метод заменяет на `\n`, а при включенной опции `CONVERT_UNIX_NEWLINE_2_WINDOWS` — на `\r\n`.

## Примеры

**Пример.** Код собирает HTML-письмо и проверяет части тела и заголовков:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mail = new Mail([
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => '<p>Ваш заказ <b>№42</b> принят</p>',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'html',
]);

$body = $mail->getBody();

var_dump(str_contains($body, 'text/plain'));
var_dump(str_contains($body, 'text/html'));
var_dump(str_contains($body, '---------alt'));
var_dump(str_contains($body, 'Ваш заказ №42 принят'));
var_dump(str_contains($mail->getHeaders(), 'multipart/alternative'));
```

Код выведет:

```text
bool(true)
bool(true)
bool(true)
bool(true)
bool(true)
```

Последняя проверка показывает, что тип `multipart/alternative` попадает в заголовки письма, а не в тело.

## Смотрите также

- [getBody](get-body.md)
- [setAttachment](set-attachment.md)
- [replaceImages](replace-images.md)
- [Converter::htmlToText](../converter/html-to-text.md)

---
title: Кодировать тему методом Mail::encodeSubject
description: Метод Mail::encodeSubject кодирует тему письма в MIME-формат. Он кодирует строку в base64 независимо от символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::encodeSubject` кодирует тему письма в MIME-формат. Он всегда собирает строку вида `=?charset?B?…?=` и не проверяет, есть ли в теме символы вне ASCII. Метод вызывается из [getSubject](get-subject.md), а также из [setAttachment](set-attachment.md) для имен файлов.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public static function encodeSubject($text, $charset)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text\* | `string` | Тема письма или имя файла |
| charset\* | `string` | Кодировка строки, например `UTF-8` |

## Возвращаемое значение

Метод возвращает закодированную строку. Строка из ASCII тоже кодируется.

## Примеры

**Пример.** Код кодирует тему письма:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Mail::encodeSubject('Заказ №42 принят', 'UTF-8') . PHP_EOL;
```

Код выведет:

```text
=?UTF-8?B?0JfQsNC60LDQtyDihJY0MiDQv9GA0LjQvdGP0YI=?=
```

## Смотрите также

- [getSubject](get-subject.md)
- [encodeMimeString](encode-mime-string.md)
- [setAttachment](set-attachment.md)

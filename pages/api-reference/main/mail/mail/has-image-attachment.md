---
title: Проверить картинки методом Mail::hasImageAttachment
description: Метод Mail::hasImageAttachment проверяет, есть ли среди вложений картинки. Параметр checkRelated ограничивает проверку только связанными картинками письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::hasImageAttachment` проверяет, есть ли среди вложений картинки. Картинкой считается вложение, у которого тип содержимого начинается с `image/`. Параметр `checkRelated` ограничивает проверку связанными частями письма.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function hasImageAttachment($checkRelated = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| checkRelated | `bool` | Проверять только вложения с ключом `RELATED`. По умолчанию — `false` |

## Возвращаемое значение

Метод возвращает `true`, если хотя бы одно вложение подходит под проверку. Метод возвращает `false`, если вложений нет или ни одно вложение не подошло.

## Особенности

При `checkRelated` равном `true` метод пропускает вложения без ключа `RELATED`. Связанные вложения нужны для картинок, которые показываются внутри письма. Метод [setBody](set-body.md) вызывает эту проверку, чтобы решить, собирать ли часть `multipart/related`.

## Примеры

**Пример.** Код проверяет письмо с картинкой, у которой нет ключа `RELATED`:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mail = new Mail([
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
    'ATTACHMENT' => [
        [
            'NAME' => 'order.txt',
            'CONTENT' => 'Состав заказа',
            'CONTENT_TYPE' => 'text/plain',
            'ID' => 'demo-order',
        ],
        [
            'NAME' => 'demo.png',
            'CONTENT' => '',
            'CONTENT_TYPE' => 'image/png',
            'ID' => 'demo-image',
        ],
    ],
]);

var_dump($mail->hasImageAttachment());
var_dump($mail->hasImageAttachment(true));
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [hasAttachment](has-attachment.md)
- [setAttachment](set-attachment.md)
- [setBody](set-body.md)

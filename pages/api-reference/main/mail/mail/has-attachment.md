---
title: Проверить вложения методом Mail::hasAttachment
description: Метод Mail::hasAttachment проверяет, есть ли у письма вложения. Он учитывает переданные вложения и картинки, которые метод заменил в теле письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::hasAttachment` проверяет, есть ли у письма вложения. Он смотрит на ключ `ATTACHMENT` и на картинки, которые [replaceImages](replace-images.md) перенес из тела письма во вложения.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function hasAttachment()
```

## Возвращаемое значение

Метод возвращает `true`, если список вложений не пуст или в теле письма нашлись картинки для вложения. В остальных случаях метод возвращает `false`.

## Примеры

**Пример.** Код проверяет письмо без вложений и письмо с вложением:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
];

$mail = new Mail($params);
var_dump($mail->hasAttachment());

$mail = new Mail($params + [
    'ATTACHMENT' => [
        [
            'NAME' => 'order.txt',
            'CONTENT' => 'Состав заказа',
            'CONTENT_TYPE' => 'text/plain',
            'ID' => 'demo-order',
        ],
    ],
]);
var_dump($mail->hasAttachment());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [hasImageAttachment](has-image-attachment.md)
- [setAttachment](set-attachment.md)
- [Mail](index.md)

---
title: Добавить вложения методом Mail::setAttachment
description: Метод Mail::setAttachment добавляет вложения в MIME-структуру письма. Он кодирует файлы в base64 и учитывает предельный размер из опции max_file_size.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::setAttachment` добавляет вложения в MIME-структуру письма. Каждое вложение он оформляет отдельной частью с именем файла и идентификатором. Метод вызывается из [setBody](set-body.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function setAttachment()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод перебирает вложения из ключа `ATTACHMENT` и картинки, которые [replaceImages](replace-images.md) нашел в теле письма. Содержимое берется из ключа `CONTENT`, а если его нет — из файла по ключу `PATH`.

Размер вложений метод сравнивает с опцией `max_file_size`. При превышении лимита вместо файла в письмо попадает текст `This is not the original file.`, а к имени файла добавляется расширение `.txt`. Сумму метод считает в длине после кодирования base64.

Часть получает заголовки `Content-Type` с именем файла, `Content-Disposition: attachment`, `Content-Transfer-Encoding: base64` и `Content-ID`. Если в письме уже есть часть `multipart/related` и вложение является связанной картинкой, метод добавляет ее туда, иначе — в основное тело.

Имя файла метод кодирует через [encodeSubject](encode-subject.md). Для вложения с ключом `METHOD` имя кодируется в кодировке вложения, а в часть добавляется ключ `METHOD`.

## Примеры

**Пример.** Код собирает письмо с вложением и проверяет части вложения в теле:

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
    ],
]);

$body = $mail->getBody();

var_dump(str_contains($body, 'Content-Disposition: attachment; filename="order.txt"'));
var_dump(str_contains($body, 'Content-Transfer-Encoding: base64'));
var_dump(str_contains($body, 'Content-ID: <demo-order>'));
```

Код выведет:

```text
bool(false)
bool(true)
bool(true)
```

Первая проверка возвращает `false`, потому что заголовки первой части письма уходят в [getHeaders](get-headers.md), а не в тело. Части вложения при этом попадают в тело целиком.

## Смотрите также

- [hasAttachment](has-attachment.md)
- [hasImageAttachment](has-image-attachment.md)
- [setBody](set-body.md)

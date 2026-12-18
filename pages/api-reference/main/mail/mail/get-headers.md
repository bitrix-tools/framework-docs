---
title: Получить заголовки методом Mail::getHeaders
description: Метод Mail::getHeaders собирает заголовки письма строкой. Он дописывает служебные заголовки, кодирует значения и применяет черный список к адресам.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::getHeaders` собирает заголовки письма строкой. Он дописывает служебные заголовки, кодирует значения и добавляет заголовки MIME-структуры. Строка уходит в функцию отправки четвертым аргументом.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function getHeaders()
```

## Возвращаемое значение

Метод возвращает строку. Каждый заголовок идет отдельной строкой с переводом строки из [getMailEol](get-mail-eol.md), в конце добавляются заголовки MIME-структуры.

## Особенности

Метод перебирает заголовки и убирает из значений переводы строк по краям. Заголовки с пустым значением после обрезки он удаляет.

Черный список метод применяет к заголовкам `To`, `Cc` и `Bcc`. Если все адреса заголовка есть в черном списке, заголовок удаляется. Проверка выполняется, когда ключ `USE_BLACKLIST` не выключен.

Служебные заголовки метод дописывает, если их нет.

- `Reply-To` получает адрес из заголовка `From` без имени.
- `X-Priority` получает значение `3 (Normal)`.
- `Date` получает текущую дату на момент вызова.
- `MIME-Version` получает значение `1.0`.

При включенной опции `convert_mail_header` метод кодирует значения. Заголовки `From`, `CC` и `Reply-To` кодирует [encodeHeaderFrom](encode-header-from.md), остальные — [encodeMimeString](encode-mime-string.md).

При включенном режиме MS SMTP метод оставляет в заголовках `From`, `To` и `Reply-To` только адрес без имени. При включенной опции `fill_to_mail` метод записывает в заголовок `To` значение из [getTo](get-to.md). Если задан идентификатор письма, метод добавляет заголовок `X-MID`.

## Примеры

**Пример.** Код собирает заголовки письма и выводит строку целиком:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mail = new Mail([
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'Магазин <shop@example.ru>'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
]);

echo $mail->getHeaders();
```

Например:

```text
From: =?UTF-8?B?0JzQsNCz0LDQt9C40L0=?= <shop@example.ru>
Reply-To: shop@example.ru
X-Priority: 3 (Normal)
Date: Fri, 18 Dec 2026 11:11:06 +0000
MIME-Version: 1.0
Content-Type: text/plain; charset=UTF-8
Content-Transfer-Encoding: 8bit
```

Значение заголовка `Date` меняется при каждом вызове.

## Смотрите также

- [setHeaders](set-headers.md)
- [getBody](get-body.md)
- [filterHeaderEmails](can-send.md)
- [getMailEol](get-mail-eol.md)

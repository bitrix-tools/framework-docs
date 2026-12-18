---
title: Задать заголовки методом Mail::setHeaders
description: Метод Mail::setHeaders сохраняет заголовки письма и возвращает объект для цепочки вызовов. Служебные заголовки и кодирование добавляет метод getHeaders.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::setHeaders` сохраняет заголовки письма. Массив заменяет заголовки целиком, а не дополняет их. Значения и служебные заголовки обрабатывает [getHeaders](get-headers.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function setHeaders(array $headers)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| headers\* | `array` | Заголовки письма. Ключ массива — имя заголовка, значение — текст заголовка |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Метод не проверяет значения и не добавляет служебные заголовки. Заголовки `Reply-To`, `X-Priority`, `Date` и `MIME-Version` дописывает [getHeaders](get-headers.md), он же кодирует значения при включенной опции `convert_mail_header`.

Конструктор передает в метод ключ `HEADER`, поэтому набор заголовков задается при создании объекта.

## Примеры

**Пример.** Код заменяет заголовки и проверяет результат:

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
]);

$result = $mail->setHeaders([
    'From' => 'Магазин <shop@example.ru>',
    'X-Demo' => 'order-42',
]);

var_dump($result === $mail);

$headers = $mail->getHeaders();

var_dump(str_contains($headers, 'X-Demo: order-42'));
var_dump(str_contains($headers, 'Reply-To: shop@example.ru'));
```

Код выведет:

```text
bool(true)
bool(true)
bool(true)
```

## Смотрите также

- [getHeaders](get-headers.md)
- [__construct](construct.md)
- [Mail](index.md)

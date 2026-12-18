---
title: Проверить отправку методом Mail::canSend
description: Метод Mail::canSend проверяет, можно ли отправить письмо. Он возвращает false без получателя и false, если все адреса получателя есть в черном списке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::canSend` проверяет, можно ли отправить письмо. Он смотрит на получателя и на черный список адресов. Метод вызывается из [sendResult](send-result.md) перед отправкой.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function canSend()
```

## Возвращаемое значение

Метод возвращает `true`, если письмо можно отправить.

Метод возвращает `false` в двух случаях. Первый — получатель пуст. Второй — ключ `USE_BLACKLIST` не выключен и все адреса получателя есть в черном списке `Internal\BlacklistTable`.

## Особенности

При включенном черном списке метод проверяет только заголовок `To`, то есть значение получателя. Заголовки `Cc` и `Bcc` проверяет [getHeaders](get-headers.md), который применяет к ним тот же фильтр.

Если черный список пуст, метод не обращается к таблице и возвращает `true` при непустом получателе.

Значение ключа `USE_BLACKLIST` задается в параметрах [конструктора](construct.md) и по умолчанию равно `true`.

## Примеры

**Пример.** Код проверяет письмо с получателем и письмо без получателя:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
];

$mail = new Mail(['TO' => 'demo@example.ru'] + $params);
var_dump($mail->canSend());

$mail = new Mail(['TO' => ''] + $params);
var_dump($mail->canSend());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [getHeaders](get-headers.md)
- [sendResult](send-result.md)
- [Mail](index.md)

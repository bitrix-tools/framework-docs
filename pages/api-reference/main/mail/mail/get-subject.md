---
title: Получить тему методом Mail::getSubject
description: Метод Mail::getSubject возвращает тему письма. При включенной опции convert_mail_header он кодирует тему в MIME-формат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::getSubject` возвращает тему письма в виде, готовом для отправки. При включенной опции `convert_mail_header` метод кодирует тему через [encodeSubject](encode-subject.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function getSubject()
```

## Возвращаемое значение

Метод возвращает тему из параметра `SUBJECT`. Если опция `convert_mail_header` включена, метод возвращает закодированную строку вида `=?UTF-8?B?…?=`.

## Примеры

**Пример.** Код выводит значение для отправки и раскодированную тему:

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

echo $mail->getSubject() . PHP_EOL;
echo base64_decode(explode('?B?', $mail->getSubject())[1] ?? '') . PHP_EOL;
```

Код выведет:

```text
=?UTF-8?B?0JfQsNC60LDQtyDihJY0MiDQv9GA0LjQvdGP0YI=?=
Заказ №42 принят
```

## Смотрите также

- [setSubject](set-subject.md)
- [encodeSubject](encode-subject.md)
- [Mail](index.md)

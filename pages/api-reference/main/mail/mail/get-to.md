---
title: Получить получателя методом Mail::getTo
description: Метод Mail::getTo возвращает получателя в виде для отправки. Он переводит домен в Punycode и кодирует имя, если это включено в настройках.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::getTo` возвращает получателя в виде, готовом для отправки. Домен в адресе метод переводит в Punycode через [toPunycode](to-punycode.md), а имя кодирует через [encodeHeaderFrom](encode-header-from.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function getTo()
```

## Возвращаемое значение

Метод возвращает строку с получателем. Порядок обработки такой.

1. Домен переводится в Punycode.
2. При включенной опции `convert_mail_header` кодируется часть адреса до домена.
3. При включенном режиме MS SMTP остается только адрес без имени.

## Примеры

**Пример.** Код выводит получателя с кириллическим доменом и получателя с именем:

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

$mail = new Mail(['TO' => 'info@почта.example.ru'] + $params);
echo $mail->getTo() . PHP_EOL;

$mail = new Mail(['TO' => 'Магазин <shop@example.ru>'] + $params);
echo $mail->getTo() . PHP_EOL;
```

Код выведет:

```text
info@xn--80a1acny.example.ru
=?UTF-8?B?0JzQsNCz0LDQt9C40L0=?= <shop@example.ru>
```

## Смотрите также

- [setTo](set-to.md)
- [toPunycode](to-punycode.md)
- [encodeHeaderFrom](encode-header-from.md)

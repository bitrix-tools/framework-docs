---
title: Получить тело письма методом Mail::getBody
description: Метод Mail::getBody возвращает собранное тело письма. Для письма из нескольких частей тело содержит MIME-разделители, для текстового письма — только текст.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::getBody` возвращает тело письма, которое собрал [setBody](set-body.md). Значение уходит в функцию отправки третьим аргументом.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function getBody()
```

## Возвращаемое значение

Метод возвращает строку. Если письмо состоит из одной части, строка содержит только текст или HTML без разделителей, а заголовок части попадает в [getHeaders](get-headers.md). Если частей несколько, строка содержит их с MIME-разделителями.

## Особенности

Разделитель частей метод строит из случайной строки, поэтому тело меняется от запуска к запуску. Сравнивайте не все тело, а отдельные части.

Переводы строк в теле зависят от опции `CONVERT_UNIX_NEWLINE_2_WINDOWS`, которую читает [initSettings](init-settings.md).

## Примеры

**Пример.** Код собирает HTML-письмо и проверяет части тела:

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
var_dump(str_contains($body, '---------'));
var_dump(str_contains($body, 'Ваш заказ №42 принят'));
```

Код выведет:

```text
bool(true)
bool(true)
bool(true)
bool(true)
```

## Смотрите также

- [setBody](set-body.md)
- [getHeaders](get-headers.md)
- [dump](dump.md)

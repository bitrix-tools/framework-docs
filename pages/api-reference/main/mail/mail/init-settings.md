---
title: Прочитать настройки Mail::initSettings
description: Метод Mail::initSettings читает опции модуля main, которые задают кодирование, отслеживание и дополнительные параметры письма. Конструктор вызывает метод при создании объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::initSettings` читает опции модуля `main` и константу `BX_MS_SMTP`. Он заполняет настройки объекта, которые затем используют [setBody](set-body.md), [getHeaders](get-headers.md) и [getTo](get-to.md). Метод вызывается из [конструктора](construct.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function initSettings()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод записывает в объект настройки, которые дальше меняют сборку письма.

- Константа `BX_MS_SMTP` со значением `true` включает режим MS SMTP.
- Опции `fill_to_mail`, `convert_mail_header` и `send_mid` задают заголовок `To`, кодирование заголовков и заголовок `X-MID`.
- Опции `mail_encode_base64` и `mail_encode_quoted_printable` задают способ кодирования частей письма.
- Опции `attach_images` и `mail_gen_text_version` меняют структуру тела письма.
- Опция `CONVERT_UNIX_NEWLINE_2_WINDOWS` задает замену переводов строк в собранном теле.
- Опция `server_name` дает домен для ссылок и картинок, если ключ `LINK_DOMAIN` не задан.
- Опция `mail_link_protocol` дает протокол для ссылок, по умолчанию `http`.
- Опция `max_file_size` задает предельный размер вложений, значение приводится к целому числу.
- Опция `mail_additional_parameters` задает дополнительные параметры отправки, если их не передали в [setAdditionalParameters](set-additional-parameters.md).
- Опции `track_outgoing_emails_read` и `track_outgoing_emails_click` разрешают отслеживание.

Полный список опций и значений по умолчанию — в разделе [Опции модуля](index.md#opcii-modulya).

Метод также запоминает корень сайта, который нужен для поиска картинок из тела письма.

## Примеры

**Пример.** Код собирает письмо и проверяет, попал ли получатель в заголовки и закодирована ли тема. Оба признака зависят от опций `fill_to_mail` и `convert_mail_header`:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$subject = 'Заказ №42 принят';

$mail = new Mail([
    'TO' => 'demo@example.ru',
    'SUBJECT' => $subject,
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
]);

$headers = $mail->getHeaders();

var_dump((bool) preg_match('/^To: /m', $headers));
var_dump($mail->getSubject() !== $subject);
```

Например:

```text
bool(false)
bool(true)
```

Первый результат означает, что опция `fill_to_mail` выключена и заголовка `To` в письме нет. Второй результат означает, что опция `convert_mail_header` включена и тема закодирована.

## Смотрите также

- [__construct](construct.md)
- [setAdditionalParameters](set-additional-parameters.md)
- [Опции модуля](index.md#opcii-modulya)

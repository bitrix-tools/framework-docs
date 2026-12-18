---
title: Снять лимит адреса Sender::removeEmailLimit
description: Метод Sender::removeEmailLimit удаляет лимит писем из всех подтвержденных записей адреса отправителя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::removeEmailLimit` снимает лимит писем со всех подтвержденных записей адреса отправителя. После этого отправка с адреса снова не ограничена.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
bool public static
\Bitrix\Main\Mail\Sender::removeEmailLimit(
    string $email
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Адрес отправителя |

## Возвращаемое значение

Метод возвращает `false`, если адрес недопустим. В остальных случаях метод возвращает `true`, даже когда снимать было нечего.

## Особенности

Метод удаляет ключ `limit` из `OPTIONS['smtp']` у каждой подтвержденной записи адреса, у которой этот ключ есть. Остальные настройки SMTP-сервера сохраняются.

Кеш затронутых записей сбрасывает ORM-класс `SenderTable`.

## Примеры

**Пример.** Метод задает лимит, снимает его и показывает, что лимита снова нет:

```php
<?php
use Bitrix\Main\Mail\Sender;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$senderId = 0;
try
{
    $result = Sender::add([
        'EMAIL' => 'demo@example.ru',
        'NAME' => 'Demo Sender',
        'IS_CONFIRMED' => true,
        'OPTIONS' => [
            'smtp' => [
                'server' => 'smtp.example.ru',
                'port' => 25,
                'protocol' => 'smtp',
                'login' => 'demo@example.ru',
                'password' => 'demo-password',
            ],
        ],
    ]);
    $senderId = (int)$result['senderId'];

    Sender::setEmailLimit('demo@example.ru', 40);
    Sender::removeEmailLimit('demo@example.ru');

    var_dump(Sender::getEmailLimit('demo@example.ru'));
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Код выведет `NULL`.

## Смотрите также

- [Sender::setEmailLimit](set-email-limit.md)
- [Sender::getEmailLimit](get-email-limit.md)

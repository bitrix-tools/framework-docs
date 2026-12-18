---
title: Задать лимит адреса Sender::setEmailLimit
description: Метод Sender::setEmailLimit записывает лимит писем во все подтвержденные записи адреса и при снижении лимита может отправить событие.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::setEmailLimit` задает лимит писем для адреса отправителя. Лимит получают все подтвержденные записи адреса, у которых есть SMTP-настройки.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
bool public static
\Bitrix\Main\Mail\Sender::setEmailLimit(
    string $email,
    int $limit,
    bool $quite = true
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Адрес отправителя |
| limit\* | `int` | Лимит писем. Отрицательное значение приводится к `0` |
| quite | `bool` | Не отправлять событие о снижении лимита. По умолчанию — `true`, событие не отправляется |

## Возвращаемое значение

Метод возвращает `true`, если хотя бы одна запись изменилась. Метод возвращает `false`, если адрес недопустим или лимит у всех записей уже такой.

## Особенности

Недопустимый адрес метод отклоняет до обращения к базе данных.

Метод меняет только записи, у которых есть настройки `OPTIONS['smtp']`. Запись без SMTP-настроек остается без лимита.

С третьим параметром `false` метод отправляет событие `MainSenderSmtpLimitDecrease` с параметром `EMAIL`, когда лимит снижается. Снижением считается новый лимит меньше прежнего или прежний незаданный лимит. Событие уходит после успешного сохранения записи.

Кеш затронутых записей сбрасывает ORM-класс `SenderTable`.

## Примеры

**Пример.** Метод задает лимит адреса с отправкой события, а повторный вызов не находит изменений:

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

    var_dump(Sender::setEmailLimit('demo@example.ru', 30, false));
    var_dump(Sender::setEmailLimit('demo@example.ru', 30, false));
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Sender::getEmailLimit](get-email-limit.md)
- [Sender::setSenderLimit](set-sender-limit.md)
- [Sender::removeEmailLimit](remove-email-limit.md)

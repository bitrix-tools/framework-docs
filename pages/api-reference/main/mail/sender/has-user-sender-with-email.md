---
title: Проверить отправителя пользователя Sender::hasUserSenderWithEmail
description: Метод Sender::hasUserSenderWithEmail проверяет, есть ли у пользователя подтвержденный отправитель с указанным адресом и SMTP-настройками.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::hasUserSenderWithEmail` проверяет, есть ли у пользователя свой отправитель с указанным адресом. Отправители почтовых ящиков и публичные отправители других пользователей не учитываются.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
bool public static
\Bitrix\Main\Mail\Sender::hasUserSenderWithEmail(
    string $email,
    ?int $userId = null
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Адрес отправителя |
| userId | `int` | Идентификатор пользователя. Если не передан, метод берет текущего пользователя |

## Возвращаемое значение

Метод возвращает `true`, если найдена хотя бы одна подходящая запись. Иначе метод возвращает `false`, в том числе когда пользователя нет.

## Особенности

Метод учитывает только подтвержденные записи с полем `PARENT_MODULE_ID` равным `main`. Среди них он ищет запись пользователя с заполненным SMTP-сервером.

Адрес сравнивается после приведения к нижнему регистру, поэтому регистр в параметре не важен.

## Примеры

**Пример.** Метод находит отправителя у владельца записи и не находит у другого пользователя:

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
        'USER_ID' => 1,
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

    var_dump(Sender::hasUserSenderWithEmail('demo@example.ru', 1));
    var_dump(Sender::hasUserSenderWithEmail('demo@example.ru', 2));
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

- [Sender::canEditSender](can-edit-sender.md)
- [Sender::hasUserAvailableSmtpSenderByEmail](has-user-available-smtp-sender-by-email.md)

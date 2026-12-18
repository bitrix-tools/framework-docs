---
title: Получить публичного отправителя по адресу Sender::getPublicSmtpSenderByEmail
description: Метод Sender::getPublicSmtpSenderByEmail возвращает идентификатор публичной записи с SMTP-настройками для указанного адреса отправителя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::getPublicSmtpSenderByEmail` возвращает идентификатор публичной записи с SMTP-настройками. Через такую запись может отправлять письма любой пользователь, поэтому она служит общей записью адреса.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
?int public static
\Bitrix\Main\Mail\Sender::getPublicSmtpSenderByEmail(
    string $email,
    ?int $senderId = null,
    bool $onlyWithSmtp = true
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Адрес отправителя |
| senderId | `int` | Идентификатор записи, которую нужно исключить из поиска |
| onlyWithSmtp | `bool` | Искать только записи с SMTP-сервером. По умолчанию — `true` |

## Возвращаемое значение

Метод возвращает идентификатор записи или `null`, если подходящей записи нет.

## Особенности

Метод учитывает только подтвержденные публичные записи адреса. Адрес сравнивается после приведения к нижнему регистру.

Запись с зашифрованным паролем метод пропускает, отправлять через нее нельзя. С параметром `onlyWithSmtp` равным `false` метод возвращает первую подходящую запись независимо от SMTP-настроек.

## Примеры

**Пример.** Метод возвращает публичную запись, а с исключением ее идентификатора не находит ничего:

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
        'IS_PUBLIC' => true,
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

    var_dump(Sender::getPublicSmtpSenderByEmail('demo@example.ru') === $senderId);
    var_dump(Sender::getPublicSmtpSenderByEmail('demo@example.ru', $senderId));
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
NULL
```

## Смотрите также

- [Sender::hasUserAvailableSmtpSenderByEmail](has-user-available-smtp-sender-by-email.md)
- [Sender::getByEmail](get-by-email.md)

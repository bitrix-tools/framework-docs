---
title: Проверить доступного SMTP-отправителя Sender::hasUserAvailableSmtpSenderByEmail
description: Метод Sender::hasUserAvailableSmtpSenderByEmail проверяет, может ли пользователь отправлять письма с указанного адреса через публичную или свою запись.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::hasUserAvailableSmtpSenderByEmail` проверяет, есть ли у пользователя доступ к отправке с указанного адреса. Метод учитывает публичные записи и записи самого пользователя.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
bool public static
\Bitrix\Main\Mail\Sender::hasUserAvailableSmtpSenderByEmail(
    string $email,
    int $userId,
    bool $onlyWithSmtp = false
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Адрес отправителя |
| userId\* | `int` | Идентификатор пользователя |
| onlyWithSmtp | `bool` | Требовать от записи пользователя тип отправителя с SMTP-настройками. По умолчанию — `false` |

## Возвращаемое значение

Метод возвращает `true`, если отправлять с адреса можно. Иначе метод возвращает `false`.

## Особенности

Сначала метод ищет публичную запись через [getPublicSmtpSenderByEmail](get-public-smtp-sender-by-email.md). Найденная запись сразу дает `true`.

Иначе метод запрашивает доступные записи пользователя по адресу. С параметром `onlyWithSmtp` равным `true` подходят только записи с типом `sender` или `mailboxSender`, то есть с SMTP-настройками. С параметром `false` подходит любая доступная запись адреса, включая псевдоним без SMTP-настроек.

## Примеры

**Пример.** Псевдоним без SMTP-настроек дает доступ к адресу, но не считается SMTP-отправителем:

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
    ]);
    $senderId = (int)$result['senderId'];

    var_dump(Sender::hasUserAvailableSmtpSenderByEmail('demo@example.ru', 1));
    var_dump(Sender::hasUserAvailableSmtpSenderByEmail('demo@example.ru', 1, true));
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

- [Sender::getPublicSmtpSenderByEmail](get-public-smtp-sender-by-email.md)
- [Sender::prepareUserMailboxes](prepare-user-mailboxes.md)

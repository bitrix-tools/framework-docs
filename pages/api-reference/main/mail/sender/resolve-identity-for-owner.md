---
title: Получить идентичность отправителя владельца Sender::resolveIdentityForOwner
description: Метод Sender::resolveIdentityForOwner возвращает идентичность первой пригодной записи отправителя, которая принадлежит пользователю и совпадает по адресу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::resolveIdentityForOwner` возвращает идентичность отправителя для пары «владелец и адрес». Идентичность нужна, чтобы дальше отправлять письмо через выбранную запись, не передавая ее идентификатор по всему коду.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
?\Bitrix\Main\Mail\Sender\Identity public static
\Bitrix\Main\Mail\Sender::resolveIdentityForOwner(
    int $ownerId,
    string $email
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ownerId\* | `int` | Идентификатор владельца записи |
| email\* | `string` | Адрес отправителя |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Mail\Sender\Identity` или `null`, если пригодной записи нет.

## Особенности

Пригодной считается подтвержденная запись с SMTP-сервером и без признака зашифрованного пароля. Если пригодных записей несколько, метод берет запись с наименьшим идентификатором.

Для записи почтового ящика модуля `mail` метод возвращает идентичность ящика, для остальных записей — идентичность записи. Дальше [resolveSenderId](resolve-sender-id.md) снова находит запись по этой идентичности.

## Примеры

**Пример.** Метод возвращает идентичность записи владельца и ее идентификатор:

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

    $identity = Sender::resolveIdentityForOwner(1, 'demo@example.ru');

    var_dump($identity !== null && $identity->senderId === $senderId);
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Код выведет `bool(true)`.

## Смотрите также

- [Sender::resolveSenderId](resolve-sender-id.md)
- [Context::setSenderIdentity](../context/set-sender-identity.md)

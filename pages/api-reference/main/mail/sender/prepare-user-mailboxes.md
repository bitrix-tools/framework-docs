---
title: Получить отправителей пользователя Sender::prepareUserMailboxes
description: Метод Sender::prepareUserMailboxes возвращает адреса, от имени которых пользователь может отправлять письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::prepareUserMailboxes` возвращает адреса, от имени которых пользователь может отправлять письма. Список собирает класс `Bitrix\Main\Mail\Sender\UserSenderDataProvider`.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
public static
\Bitrix\Main\Mail\Sender::prepareUserMailboxes(
    $userId = null
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId | `int` | Идентификатор пользователя. Если не передан, метод берет текущего авторизованного пользователя |

## Возвращаемое значение

Метод возвращает массив отправителей. Каждый отправитель — массив с ключами `id`, `name`, `email`, `can_delete`, `type`, `showEditHint`, `formated`.

Пустой массив метод возвращает, когда пользователь не передан и текущий пользователь не авторизован.

## Особенности

В список попадают подтвержденные записи Главного модуля, которые принадлежат пользователю или помечены публичными. Адрес попадает в список, только если у пользователя есть доступный SMTP-отправитель с этим адресом. Проверку выполняет [hasUserAvailableSmtpSenderByEmail](has-user-available-smtp-sender-by-email.md).

К записям Главного модуля метод добавляет отправителей почтовых ящиков, к которым у пользователя есть доступ. Для этого нужен модуль `mail`.

Из списка убираются отправители с одинаковым значением `formated`, то есть с одинаковыми именем и адресом. Ключ `formated` служит идентификатором отправителя в формах отправки.

## Примеры

**Пример.** Метод возвращает отправителя, созданного для пользователя:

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

    $senders = Sender::prepareUserMailboxes(1);
    $emails = array_column($senders, 'email');

    var_dump(in_array('demo@example.ru', $emails, true));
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

- [Sender::prepareUserMailboxesWithSignatures](prepare-user-mailboxes-with-signatures.md)
- [Sender::hasUserAvailableSmtpSenderByEmail](has-user-available-smtp-sender-by-email.md)
- [Получить отправителей с подписями](../../../../cms-basics/mail.md#senders-with-signatures)

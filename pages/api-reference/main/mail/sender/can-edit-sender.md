---
title: Проверить право на изменение Sender::canEditSender
description: Метод Sender::canEditSender проверяет, что текущий пользователь владеет записью отправителя или является администратором.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::canEditSender` проверяет право текущего пользователя изменить запись отправителя. Его вызывают контроллеры формы отправителя перед сохранением и удалением.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
\Bitrix\Main\Result public static
\Bitrix\Main\Mail\Sender::canEditSender(
    int $senderId
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| senderId\* | `int` | Идентификатор записи отправителя |

## Возвращаемое значение

Метод возвращает объект `\Bitrix\Main\Result`. Пустой набор ошибок означает, что изменение разрешено.

## Особенности

Метод возвращает ошибку, если записи нет. Текст ошибки — `MAIN_MAIL_SENDER_UNKNOWN_SENDER_ERROR`.

Неавторизованный пользователь получает ошибку `User is not authorized`.

Право на изменение есть у владельца записи и у администратора. Администратором считается пользователь с правами администратора или с правом `bitrix24_config`. Остальные получают ошибку `MAIN_MAIL_SENDER_EDIT_ERROR`.

## Примеры

**Пример.** Метод проверяет право текущего пользователя на изменение записи:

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

    $checkResult = Sender::canEditSender($senderId);
    if ($checkResult->isSuccess())
    {
        echo 'Изменение разрешено';
    }
    else
    {
        echo implode('; ', $checkResult->getErrorMessages());
    }
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Когда текущий пользователь не авторизован, код выведет `User is not authorized`.

## Смотрите также

- [Sender::updateSender](update-sender.md)
- [Sender::hasUserSenderWithEmail](has-user-sender-with-email.md)

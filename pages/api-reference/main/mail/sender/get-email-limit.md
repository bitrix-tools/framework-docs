---
title: Получить лимит писем Sender::getEmailLimit
description: Метод Sender::getEmailLimit возвращает лимит писем для адреса или для записи отправителя и null, когда лимита нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::getEmailLimit` возвращает лимит писем, который действует для адреса отправителя. Лимит хранится в настройках записи `OPTIONS['smtp']['limit']`.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
?int public static
\Bitrix\Main\Mail\Sender::getEmailLimit(
    $email,
    ?\Bitrix\Main\Mail\Sender\Identity $identity = null
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Адрес отправителя |
| identity | `\Bitrix\Main\Mail\Sender\Identity` | Идентичность отправителя. Если она передана, метод возвращает лимит выбранной записи |

## Возвращаемое значение

Метод возвращает лимит писем или `null`, если лимита нет. Отрицательное значение лимита метод возвращает как `0`.

## Особенности

С идентичностью лимит берется из одной записи, которую находит [resolveSenderId](resolve-sender-id.md).

Без идентичности лимит считается для адреса целиком. Метод берет наименьший положительный лимит среди подтвержденных записей адреса. Поэтому ограничение администратора не пропадает, когда выбор падает на соседнюю запись того же адреса.

Запись участвует в расчете независимо от состояния своих SMTP-настроек. Лимит относится к адресу, а не к работающему транспорту.

Лимит кешируется на час отдельно для записи и для адреса.

## Примеры

**Пример.** Метод возвращает лимит записи, затем лимит адреса после ограничения всех его записей:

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

    Sender::setSenderLimit($senderId, 10);
    var_dump(Sender::getEmailLimit('demo@example.ru'));

    Sender::setEmailLimit('demo@example.ru', 5);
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

Код выведет:

```text
int(10)
int(5)
```

## Смотрите также

- [Sender::setEmailLimit](set-email-limit.md)
- [Sender::setSenderLimit](set-sender-limit.md)
- [Sender::removeEmailLimit](remove-email-limit.md)

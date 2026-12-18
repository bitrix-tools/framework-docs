---
title: Задать лимит одной записи отправителя Sender::setSenderLimit
description: Метод Sender::setSenderLimit записывает лимит писем в OPTIONS одной записи отправителя и не меняет записи других владельцев с тем же адресом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::setSenderLimit` задает лимит писем одной записи отправителя. Записи других владельцев с тем же адресом метод не трогает.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
bool public static
\Bitrix\Main\Mail\Sender::setSenderLimit(
    int $senderId,
    int $limit
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| senderId\* | `int` | Идентификатор записи |
| limit\* | `int` | Лимит писем. Отрицательное значение приводится к `0` |

## Возвращаемое значение

Метод возвращает `true`, если лимит изменен. Метод возвращает `false`, если запись не найдена, у нее нет SMTP-настроек, значение совпадает с текущим или запись не сохранилась.

## Особенности

Метод пишет лимит в `OPTIONS['smtp']['limit']` и сохраняет запись через ORM-класс `SenderTable`. Кеш записи и адреса при этом сбрасывает сам ORM-класс.

Лимит `0` метод сохраняет как есть. При расчете лимита адреса [getEmailLimit](get-email-limit.md) нулевые значения не учитывает.

## Примеры

**Пример.** Первый вызов меняет лимит, второй с тем же значением уже ничего не меняет:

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

    var_dump(Sender::setSenderLimit($senderId, 20));
    var_dump(Sender::setSenderLimit($senderId, 20));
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
- [Sender::setEmailLimit](set-email-limit.md)

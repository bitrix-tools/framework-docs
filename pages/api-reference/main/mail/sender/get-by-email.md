---
title: Получить отправителей по адресу Sender::getByEmail
description: Метод Sender::getByEmail возвращает все записи с указанным адресом отправителя и может ограничить выборку одним владельцем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::getByEmail` возвращает записи отправителей с указанным адресом. Один адрес может принадлежать нескольким владельцам, поэтому метод возвращает массив.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
array public static
\Bitrix\Main\Mail\Sender::getByEmail(
    string $email,
    ?int $userId = null
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Адрес отправителя |
| userId | `int` | Идентификатор владельца. Если передан, метод возвращает записи только этого пользователя |

## Возвращаемое значение

Метод возвращает массив записей со всеми полями. Если записей нет, метод возвращает пустой массив.

## Особенности

Перед поиском метод приводит адрес к нижнему регистру и обрезает пробелы. Поэтому регистр в параметре не важен.

Фильтр по владельцу добавляется, только когда передан положительный идентификатор. Нулевой идентификатор равнозначен его отсутствию, и тогда метод возвращает записи всех владельцев.

## Примеры

**Пример.** Метод возвращает записи адреса у двух владельцев и отдельно записи одного владельца:

```php
<?php
use Bitrix\Main\Mail\Sender;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$senderIds = [];
try
{
    foreach ([3, 4] as $userId)
    {
        $result = Sender::add([
            'EMAIL' => 'demo@example.ru',
            'NAME' => 'Demo Sender',
            'USER_ID' => $userId,
            'IS_CONFIRMED' => true,
        ]);
        $senderIds[] = (int)$result['senderId'];
    }

    echo count(Sender::getByEmail('demo@example.ru')), ' ', count(Sender::getByEmail('demo@example.ru', 3));
}
finally
{
    if (!empty($senderIds))
    {
        Sender::delete($senderIds);
    }
}
```

Код выведет `2 1`.

## Смотрите также

- [Sender::getById](get-by-id.md)
- [Sender::resolveIdentityForOwner](resolve-identity-for-owner.md)

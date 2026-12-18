---
title: Получить отправителей связанного объекта Sender::getByParentId
description: Метод Sender::getByParentId возвращает записи отправителей, привязанные к объекту модуля, например к почтовому ящику.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::getByParentId` возвращает записи отправителей, привязанные к объекту другого модуля. По умолчанию он ищет отправителей почтового ящика модуля `mail`.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
array public static
\Bitrix\Main\Mail\Sender::getByParentId(
    int $parentId,
    string $parentModuleId = 'mail'
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentId\* | `int` | Идентификатор связанного объекта |
| parentModuleId | `string` | Модуль связанного объекта. По умолчанию — `mail` |

## Возвращаемое значение

Метод возвращает массив записей. Каждая запись содержит все поля, которые перечислены в разделе [Запись отправителя](index.md#запись-отправителя). Если записей нет, метод возвращает пустой массив.

## Особенности

Метод выбирает записи по точному совпадению модуля и идентификатора объекта. Сортировку он не задает, поэтому порядок записей не определен.

## Примеры

**Пример.** Метод возвращает двух отправителей одного демонстрационного ящика:

```php
<?php
use Bitrix\Main\Mail\Sender;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$senderIds = [];
try
{
    foreach (['demo@example.ru', 'demo2@example.ru'] as $email)
    {
        $result = Sender::add([
            'EMAIL' => $email,
            'NAME' => 'Demo Sender',
            'IS_CONFIRMED' => true,
            'PARENT_MODULE_ID' => 'mail',
            'PARENT_ID' => 900002,
        ]);
        $senderIds[] = (int)$result['senderId'];
    }

    $senders = Sender::getByParentId(900002);

    echo count($senders);
}
finally
{
    if (!empty($senderIds))
    {
        Sender::delete($senderIds);
    }
}
```

Код выведет `2`.

## Смотрите также

- [Sender::getById](get-by-id.md)
- [Sender::deleteSenderByMailboxId](delete-sender-by-mailbox-id.md)

---
title: Удалить отправителя почтового ящика Sender::deleteSenderByMailboxId
description: Метод Sender::deleteSenderByMailboxId находит отправителя, привязанного к почтовому ящику модуля mail, и удаляет его.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::deleteSenderByMailboxId` удаляет отправителя, привязанного к почтовому ящику. Метод вызывают, когда ящик удаляют или отключают.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
public static
\Bitrix\Main\Mail\Sender::deleteSenderByMailboxId(
    int $mailboxId
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailboxId\* | `int` | Идентификатор почтового ящика |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод ищет запись с полями `PARENT_MODULE_ID` равным `mail` и `PARENT_ID` равным идентификатору ящика. Найденную запись он удаляет через [delete](delete.md), поэтому вместе с ней уходят и псевдонимы адреса, оставшиеся без доступа.

Без модуля `mail` метод завершается сразу, потому что искать ящик негде.

Если записи с таким ящиком нет, метод ничего не меняет.

## Примеры

**Пример.** Метод удаляет отправителя, привязанного к демонстрационному ящику:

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
        'PARENT_MODULE_ID' => 'mail',
        'PARENT_ID' => 900001,
    ]);
    $senderId = (int)$result['senderId'];

    Sender::deleteSenderByMailboxId(900001);

    var_dump(Sender::getByParentId(900001));
    $senderId = 0;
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
array(0) {
}
```

## Смотрите также

- [Sender::delete](delete.md)
- [Sender::getByParentId](get-by-parent-id.md)

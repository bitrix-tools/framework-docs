---
title: Сбросить кеш выбора по идентичности Sender::clearIdentitySenderCache
description: Метод Sender::clearIdentitySenderCache сбрасывает кеш, который сопоставляет идентичность отправителя и почтовый ящик с записью отправителя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::clearIdentitySenderCache` сбрасывает кеш сопоставления идентичности отправителя с записью. Кеш строится на 60 секунд, поэтому после смены привязки ящика или записи его нужно сбросить.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
public static
\Bitrix\Main\Mail\Sender::clearIdentitySenderCache(
    int $senderId,
    ?string $parentModuleId = null,
    ?int $parentId = null
): void;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| senderId\* | `int` | Идентификатор записи отправителя. Значение `0` и меньше пропускается |
| parentModuleId | `string` | Модуль связанного объекта, например `mail` |
| parentId | `int` | Идентификатор связанного объекта, например почтового ящика |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Кеш ящика метод сбрасывает, только когда переданы непустой модуль и положительный идентификатор объекта. Один параметр без другого ничего не дает.

После сброса метод очищает и статический кеш выбора записи на время запроса.

## Примеры

**Пример.** Метод сбрасывает кеш записи и кеш ящика:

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

    Sender::clearIdentitySenderCache($senderId, 'mail', 900001);

    echo 'Кеш выбора по идентичности сброшен';
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Код выведет `Кеш выбора по идентичности сброшен`.

## Смотрите также

- [Sender::resolveSenderId](resolve-sender-id.md)
- [Sender::clearSenderCache](clear-sender-cache.md)

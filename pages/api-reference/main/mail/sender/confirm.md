---
title: Подтвердить отправителей Sender::confirm
description: Метод Sender::confirm подтверждает записи отправителей по идентификаторам и удаляет записи, которые они заменяют.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::confirm` подтверждает записи отправителей по идентификаторам. Его вызывают, когда пользователь ввел код из письма подтверждения.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
public static
\Bitrix\Main\Mail\Sender::confirm(
    $ids
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ids\* | `int`, `array` | Идентификатор записи или массив идентификаторов |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод записывает в `IS_CONFIRMED` значение `true` для каждой найденной записи. Несуществующие идентификаторы он пропускает.

Если в `OPTIONS['__replaces']` записан идентификатор, метод удаляет эту замененную запись. Так подтверждение нового адреса убирает старую запись, которую он заменяет.

## Примеры

**Пример.** Метод подтверждает запись, созданную без подтверждения, и выводит новое значение признака:

```php
<?php
use Bitrix\Main\Mail\Internal\SenderTable;
use Bitrix\Main\Mail\Sender;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$senderId = 0;
try
{
    $result = SenderTable::add([
        'EMAIL' => 'demo@example.ru',
        'NAME' => 'Demo Sender',
        'IS_CONFIRMED' => false,
    ]);
    $senderId = (int)$result->getId();

    Sender::confirm([$senderId]);

    $sender = Sender::getById($senderId);
    var_dump((int)$sender['IS_CONFIRMED']);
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
int(1)
```

## Смотрите также

- [Sender::add](add.md)
- [Sender::getById](get-by-id.md)

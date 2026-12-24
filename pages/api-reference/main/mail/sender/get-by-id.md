---
title: Получить отправителя по идентификатору Sender::getById
description: Метод Sender::getById возвращает запись отправителя по идентификатору и запоминает результат на время запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::getById` возвращает все поля записи отправителя по ее идентификатору.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
?array public static
\Bitrix\Main\Mail\Sender::getById(
    int $senderId
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| senderId\* | `int` | Идентификатор записи |

## Возвращаемое значение

Метод возвращает массив полей записи или `null`, если записи нет. Для нулевого идентификатора метод тоже возвращает `null` и в базу данных не обращается.

Поля массива совпадают с полями записи, которые перечислены в разделе [Запись отправителя](index.md#zapis-otpravitelya).

## Особенности

Результат метода кешируется на время запроса. Повторный вызов с тем же идентификатором вернет запомненный массив, даже если запись успели изменить в обход ORM-класса `SenderTable`. После изменения или удаления через `SenderTable` кеш сбрасывается.

## Примеры

**Пример.** Метод читает созданную запись и выводит ее адрес:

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
    ]);
    $senderId = (int)$result['senderId'];

    $sender = Sender::getById($senderId);

    echo $sender['EMAIL'];
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Код выведет `demo@example.ru`.

## Смотрите также

- [Sender::getByEmail](get-by-email.md)
- [Sender::getByParentId](get-by-parent-id.md)
- [Sender::clearSenderCache](clear-sender-cache.md)

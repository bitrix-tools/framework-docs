---
title: Сбросить кеш записи отправителя Sender::clearSenderCache
description: Метод Sender::clearSenderCache сбрасывает кеш SMTP-настроек и лимита одной записи отправителя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::clearSenderCache` сбрасывает кеш одной записи отправителя, то есть ее SMTP-настройки, лимит и запомненный на время запроса выбор.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
public static
\Bitrix\Main\Mail\Sender::clearSenderCache(
    int $senderId,
    ?string $email = null
): void;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| senderId\* | `int` | Идентификатор записи отправителя |
| email | `string` | Адрес записи. Если передан, метод сбрасывает еще и кеш адреса |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод очищает кеш SMTP-настроек и кеш лимита записи, а затем сбрасывает статические кеши запроса, включая кеш выбора записи по идентичности и адресу.

Адрес принимается в любом регистре, перед сбросом кеша адреса метод приводит его к нижнему регистру. Недопустимый адрес игнорируется, кеш записи при этом все равно сбрасывается.

Метод вызывает ORM-класс `SenderTable` после каждого изменения записи. Прикладному коду он нужен, когда запись меняют в обход класса.

## Примеры

**Пример.** Метод сбрасывает кеш записи и связанного адреса:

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

    Sender::clearSenderCache($senderId, 'demo@example.ru');

    echo 'Кеш записи сброшен';
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Код выведет `Кеш записи сброшен`.

## Смотрите также

- [Sender::clearCustomSmtpCache](clear-custom-smtp-cache.md)
- [Sender::clearIdentitySenderCache](clear-identity-sender-cache.md)

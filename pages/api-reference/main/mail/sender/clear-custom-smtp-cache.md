---
title: Сбросить кеш адреса Sender::clearCustomSmtpCache
description: Метод Sender::clearCustomSmtpCache сбрасывает кеш выбора отправителя по адресу и кеш всех записей этого адреса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::clearCustomSmtpCache` сбрасывает кеш, построенный вокруг адреса отправителя. Он нужен, когда записи адреса меняют в обход ORM-класса `SenderTable`.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
public static
\Bitrix\Main\Mail\Sender::clearCustomSmtpCache(
    $email
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Адрес отправителя. Нестроковое значение и недопустимый адрес метод игнорирует |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод сбрасывает кеш выбора отправителя по адресу письма, кеш лимита адреса и кеш каждой найденной записи этого адреса. Для записей он вызывает [clearSenderCache](clear-sender-cache.md).

Недопустимый адрес метод игнорирует. С таким адресом он завершается сразу и ничего не сбрасывает.

## Примеры

**Пример.** Метод сбрасывает кеш адреса после создания записи:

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

    Sender::clearCustomSmtpCache('demo@example.ru');

    echo 'Кеш адреса сброшен';
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Код выведет `Кеш адреса сброшен`.

## Смотрите также

- [Sender::clearSenderCache](clear-sender-cache.md)
- [Sender::getCustomSmtp](get-custom-smtp.md)

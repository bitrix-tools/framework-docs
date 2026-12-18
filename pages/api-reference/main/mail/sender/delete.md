---
title: Удалить отправителей Sender::delete
description: Метод Sender::delete удаляет записи отправителей по идентификаторам и убирает псевдонимы адреса, к которым у владельца больше нет доступа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::delete` удаляет записи отправителей по идентификаторам. Вместе с основной записью он убирает псевдонимы того же адреса у владельца, если отправлять с адреса больше нельзя.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
public static
\Bitrix\Main\Mail\Sender::delete(
    array $senderIds
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| senderIds\* | `array` | Идентификаторы записей |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Несуществующий идентификатор метод пропускает. Если запись не удалилась, метод переходит к следующей.

Псевдонимы метод трогает только у записи с SMTP-сервером и владельцем `USER_ID`. Он собирает другие записи с тем же адресом и владельцем и удаляет их, если у владельца не осталось доступного SMTP-отправителя с этим адресом. Проверку выполняет [hasUserAvailableSmtpSenderByEmail](has-user-available-smtp-sender-by-email.md).

Кеш удаленных записей сбрасывает ORM-класс `SenderTable` в момент удаления.

## Примеры

**Пример.** Метод удаляет запись и показывает, что чтение по идентификатору больше ничего не находит:

```php
<?php
use Bitrix\Main\Mail\Sender;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = Sender::add([
    'EMAIL' => 'demo@example.ru',
    'NAME' => 'Demo Sender',
    'IS_CONFIRMED' => true,
]);
$senderId = (int)$result['senderId'];

Sender::delete([$senderId]);

var_dump(Sender::getById($senderId));
```

Код выведет:

```text
NULL
```

## Смотрите также

- [Sender::deleteSenderByMailboxId](delete-sender-by-mailbox-id.md)
- [Sender::clearSenderCache](clear-sender-cache.md)

---
title: Обновить отправителя Sender::updateSender
description: Метод Sender::updateSender меняет адрес, имя, публичность и SMTP-настройки записи отправителя. Перед записью он проверяет право текущего пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::updateSender` меняет адрес, имя, признак публичности и SMTP-настройки отправителя. Перед записью метод проверяет, что текущий пользователь владеет записью или является администратором.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
\Bitrix\Main\ORM\Data\UpdateResult public static
\Bitrix\Main\Mail\Sender::updateSender(
    int $senderId,
    array $fields,
    bool $checkSenderAccess = true
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| senderId\* | `int` | Идентификатор записи отправителя |
| fields\* | `array` | Новые значения полей. Метод учитывает ключи `EMAIL`, `NAME`, `IS_PUBLIC` и `OPTIONS` |
| checkSenderAccess | `bool` | Проверять право текущего пользователя на изменение записи. По умолчанию — `true`. Значение `false` отключает проверку для системного кода |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Data\UpdateResult`. При ошибке в объекте есть ошибки, при успехе — нет.

## Особенности

Пустой пароль в `OPTIONS['smtp']` метод заменяет паролем из текущей записи. Поэтому форма может не передавать пароль, если он не меняется.

Новые SMTP-настройки метод проверяет через [prepareSmtpConfigForSender](prepare-smtp-config-for-sender.md). Для отправителя почтового ящика модуля `mail` он использует проверку с требованием публичного адреса сервера.

При смене имени метод проверяет символы через [checkSenderNameCharacters](check-sender-name-characters.md). Для отправителя почтового ящика модуля `mail` он записывает новое имя и в поле `USERNAME` ящика.

Метод обновляет только изменившиеся поля. Если менять нечего, запись в базу данных не выполняется.

## Примеры

**Пример.** Метод меняет имя отправителя. Право проверяется для текущего пользователя:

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

    $updateResult = Sender::updateSender($senderId, ['NAME' => 'Demo Name']);
    if ($updateResult->isSuccess())
    {
        echo 'Имя обновлено';
    }
    else
    {
        echo 'Запись не изменена, ошибки: ' . implode('; ', $updateResult->getErrorMessages());
    }
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Если текущий пользователь не авторизован, метод возвращает ошибку `User is not authorized`. Тогда запись остается без изменений.

## Смотрите также

- [Sender::canEditSender](can-edit-sender.md)
- [Sender::prepareSmtpConfigForSender](prepare-smtp-config-for-sender.md)
- [Sender::getById](get-by-id.md)

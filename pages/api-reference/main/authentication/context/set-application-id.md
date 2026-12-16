---
title: Задать идентификатор приложения Context::setApplicationId
description: Метод Context::setApplicationId задает идентификатор приложения, по паролю которого входит пользователь, и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setApplicationId` задает идентификатор приложения, по паролю которого входит пользователь. Ядро вызывает его, когда находит пароль методом [ApplicationPasswordTable::findPassword](../application-password-table/find-password.md).

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setApplicationId(?string $applicationId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| applicationId\* | `string`, `null` | Идентификатор приложения — ключ `ID` из [ApplicationManager::getApplications](../application-manager/get-applications.md). Значение `null` очищает идентификатор |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Особенности

Если авторизовать пользователя с идентификатором приложения, ядро на каждом хите проверит адрес запроса методом [ApplicationManager::checkScope](../application-manager/check-scope.md). Что происходит с запросом вне адресов приложения, описано на странице этого метода.

## Примеры

**Пример.** Код заполняет контекст для входа по паролю приложения так же, как ядро. Запись пароля `$appPassword` вернул метод [ApplicationPasswordTable::findPassword](../application-password-table/find-password.md):

```php
<?php
use Bitrix\Main\Authentication\ApplicationPasswordTable;
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userId = 1;
$appPassword = ApplicationPasswordTable::findPassword($userId, 'qkge wtkz yvqi umpy');

if ($appPassword !== false)
{
    $context = (new Context())
        ->setUserId($userId)
        ->setApplicationId($appPassword['APPLICATION_ID'])
        ->setApplicationPasswordId((int)$appPassword['ID'])
        ->setMethod(Method::AppPassword)
    ;

    echo $context->getApplicationId();
}
```

## Смотрите также

- [Context::getApplicationId](get-application-id.md)
- [Context::setApplicationPasswordId](set-application-password-id.md)

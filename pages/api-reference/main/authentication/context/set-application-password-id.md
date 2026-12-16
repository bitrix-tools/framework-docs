---
title: Задать идентификатор пароля приложения Context::setApplicationPasswordId
description: Метод Context::setApplicationPasswordId задает идентификатор пароля приложения в контексте авторизации и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setApplicationPasswordId` задает идентификатор пароля приложения, по которому входит пользователь. Ядро вызывает его вместе с [setApplicationId](set-application-id.md), когда находит пароль методом [ApplicationPasswordTable::findPassword](../application-password-table/find-password.md).

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setApplicationPasswordId(?int $applicationPasswordId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| applicationPasswordId\* | `int`, `null` | Идентификатор пароля — поле `ID` записи [ApplicationPasswordTable](../application-password-table/index.md). Значение `null` очищает идентификатор |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Особенности

Метод [ApplicationPasswordTable::findPassword](../application-password-table/find-password.md) возвращает `ID` строкой. Приведите значение к `int`, если в файле объявлено `declare(strict_types=1)`, иначе PHP выбросит `TypeError`.

## Примеры

**Пример.** Код заполняет контекст для входа по найденному паролю приложения пользователя с идентификатором `1`:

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

    echo $context->getApplicationPasswordId();
}
```

## Смотрите также

- [Context::getApplicationPasswordId](get-application-password-id.md)
- [Context::setApplicationId](set-application-id.md)

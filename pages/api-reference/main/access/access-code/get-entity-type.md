---
title: Получить тип объекта кода доступа AccessCode::getEntityType
description: Метод AccessCode::getEntityType возвращает тип объекта, который обозначает код доступа, — значение одной из констант TYPE_* класса AccessCode, например users или departments.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessCode::getEntityType` возвращает тип объекта, который обозначает код доступа, например пользователя, группу или отдел. Вместе с идентификатором из [getEntityId](get-entity-id.md) тип помогает найти сам объект. Например, страницы настройки прав модуля `catalog` по типу и идентификатору находят пользователя, отдел или группу, чтобы показать их в списке.

Сигнатура метода в классе `Bitrix\Main\Access\AccessCode`:

```php
public function getEntityType(): string
```

## Возвращаемое значение

Метод возвращает значение одной из констант `TYPE_*` класса `AccessCode`, например `users` (`TYPE_USER`), `groups` (`TYPE_GROUP`) или `departments` (`TYPE_DEPARTMENT`). Таблица в разделе [Форматы кодов](index.md#formats) на странице класса показывает, какой префикс дает какой тип.

Если конструктор не распознал код, метод возвращает `other` (`TYPE_OTHER`).

## Особенности

- Несколько префиксов дают один тип, например `D` и `DR` — `departments`, `U` и `IU` — `users`, `SND` и `SNDR` — `structuredepartments`, `SNT` и `SNTR` — `structureteams`. Чтобы различить их, используйте [getEntityPrefix](get-entity-prefix.md).
- Для кодов с префиксом `SU` метод возвращает `other`, как и для нераспознанного кода. Чтобы отличить их, используйте [getSignature](get-signature.md). Для нераспознанного кода этот метод возвращает `null`.

## Примеры

**Пример.** Функция собирает идентификаторы пользователей из списка кодов доступа:

```php
<?php
use Bitrix\Main\Access\AccessCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function getUserIds(array $codes): array
{
    $userIds = [];
    foreach ($codes as $code)
    {
        $accessCode = new AccessCode($code);
        if ($accessCode->getEntityType() === AccessCode::TYPE_USER)
        {
            $userIds[] = $accessCode->getEntityId();
        }
    }

    return $userIds;
}

echo implode(', ', getUserIds(['U1', 'G2', 'IU5', 'DR15']));
```

Код выведет `1, 5`.

## Смотрите также

- [AccessCode::getEntityPrefix](get-entity-prefix.md)
- [AccessCode::getEntityId](get-entity-id.md)

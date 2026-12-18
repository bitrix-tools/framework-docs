---
title: Получить запрещенные типы для объекта UserFieldAccess::getRestrictedTypesForEntity
description: Метод UserFieldAccess::getRestrictedTypesForEntity возвращает коды типов полей, запрещенных для конкретного объекта ENTITY_ID.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::getRestrictedTypesForEntity` возвращает типы полей, которые нельзя использовать для конкретного объекта. Базовая реализация возвращает общий список из [getRestrictedTypes](get-restricted-types.md) и код объекта не учитывает.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function getRestrictedTypesForEntity(?string $entityId = null): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityId | `string` | Код объекта `ENTITY_ID`, для которого нужен список запрещенных типов. По умолчанию — `null`, тогда метод возвращает общий список |

## Возвращаемое значение

Массив кодов типов. Базовая реализация возвращает тот же список, что и [getRestrictedTypes](get-restricted-types.md).

## Особенности

Наследник может учитывать объект. В модуле `crm` метод снимает запрет с типа `resourcebooking` для объектов `CRM_LEAD` и `CRM_DEAL`, если бронирование ресурсов доступно и у портала есть соответствующее право. Если в текущих настройках выключен слайдер, метод добавляет к списку тип `money`.

## Примеры

**Пример.** Код запрашивает список с кодом объекта и без него:

```php
<?php
use Bitrix\Main\UserField\UserFieldAccess;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class UserFieldAccessDemo extends UserFieldAccess
{
    protected function getAvailableEntityIds(): array
    {
        return ['USER'];
    }
}

$access = new UserFieldAccessDemo(1);

echo implode(',', $access->getRestrictedTypesForEntity('CRM_DEAL')) . PHP_EOL;
echo implode(',', $access->getRestrictedTypesForEntity());
```

Код выведет:

```text
resourcebooking,mail_message,hlblock,string_formatted
resourcebooking,mail_message,hlblock,string_formatted
```

## Смотрите также

- [getRestrictedTypes](get-restricted-types.md)
- [canAdd](can-add.md)

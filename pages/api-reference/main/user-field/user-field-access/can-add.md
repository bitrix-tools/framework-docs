---
title: Проверить создание поля UserFieldAccess::canAdd
description: Метод UserFieldAccess::canAdd проверяет, что пользователь может создать пользовательское поле с указанным описанием.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::canAdd` проверяет, что пользователь может создать поле. Он смотрит на тип поля и на код объекта, к которому поле относится.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function canAdd(array $field): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| field\* | `array` | Описание нового поля с ключами `ENTITY_ID` и `USER_TYPE_ID` |

## Возвращаемое значение

`false`, если тип поля запрещен для объекта или код объекта не входит в список доступных. `true`, если оба условия выполнены.

## Особенности

Тип поля метод проверяет через [getRestrictedTypesForEntity](get-restricted-types-for-entity.md). Значение берется из ключа `USER_TYPE_ID`. Если ключа нет, запрет по типу не срабатывает.

Без ключа `ENTITY_ID` метод возвращает `false` даже для разрешенного типа поля.

## Примеры

**Пример.** Код проверяет три описания поля, допустимое, с чужим объектом и с запрещенным типом:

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

var_export($access->canAdd(['ENTITY_ID' => 'USER', 'USER_TYPE_ID' => 'string']));
echo PHP_EOL;
var_export($access->canAdd(['ENTITY_ID' => 'IBLOCK_1', 'USER_TYPE_ID' => 'string']));
echo PHP_EOL;
var_export($access->canAdd(['ENTITY_ID' => 'USER', 'USER_TYPE_ID' => 'hlblock']));
```

Код выведет:

```text
true
false
false
```

## Смотрите также

- [getRestrictedTypes](get-restricted-types.md)
- [getDefaultSettings](get-default-settings.md)
- [canUpdate](can-update.md)

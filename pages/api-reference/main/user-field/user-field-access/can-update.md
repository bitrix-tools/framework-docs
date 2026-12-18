---
title: Проверить изменение поля UserFieldAccess::canUpdate
description: Метод UserFieldAccess::canUpdate проверяет, что пользователь может изменить пользовательское поле с указанным идентификатором.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::canUpdate` проверяет, что пользователь может изменить поле. Базовая реализация повторяет проверку чтения.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function canUpdate(int $id): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Идентификатор поля, значение колонки `ID` таблицы пользовательских полей |

## Возвращаемое значение

Результат [canRead](can-read.md) для того же идентификатора.

## Особенности

Своей проверки у метода нет, он возвращает результат [canRead](can-read.md). Наследник может добавить условия, например модуль `crm` дополнительно требует право управлять полями и запрещает менять неизменяемые поля.

## Примеры

**Пример.** Код создает временное поле и проверяет изменение для него и для несуществующего идентификатора. В конце поле удаляется:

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

$entity = new CUserTypeEntity();
$fieldId = (int)$entity->Add([
    'ENTITY_ID' => 'USER',
    'FIELD_NAME' => 'UF_DEMO_ACCESS_CANUPDATE',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $access = new UserFieldAccessDemo(1);
    var_export($access->canUpdate($fieldId));
    echo PHP_EOL;
    var_export($access->canUpdate(999999999));
}
finally
{
    $entity->Delete($fieldId);
}
```

Код выведет:

```text
true
false
```

## Смотрите также

- [canRead](can-read.md)
- [canDelete](can-delete.md)

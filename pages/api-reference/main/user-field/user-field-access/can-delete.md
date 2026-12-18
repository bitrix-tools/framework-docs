---
title: Проверить удаление поля UserFieldAccess::canDelete
description: Метод UserFieldAccess::canDelete проверяет, что пользователь может удалить пользовательское поле с указанным идентификатором.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::canDelete` проверяет, что пользователь может удалить поле. Базовая реализация повторяет проверку изменения.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function canDelete(int $id): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Идентификатор поля, значение колонки `ID` таблицы пользовательских полей |

## Возвращаемое значение

Результат [canUpdate](can-update.md) для того же идентификатора.

## Особенности

Своей проверки у метода нет, он возвращает результат [canUpdate](can-update.md), а тот повторяет [canRead](can-read.md). Наследник может добавить условия, например модуль `crm` требует отдельное право удалять поля и не наследует проверки метода изменения.

## Примеры

**Пример.** Код создает временное поле и проверяет удаление для него и для несуществующего идентификатора. В конце поле удаляется:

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
    'FIELD_NAME' => 'UF_DEMO_ACCESS_CANDELETE',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $access = new UserFieldAccessDemo(1);
    var_export($access->canDelete($fieldId));
    echo PHP_EOL;
    var_export($access->canDelete(999999999));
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

- [canUpdate](can-update.md)
- [canRead](can-read.md)

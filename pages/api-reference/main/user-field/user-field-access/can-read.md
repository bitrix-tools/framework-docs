---
title: Проверить чтение поля UserFieldAccess::canRead
description: Метод UserFieldAccess::canRead проверяет, что пользовательское поле с указанным идентификатором доступно пользователю.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::canRead` проверяет, что поле с указанным идентификатором есть среди доступных объектов. Контроллер `Bitrix\Main\Controller\UserFieldConfig` вызывает его при чтении поля.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function canRead(int $id): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Идентификатор поля, значение колонки `ID` таблицы пользовательских полей |

## Возвращаемое значение

`true`, если фильтр по идентификатору не пуст и таблица содержит такую запись. `false`, если записи нет или фильтр после подготовки пуст.

## Особенности

Метод выполняет запрос `UserFieldTable::getCount` с фильтром `=ID`. Поэтому проверка учитывает обе стороны доступа, сам код объекта и идентификатор поля.

Пустой результат подготовки фильтра метод сразу превращает в `false`. Заменять `null` на пустой фильтр нельзя, иначе проверка прав обошлась бы без ограничения по объектам.

## Примеры

**Пример.** Код создает временное поле и проверяет чтение для него и для несуществующего идентификатора. В конце поле удаляется:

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
    'FIELD_NAME' => 'UF_DEMO_ACCESS_CANREAD',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $access = new UserFieldAccessDemo(1);
    var_export($access->canRead($fieldId));
    echo PHP_EOL;
    var_export($access->canRead(999999999));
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

- [canReadWithFilter](can-read-with-filter.md)
- [canUpdate](can-update.md)
- [canDelete](can-delete.md)

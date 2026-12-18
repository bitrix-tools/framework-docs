---
title: Сохранить права поля UserFieldPermissionTable::saveEntityConfiguration
description: Метод UserFieldPermissionTable::saveEntityConfiguration заменяет права пользовательского поля на переданные коды доступа. Прежние записи поля для типа объекта он удаляет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldPermissionTable::saveEntityConfiguration` сохраняет права пользовательского поля целиком. Метод находит поле по имени и типу объекта, удаляет прежние записи этого поля для типа объекта и записывает новые с разрешением `1`. Менеджер видимости полей CRM вызывает метод, чтобы сохранить настройки видимости поля.

Сигнатура метода в классе `Bitrix\Main\UserField\Access\Permission\UserFieldPermissionTable`:

```php
public static function saveEntityConfiguration(
    $accessCodes,
    string $fieldName,
    int $entityTypeId,
    string $permissionId,
    ?string $entityTypeName = null
): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| accessCodes\* | `array` или `false` | Задает коды доступа. Массив элементов с ключом `ID`, например `[['ID' => 'U1'], ['ID' => 'G2']]`. Значение `false` удаляет записи поля и не записывает новые |
| fieldName\* | `string` | Задает имя пользовательского поля, например `UF_GRATITUDE` |
| entityTypeId\* | `int` | Задает идентификатор типа объекта |
| permissionId\* | `string` | Задает идентификатор права, например `1` |
| entityTypeName | `string` или `null` | Задает код объекта `ENTITY_ID`, к которому привязано поле, например `BLOG_POST`. Если передан, метод ищет поле по имени и этому коду. По умолчанию — `null` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если поле не найдено, метод ничего не делает и не сообщает об ошибке.
- Метод удаляет все записи поля для типа объекта, а затем записывает новые. Повторный вызов с тем же полем заменяет прежние коды доступа.
- Записи создаются объектом `UserFieldPermission` с полями `ENTITY_TYPE_ID`, `USER_FIELD_ID`, `ACCESS_CODE` и `PERMISSION_ID`. Значение `VALUE` всегда `1`, другие значения прав метод не принимает.
- Метод не проверяет, есть ли переданные коды доступа в списке доступа пользователей.
- Метод не сбрасывает кеш. Менеджер видимости CRM вызывает после сохранения `cleanCache`, иначе модель продолжает работать со старыми правами из кеша.

## Примеры

**Пример.** Код сохраняет права поля двум кодам доступа, затем очищает их вызовом с `false` и пробует сохранить права несуществующему полю. Блок `finally` удаляет временные записи:

```php
<?php
use Bitrix\Main\UserField\Access\Permission\UserFieldPermissionTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entityTypeId = 999003;
$fieldName = 'UF_GRATITUDE';
$entityTypeName = 'BLOG_POST';

$countRows = static function () use ($entityTypeId)
{
    return UserFieldPermissionTable::getCount(['=ENTITY_TYPE_ID' => $entityTypeId]);
};

try
{
    echo 'До сохранения: ', $countRows(), "\n";

    UserFieldPermissionTable::saveEntityConfiguration(
        [['ID' => 'U1'], ['ID' => 'G2']],
        $fieldName,
        $entityTypeId,
        '1',
        $entityTypeName
    );
    echo 'После сохранения: ', $countRows(), "\n";

    UserFieldPermissionTable::saveEntityConfiguration(
        false,
        $fieldName,
        $entityTypeId,
        '1',
        $entityTypeName
    );
    echo 'После очистки: ', $countRows(), "\n";

    UserFieldPermissionTable::saveEntityConfiguration(
        [['ID' => 'U1']],
        'UF_UNKNOWN',
        $entityTypeId,
        '1',
        $entityTypeName
    );
    echo 'После неизвестного поля: ', $countRows(), "\n";
}
finally
{
    UserFieldPermissionTable::deleteList(['=ENTITY_TYPE_ID' => $entityTypeId]);
}
```

Код выведет:

```text
До сохранения: 0
После сохранения: 2
После очистки: 0
После неизвестного поля: 0
```

Для несуществующего поля метод ничего не записывает и ошибку не возвращает.

## Смотрите также

- [getUserFieldsAccessCodes](get-user-fields-access-codes.md)
- [UserFieldPermissionTable](index.md)

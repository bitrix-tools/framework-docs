---
title: Получить коды доступа к полям UserFieldPermissionTable::getUserFieldsAccessCodes
description: Метод UserFieldPermissionTable::getUserFieldsAccessCodes возвращает разрешенные коды доступа по всем полям типа объекта с именем поля и идентификатором пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldPermissionTable::getUserFieldsAccessCodes` возвращает записи прав типа объекта со значением `1`. Каждая строка содержит имя поля, код доступа, идентификатор пользователя и идентификатор поля. Менеджер видимости полей CRM вызывает метод, чтобы получить коды доступа по всем полям типа объекта сразу.

Сигнатура метода в классе `Bitrix\Main\UserField\Access\Permission\UserFieldPermissionTable`:

```php
public static function getUserFieldsAccessCodes(int $entityTypeID): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityTypeID\* | `int` | Задает идентификатор типа объекта, например тип объекта CRM |

## Возвращаемое значение

Массив строк. Поля строки:

#|
|| Ключ | Описание ||
|| FIELD_NAME<br>`string` | Имя пользовательского поля из связанной записи ||
|| ACCESS_CODE<br>`string` | Код доступа, например `U1` или `G2` ||
|| USER_ID<br>`int` | Идентификатор пользователя из связанной записи списка доступа ||
|| USER_FIELD_ID<br>`int` | Идентификатор пользовательского поля ||
|#

## Особенности

- Метод возвращает только разрешенные записи. Значение права сравнивается с приватной константой `PERMISSION_ALLOWED`, равной `1`.
- Строки без связанного пользовательского поля метод отбрасывает. Условие `whereNotNull('FIELD_NAME')` требует, чтобы имя поля нашлось.
- Связи присоединяются левым соединением, поэтому одна запись права с кодом группы дает столько строк, сколько записей с этим кодом в списке доступа пользователей.

## Примеры

**Пример.** Код записывает для поля разрешения двум кодам доступа и читает записи типа объекта. Блок `finally` удаляет временные записи:

```php
<?php
use Bitrix\Main\UserField\Access\Permission\UserFieldPermissionTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entityTypeId = 999001;
$userFieldId = 5;

try
{
    foreach (['U1', 'G2'] as $accessCode)
    {
        UserFieldPermissionTable::add([
            'ENTITY_TYPE_ID' => $entityTypeId,
            'USER_FIELD_ID' => $userFieldId,
            'ACCESS_CODE' => $accessCode,
            'PERMISSION_ID' => '1',
            'VALUE' => 1,
        ]);
    }

    print_r(UserFieldPermissionTable::getUserFieldsAccessCodes($entityTypeId));
}
finally
{
    UserFieldPermissionTable::deleteList(['=ENTITY_TYPE_ID' => $entityTypeId]);
}
```

Например, на установке с полем `UF_GRATITUDE` код выведет:

```text
Array
(
    [0] => Array
        (
            [FIELD_NAME] => UF_GRATITUDE
            [ACCESS_CODE] => U1
            [USER_ID] => 1
            [USER_FIELD_ID] => 5
        )

    [1] => Array
        (
            [FIELD_NAME] => UF_GRATITUDE
            [ACCESS_CODE] => G2
            [USER_ID] => 0
            [USER_FIELD_ID] => 5
        )

    [2] => Array
        (
            [FIELD_NAME] => UF_GRATITUDE
            [ACCESS_CODE] => G2
            [USER_ID] => 1
            [USER_FIELD_ID] => 5
        )

    [3] => Array
        (
            [FIELD_NAME] => UF_GRATITUDE
            [ACCESS_CODE] => G2
            [USER_ID] => 26
            [USER_FIELD_ID] => 5
        )

)
```

Код группы `G2` дал три строки, потому что с этим кодом в списке доступа связано три записи.

## Смотрите также

- [saveEntityConfiguration](save-entity-configuration.md)
- [UserFieldPermissionTable](index.md)

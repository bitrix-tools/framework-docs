---
title: Проверить запись права на поле UserFieldPermissionTable::validateRow
description: Метод UserFieldPermissionTable::validateRow проверяет, есть ли у родительского права запрет для того же поля и кода доступа, и возвращает false, если запрет найден.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldPermissionTable::validateRow` проверяет запись права на пользовательское поле. Метод ищет у того же поля и того же кода доступа запись родительского права со значением `0`. Методы `add` и `update` вызывают его через [checkFields](../../../../access/permission/access-permission-table/check-fields.md) родительского класса.

Сигнатура метода в классе `Bitrix\Main\UserField\Access\Permission\UserFieldPermissionTable`:

```php
public static function validateRow(array $data): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Задает значения полей записи. Метод читает `USER_FIELD_ID`, `ACCESS_CODE` и `PERMISSION_ID`, значение `VALUE` не использует |

## Возвращаемое значение

`true` — запрета родительского права нет. `false` — у того же поля и кода доступа найдена запись родительского права со значением `0`.

## Особенности

- В родительском классе метод объявлен `protected`, здесь `public`. Поэтому его можно вызвать до сохранения записи и получить результат проверки.
- Идентификатор права разбирает `PermissionDictionary::getParentsPath`. Для права без точки в идентификаторе, например `1`, метод получает `null` и возвращает `true`, не обращаясь к базе данных.
- Метод приводит код доступа к целому числу. Для кодов вида `U1` и `G2` приведение дает `0`, и в условие выборки попадает строка `'0'`. Запрет, записанный для реального кода доступа, метод не находит. Значение `false` метод вернет, только если в таблице есть запрет родителя с кодом доступа `0`.
- Условие по родительскому праву превращается в `LIKE` с точным значением пути. Метод проверяет только непосредственного родителя, права выше него не смотрит.
- Значение `VALUE` из массива `$data` метод не читает. В отличие от родительского метода, здесь нет раннего выхода для записи со значением `0`, поэтому найденный запрет родителя блокирует и запись самого запрета.

## Примеры

**Пример.** Код проверяет запись права `1.2` для кода доступа `U1`. Запрета родительского права у этого поля нет, поэтому метод возвращает `true`:

```php
<?php
use Bitrix\Main\UserField\Access\Permission\UserFieldPermissionTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$data = [
    'USER_FIELD_ID' => 5,
    'ACCESS_CODE' => 'U1',
    'PERMISSION_ID' => '1.2',
];

var_export(UserFieldPermissionTable::validateRow($data));
```

Код выведет:

```text
true
```

## Смотрите также

- [AccessPermissionTable::checkFields](../../../../access/permission/access-permission-table/check-fields.md)
- [UserFieldPermissionTable](index.md)

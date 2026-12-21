---
title: GroupTable — ORM-класс групп пользователей
description: Класс Bitrix\Main\GroupTable читает через ORM группы пользователей из таблицы b_group — название, активность, символьный код и политику безопасности.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `GroupTable` — ORM-класс таблицы `b_group`. Методы выборки `getList`, `getRow`, `query` и другие методы [DataManager](../orm/data/data-manager/index.md) читают группы: список активных групп, группу по идентификатору или символьному коду. Пример такой выборки — в разделе [Выбрать группы](../../../cms-basics/user-groups.md#select-groups).

Создает, изменяет и удаляет группы класс `CGroup` классического API: он проверяет поля, вызывает события и сбрасывает кеш. Подробнее — в разделе [API групп пользователей](../../../cms-basics/user-groups.md#api) статьи «Группы пользователей».

Группы «Администраторы» с `ID = 1` и «Все пользователи» с `ID = 2` — системные: `CGroup` не меняет у них активность и не удаляет их. Назначение групп описано в разделе [Системные группы](../../../cms-basics/user-groups.md#system-groups).

## Поля

### Основные поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор группы. Первичный ключ, значение назначается автоматически |
| `TIMESTAMP_X` | `DatetimeField` | Дата и время последнего изменения группы. По умолчанию — текущий момент |
| `ACTIVE` | `BooleanField` | Активность группы: `Y` — активна, `N` — нет. По умолчанию — `Y` |
| `C_SORT` | `IntegerField` | Порядок сортировки в списке групп. По умолчанию — `100` |
| `ANONYMOUS` | `BooleanField` | Признак группы всех посетителей, в том числе неавторизованных: `Y` или `N`. По умолчанию — `N` |
| `IS_SYSTEM` | `BooleanField` | Служебный признак группы: `Y` или `N`. По умолчанию — `Y` |
| `NAME` | `StringField` | Название группы. Обязательное поле |
| `DESCRIPTION` | `StringField` | Описание группы |
| `SECURITY_POLICY` | `TextField` | Политика безопасности группы — массив «код параметра — значение», сериализованный функцией `serialize()`. Параметры описаны в разделе [Задать политику безопасности группы](../../../cms-basics/user-groups.md#security-policy) |
| `STRING_ID` | `StringField` | Символьный код группы. Уникален среди групп |

Группа с признаком `ANONYMOUS = Y` — группа всех посетителей: метод [UserTable::getUserGroupIds](../user-table/get-user-group-ids.md) добавляет идентификаторы всех активных групп с этим признаком в список групп любого пользователя.

Уникальность `STRING_ID` проверяет метод `CGroup::CheckFields`: если код уже занят другой группой, методы `CGroup::Add` и `CGroup::Update` возвращают `false`.

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `USER_GROUP` | [UserGroupTable](../user-group-table/index.md) | Записи о членстве пользователей в этой группе, соединение `LEFT JOIN` |

Связь соединяет поле `ID` группы с полем `GROUP_ID` записи о членстве. Связанный класс объявляет обратную связь — поле `GROUP` в `UserGroupTable`.

**Пример.** Код выводит активные группы и число записей о членстве в каждой из них. Связь `USER_GROUP` соединяет группы с записями о членстве, поле `USERS_COUNT` считает эти записи:

```php
<?php
use Bitrix\Main\GroupTable;
use Bitrix\Main\ORM\Fields\ExpressionField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$groups = GroupTable::getList([
    'select' => ['ID', 'NAME', 'USERS_COUNT'],
    'runtime' => [
        new ExpressionField('USERS_COUNT', 'COUNT(%s)', ['USER_GROUP.USER_ID']),
    ],
    'filter' => ['=ACTIVE' => 'Y'],
    'order' => ['ID' => 'ASC'],
])->fetchAll();

foreach ($groups as $group)
{
    echo $group['ID'] . '. ' . $group['NAME'] . ': ' . $group['USERS_COUNT'] . PHP_EOL;
}
```

Например:

```text
1. Администраторы: 1
2. Все пользователи (в том числе неавторизованные): 0
3. Пользователи, имеющие право голосовать за рейтинг: 26
4. Пользователи имеющие право голосовать за авторитет: 26
5. Почтовые пользователи: 0
6. Зарегистрированные пользователи: 0
7. Администраторы интернет-магазина: 0
8. Контент-редакторы: 1
```

## Особенности

Методы записи `GroupTable::add`, `update` и `delete` меняют только строку таблицы `b_group`. Проверки полей, события и сброс кеша выполняет `CGroup`:

-  `CGroup::Add` проверяет поля методом `CheckFields`, вызывает событие `OnBeforeGroupAdd`, записывает строку через `GroupTable::add`, добавляет участников из ключа `USER_ID`, вызывает событие `OnAfterGroupAdd` и пишет запись в журнал событий, если включена опция `event_log_group_edit`;

-  `CGroup::Update` при изменении поля `ACTIVE` пересчитывает коды доступа группы методом `CGroupAuthProvider::RecalculateForGroup`, записывает строку через `GroupTable::update` и очищает кеш соединения групп с модулями методом `ModuleGroupTable::cleanCache`;

-  `CGroup::Delete` удаляет права группы методом `CMain::DelGroupRight`, пересчитывает коды доступа, удаляет записи о членстве методом `deleteByFilter` таблицы `UserGroupTable`, очищает кеш групп пользователя методом `CUser::clearUserGroupCache` и только после этого удаляет строку через `GroupTable::delete`.

Для системных групп `CGroup` ограничивает изменения: метод `CGroup::Update` не меняет поле `ACTIVE` у групп `1` и `2`, метод `CGroup::Delete` эти группы не удаляет и возвращает `false`.

При добавлении строки ORM подставляет в поле `TIMESTAMP_X` текущее время, если поле не передано.

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md). Своих методов, кроме описания таблицы в `getTableName` и `getMap`, класс не объявляет.

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Примеры

**Пример.** Код выводит идентификаторы, названия и символьные коды активных групп:

```php
<?php
use Bitrix\Main\GroupTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$groups = GroupTable::getList([
    'select' => ['ID', 'NAME', 'STRING_ID'],
    'filter' => ['=ACTIVE' => 'Y'],
    'order' => ['C_SORT' => 'ASC', 'ID' => 'ASC'],
])->fetchAll();

foreach ($groups as $group)
{
    echo $group['ID'] . '. ' . $group['NAME'];
    if ($group['STRING_ID'])
    {
        echo ' (' . $group['STRING_ID'] . ')';
    }
    echo PHP_EOL;
}
```

Например:

```text
1. Администраторы
2. Все пользователи (в том числе неавторизованные)
3. Пользователи, имеющие право голосовать за рейтинг (RATING_VOTE)
6. Зарегистрированные пользователи (REGISTERED_USERS)
4. Пользователи имеющие право голосовать за авторитет (RATING_VOTE_AUTHORITY)
7. Администраторы интернет-магазина (sale_administrator)
5. Почтовые пользователи (MAIL_INVITED)
8. Контент-редакторы (content_editor)
```

## Смотрите также

- [Группы пользователей](../../../cms-basics/user-groups.md#api)
- [UserGroupTable](../user-group-table/index.md)
- [UserTable](../user-table/index.md)
- [UserTable::getUserGroupIds](../user-table/get-user-group-ids.md)
- [UserAccessTable](../user-access-table/index.md)

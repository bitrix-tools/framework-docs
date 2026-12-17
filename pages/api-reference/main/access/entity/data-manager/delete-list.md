---
title: Удалить записи по фильтру DataManager::deleteList
description: Метод deleteList класса Bitrix\Main\Access\Entity\DataManager удаляет записи ORM-класса по фильтру одним запросом DELETE без событий ORM и без очистки кеша.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `deleteList` удаляет записи таблицы, которые подходят под фильтр. Условие `WHERE` строит [Query::buildFilterSql](../../../orm/query/query/index.md) из массива в том же формате, что передают в ключ `filter` метода [DataManager::getList](../../../orm/data/data-manager/get-list.md).

Сигнатура метода в классе `Bitrix\Main\Access\Entity\DataManager`:

```php
public static function deleteList(array $filter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter\* | `array` | Задает условие удаления. Массив в формате ключа `filter` метода [DataManager::getList](../../../orm/data/data-manager/get-list.md), например `['<QTY' => 5]` или `['=ROLE_ID' => 3, '=PERMISSION_ID' => '1.2']` |

## Возвращаемое значение

Метод возвращает результат запроса — объект `Bitrix\Main\DB\Result` или его наследник для текущей СУБД, например `Bitrix\Main\DB\MysqliResult`. Тип возврата в сигнатуре не объявлен.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос. Так завершается вызов с пустым фильтром и фильтр по полю связи |
| `Bitrix\Main\SystemException` | Фильтр называет поле, которого нет в ORM-классе |

## Особенности

- Метод не отправляет события ORM `OnBeforeDelete`, `OnDelete` и `OnAfterDelete` и не вызывает одноименные обработчики наследника. В теле метода один вызов — `$connection->query`.
- Метод не очищает кеш выборок класса и не удаляет значения пользовательских полей у удаленных записей.
- Условие `WHERE` ссылается на таблицу по ее имени, а не по короткому псевдониму: `buildFilterSql` задает псевдоним базовой таблицы равным имени таблицы. Поэтому условие выглядит так: `` `cowork_access_list`.`QTY` < 5 ``.
- Пустой фильтр не удаляет все записи. Для пустого массива `buildFilterSql` возвращает пустую часть `WHERE`, и получается запрос `DELETE FROM <таблица> WHERE` — база данных отклоняет его с `SqlQueryException`.
- Фильтр по полю связи, например `['=PARENT.CODE' => 'drop']`, тоже завершается `SqlQueryException`: условие ссылается на псевдоним присоединенной таблицы, а запрос `DELETE` ее не присоединяет. Записи при этом остаются на месте.

## Примеры

**Пример.** Код объявляет наследника `DataManager` со своей таблицей, добавляет четыре записи и удаляет те, у которых количество меньше пяти. Затем код вызывает метод с пустым фильтром и перехватывает исключение. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Access\Entity\DataManager;
use Bitrix\Main\Application;
use Bitrix\Main\DB\SqlQueryException;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class CoworkAccessListTable extends DataManager
{
    public static function getTableName()
    {
        return 'cowork_access_list';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('CODE'),
            new IntegerField('QTY'),
        ];
    }
}

CoworkAccessListTable::getEntity()->createDbTable();

try
{
    foreach (['g' => 1, 'kg' => 4, 'lb' => 12, 'oz' => 30] as $code => $qty)
    {
        CoworkAccessListTable::add(['CODE' => $code, 'QTY' => $qty]);
    }

    CoworkAccessListTable::deleteList(['<QTY' => 5]);

    $rows = CoworkAccessListTable::getList([
        'select' => ['CODE'],
        'order' => ['CODE' => 'ASC'],
    ])->fetchAll();
    echo implode(', ', array_column($rows, 'CODE')) . "\n";

    try
    {
        CoworkAccessListTable::deleteList([]);
    }
    catch (SqlQueryException $e)
    {
        echo get_class($e);
    }
}
finally
{
    Application::getConnection()->dropTable(CoworkAccessListTable::getTableName());
}
```

Код выведет:

```text
lb, oz
Bitrix\Main\DB\SqlQueryException
```

**Пример.** Второй код объявляет класс со связью `Reference` на вторую временную таблицу и удаляет записи по полю связи. Запрос завершается исключением, а число записей не меняется:

```php
<?php
use Bitrix\Main\Access\Entity\DataManager as AccessDataManager;
use Bitrix\Main\Application;
use Bitrix\Main\DB\SqlQueryException;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Query\Join;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class CoworkListGroupTable extends DataManager
{
    public static function getTableName()
    {
        return 'cowork_access_list_group';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('CODE'),
        ];
    }
}

class CoworkListItemTable extends AccessDataManager
{
    public static function getTableName()
    {
        return 'cowork_access_list_item';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new IntegerField('GROUP_ID'),
            (new Reference('GROUP', CoworkListGroupTable::class, Join::on('this.GROUP_ID', 'ref.ID'))),
        ];
    }
}

CoworkListGroupTable::getEntity()->createDbTable();
CoworkListItemTable::getEntity()->createDbTable();

try
{
    CoworkListGroupTable::add(['CODE' => 'keep']);
    CoworkListGroupTable::add(['CODE' => 'drop']);
    CoworkListItemTable::add(['GROUP_ID' => 1]);
    CoworkListItemTable::add(['GROUP_ID' => 2]);

    echo 'before: ' . CoworkListItemTable::getCount() . "\n";

    try
    {
        CoworkListItemTable::deleteList(['=GROUP.CODE' => 'drop']);
        echo "deleted\n";
    }
    catch (SqlQueryException $e)
    {
        echo 'exception: ' . $e->getMessage() . "\n";
    }

    echo 'after: ' . CoworkListItemTable::getCount() . "\n";
}
finally
{
    Application::getConnection()->dropTable(CoworkListItemTable::getTableName());
    Application::getConnection()->dropTable(CoworkListGroupTable::getTableName());
}
```

Код выведет:

```text
before: 2
exception: Mysql query error: (1054) Unknown column 'cowork_access_list_item_group.CODE' in 'where clause'
after: 2
```

## Смотрите также

- [DataManager](../../../orm/data/data-manager/index.md)
- [DataManager::delete](../../../orm/data/data-manager/delete.md)
- [DataManager::getList](../../../orm/data/data-manager/get-list.md)
- [DeleteByFilterTrait](../../../orm/data/internal/delete-by-filter-trait/index.md)
- [RoleUtil::deleteRole](../../role/role-util/delete-role.md)

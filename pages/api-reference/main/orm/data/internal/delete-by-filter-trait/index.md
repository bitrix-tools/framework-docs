---
title: DeleteByFilterTrait — удаление записей ORM по фильтру
description: Трейт Bitrix\Main\ORM\Data\Internal\DeleteByFilterTrait добавляет ORM-классу метод deleteByFilter, который удаляет записи по фильтру одним запросом без событий ORM.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Data\Internal`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Трейт `DeleteByFilterTrait` подключают в наследника [DataManager](../../data-manager/index.md), чтобы удалять сразу много записей по условию. Метод [deleteByFilter](delete-by-filter.md) строит из фильтра условие `WHERE` и выполняет один запрос `DELETE`.

В отличие от `deleteByFilter`, метод [DataManager::delete](../../data-manager/delete.md) удаляет одну запись по первичному ключу, отправляет события ORM и удаляет значения пользовательских полей. Трейт подходит для служебных таблиц, у которых нет обработчиков событий и пользовательских полей, например журналов и временных кодов.

В модуле `main` трейт подключают, например, классы `Bitrix\Main\Authentication\Internal\UserAuthCodeTable`, `Bitrix\Main\Authentication\Internal\UserStoredAuthTable` и `Bitrix\Main\Composite\Internals\Model\PageTable`.

## Методы трейта

| Метод | Описание | С версии |
| --- | --- | --- |
| [deleteByFilter](delete-by-filter.md) | Удаляет записи, которые подходят под фильтр | |

## Что можно переопределить {#override}

Трейт объявляет пустой метод `protected static function onBeforeDeleteByFilter(string $where)`. Метод `deleteByFilter` вызывает его перед запросом `DELETE` и передает готовое условие SQL вместе с ключевым словом `where`. Вывод примера ниже показывает, как выглядит условие.

Переопределите метод в своем классе, чтобы удалить связанные записи по тому же условию. Так делают классы `Bitrix\Main\Authentication\Internal\UserDeviceTable` и `Bitrix\Main\UserProfileHistoryTable`. Перед удалением своих записей они удаляют записи дочерних таблиц.

**Пример.** Класс подключает трейт и выводит условие перед удалением. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Data\Internal\DeleteByFilterTrait;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoStockTable extends DataManager
{
    use DeleteByFilterTrait;

    public static function getTableName()
    {
        return 'demo_api_stock';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('CODE'),
            new IntegerField('QTY'),
        ];
    }

    protected static function onBeforeDeleteByFilter(string $where)
    {
        echo 'Condition:' . $where . "\n";
    }
}

DemoStockTable::getEntity()->createDbTable();

try
{
    DemoStockTable::add(['CODE' => 'kg', 'QTY' => 0]);
    DemoStockTable::add(['CODE' => 'lb', 'QTY' => 12]);

    DemoStockTable::deleteByFilter(['<QTY' => 5]);

    echo 'Rows left: ' . DemoStockTable::getCount();
}
finally
{
    Application::getConnection()->dropTable(DemoStockTable::getTableName());
}
```

Код выведет:

```text
Condition: where `demo_api_stock`.`QTY` < 5
Rows left: 1
```

## Смотрите также

- [DataManager::delete](../../data-manager/delete.md)
- [Query::filter](../../../query/query/filter.md)
- [ConditionTree](../../../query/filter/condition-tree/index.md)

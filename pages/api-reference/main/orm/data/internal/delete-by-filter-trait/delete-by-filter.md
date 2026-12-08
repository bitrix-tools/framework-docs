---
title: Удалить записи по фильтру DeleteByFilterTrait::deleteByFilter
description: Метод deleteByFilter из трейта DeleteByFilterTrait удаляет записи ORM-класса по фильтру одним запросом DELETE без событий ORM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `deleteByFilter` удаляет записи ORM-класса, которые подходят под фильтр. Он строит из фильтра условие `WHERE`, выполняет один запрос `DELETE` и очищает кеш выборок класса. Метод есть у класса, который подключил трейт [DeleteByFilterTrait](index.md).

Сигнатура метода в трейте `Bitrix\Main\ORM\Data\Internal\DeleteByFilterTrait`:

```php
public static function deleteByFilter(array|Query\Filter\ConditionTree $filter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter\* | `array`, `Bitrix\Main\ORM\Query\Filter\ConditionTree` | Задает условие удаления. Массив — в формате ключа `filter` метода [DataManager::getList](../../data-manager/get-list.md), например `['<QTY' => 5]`. Объект — условие, которое вернул [Query::filter](../../../query/query/filter.md), например `Query::filter()->where('CODE', 'oz')` |

## Возвращаемое значение

Метод ничего не возвращает, в том числе число удаленных записей.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Фильтр пустой. Удалить все записи этим методом нельзя |
| `Bitrix\Main\SystemException` | Фильтр содержит поле, которого нет в ORM-классе |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос, например, если фильтр ссылается на поле связанного класса |

## Особенности

- Метод не отправляет события ORM `OnBeforeDelete`, `OnDelete` и `OnAfterDelete` и не вызывает их статические обработчики в классе.
- Метод не удаляет значения пользовательских полей у удаленных записей.
- Запрос `DELETE` не присоединяет связанные таблицы. Фильтр по полю связи, например `['=LANG.ACTIVE' => 'Y']`, завершится ошибкой базы данных. Фильтруйте по полям самого класса.
- Перед запросом метод вызывает `onBeforeDeleteByFilter`. Класс может переопределить его, чтобы удалить связанные записи. Подробнее — на странице [DeleteByFilterTrait](index.md#что-можно-переопределить).
- Если ни одна запись не подходит под фильтр, метод завершается без ошибки.

## Примеры

**Пример.** Код удаляет позиции с остатком меньше пяти, затем позицию с кодом `oz` и пробует вызвать метод с пустым фильтром. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ArgumentException;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Data\Internal\DeleteByFilterTrait;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Query\Query;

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
}

DemoStockTable::getEntity()->createDbTable();

try
{
    foreach (['g' => 1, 'kg' => 4, 'lb' => 12, 'oz' => 30] as $code => $qty)
    {
        DemoStockTable::add(['CODE' => $code, 'QTY' => $qty]);
    }

    DemoStockTable::deleteByFilter(['<QTY' => 5]);
    DemoStockTable::deleteByFilter(Query::filter()->where('CODE', 'oz'));

    $codes = array_column(DemoStockTable::getList(['select' => ['CODE']])->fetchAll(), 'CODE');
    echo implode(', ', $codes) . "\n";

    try
    {
        DemoStockTable::deleteByFilter([]);
    }
    catch (ArgumentException $e)
    {
        echo $e->getMessage();
    }
}
finally
{
    Application::getConnection()->dropTable(DemoStockTable::getTableName());
}
```

Код выведет:

```text
lb
Deleting by empty filter is not allowed, use truncate (demo_api_stock).
```

## Смотрите также

- [DataManager::delete](../../data-manager/delete.md)
- [DataManager::getList](../../data-manager/get-list.md)
- [Query::filter](../../../query/query/filter.md)

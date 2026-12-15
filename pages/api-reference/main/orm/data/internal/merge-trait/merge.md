---
title: Добавить или изменить запись MergeTrait::merge
description: Метод merge из трейта MergeTrait добавляет запись одним запросом INSERT, а если запись с таким ключом уже есть — изменяет ее. Метод не отправляет события ORM и не проверяет поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `merge` добавляет запись в таблицу ORM-класса, а если запись с таким же уникальным ключом уже есть — изменяет ее. Он строит запрос методом [SqlHelper::prepareMerge](../../../../db/sql-helper/prepare-merge.md), выполняет его и очищает кеш выборок класса. Метод есть у класса, который подключил трейт [MergeTrait](index.md).

Сигнатура метода в трейте `Bitrix\Main\ORM\Data\Internal\MergeTrait`:

```php
public static function merge(array $insertFields, array $updateFields, ?array $uniqueFields = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| insertFields\* | `array` | Задает значения новой записи в виде `имя колонки => значение` |
| updateFields\* | `array` | Задает значения, которые метод запишет в существующую запись, в виде `имя колонки => значение`. Значение может быть объектом [SqlExpression](../../../../db/sql-expression/index.md), например `new SqlExpression('?# + ?i', 'QTY', 3)` |
| uniqueFields | `array`, `null` | Задает колонки уникального ключа, по которому база данных ищет существующую запись. По умолчанию — `null`, тогда метод берет поля первичного ключа ORM-класса |

Ключи массивов — имена колонок таблицы, регистр не важен. Метод экранирует значения и преобразует их по типам колонок таблицы.

## Возвращаемое значение

Метод ничего не возвращает. Он не сообщает, добавил он запись или изменил.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\DB\SqlQueryException` | Таблицы нет или база данных отклонила запрос |
| `Bitrix\Main\ArgumentException` | Для колонки даты и времени передали непустое значение, но не объект `Bitrix\Main\Type\Date` |
| `\Error` | Для колонки даты без времени передали непустое значение, но не объект `Bitrix\Main\Type\Date` |
| `ValueError` | В MySQL массив `insertFields` или `updateFields` не содержит ни одной колонки таблицы. Метод передает драйверу пустой запрос |

## Особенности

- Метод не отправляет события ORM, не проверяет обязательные поля и валидаторы и не сохраняет пользовательские поля.
- Метод пропускает колонку, которой нет в таблице, и вызывает `trigger_error` с уровнем `E_USER_WARNING`.
- В MySQL метод строит запрос `INSERT ... ON DUPLICATE KEY UPDATE` и не использует `uniqueFields`. Запрос изменяет запись, если совпал любой уникальный индекс таблицы, а не только колонки из `uniqueFields`.
- В PostgreSQL метод строит запрос `INSERT ... ON CONFLICT (колонки uniqueFields) DO UPDATE SET ...`. Если `uniqueFields` не задан, метод подставляет в запрос имена полей первичного ключа ORM-класса как имена колонок.
- Чтобы узнать, добавил запрос запись или изменил, сразу после `merge` вызовите [Connection::getAffectedRowsCount](../../../../db/connection/get-affected-rows-count.md). В MySQL метод вернет `1` после добавления записи, `2` после изменения и `0`, если запись уже была и значения в ней не изменились.

## Примеры

**Пример.** Код дважды учитывает остаток единицы измерения `kg`. Первый вызов добавляет запись, второй увеличивает остаток выражением `SqlExpression`. После каждого вызова код выводит число строк, которые обработал запрос. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\DB\SqlExpression;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Data\Internal\MergeTrait;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoStockTable extends DataManager
{
    use MergeTrait;

    public static function getTableName()
    {
        return 'demo_api_stock';
    }

    public static function getMap()
    {
        return [
            (new StringField('CODE'))->configurePrimary(),
            new IntegerField('QTY'),
        ];
    }
}

DemoStockTable::getEntity()->createDbTable();

try
{
    $connection = Application::getConnection();

    foreach ([5, 3] as $qty)
    {
        DemoStockTable::merge(
            ['CODE' => 'kg', 'QTY' => $qty],
            ['QTY' => new SqlExpression('?# + ?i', 'QTY', $qty)]
        );
        echo 'Affected: ' . $connection->getAffectedRowsCount() . "\n";
    }

    $row = DemoStockTable::getRowById('kg');
    echo $row['CODE'] . ': ' . $row['QTY'];
}
finally
{
    Application::getConnection()->dropTable(DemoStockTable::getTableName());
}
```

На сайте с MySQL код выведет:

```text
Affected: 1
Affected: 2
kg: 8
```

## Смотрите также

- [SqlHelper::prepareMerge](../../../../db/sql-helper/prepare-merge.md)
- [DataManager::add](../../data-manager/add.md)
- [DataManager::update](../../data-manager/update.md)

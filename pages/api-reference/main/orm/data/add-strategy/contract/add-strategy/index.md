---
title: AddStrategy — стратегия добавления строк ORM-класса
description: 'Интерфейс Bitrix\Main\ORM\Data\AddStrategy\Contract\AddStrategy описывает, как DataManager записывает в таблицу подготовленные строки — обычным INSERT, INSERT IGNORE или с изменением существующей строки.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Data\AddStrategy\Contract`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `AddStrategy` описывает последний шаг добавления записи — запрос к базе данных. Методы [DataManager::add](../../../data-manager/add.md) и [DataManager::addMulti](../../../data-manager/add-multi.md) сами отправляют события, проверяют поля и применяют модификаторы. Затем они передают стратегии готовые строки. Одна строка уходит в метод [add](add.md), несколько — в метод [addMulti](add-multi.md).

ORM-класс сам выбирает стратегию. По умолчанию класс `DataManager` берет стратегию `Insert` — обычный запрос `INSERT`. Есть три способа изменить, как ORM-класс добавляет строки:

- Подключить трейт [AddInsertIgnoreTrait](../../trait/add-insert-ignore-trait/index.md) или [AddMergeTrait](../../trait/add-merge-trait/index.md). Трейт добавляет отдельные методы, а метод `add` остается обычным.
- Подключить трейт `InsertIgnoreByDefaultTrait` или `MergeByDefaultTrait` из пространства имен `Bitrix\Main\ORM\Data\AddStrategy\Trait`. Трейт меняет стратегию самого метода `add`.
- Переопределить в ORM-классе защищенный статический метод `getAddStrategy(): AddStrategy` и вернуть свою стратегию.

Напишите свою стратегию, если нужно изменить строки перед записью или записать их особым запросом. Например, модуль `rest` оборачивает стратегию `Merge` и добавляет в каждую строку недостающую колонку.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [add](add.md) | Записывает в таблицу одну строку | |
| [addMulti](add-multi.md) | Записывает в таблицу несколько строк | |

## Реализации {#implementations}

Классы реализаций находятся в пространстве имен `Bitrix\Main\ORM\Data\AddStrategy`. Все три класса финальные (`final`). Конструктор каждого класса принимает объект `Bitrix\Main\ORM\Entity`.

| Класс | Запрос | Когда строка с таким ключом уже есть |
| --- | --- | --- |
| `Insert` | `INSERT` | База данных отклоняет запрос, и метод выбрасывает `Bitrix\Main\DB\SqlQueryException` |
| `InsertIgnore` | В MySQL — `INSERT IGNORE`, в PostgreSQL — `INSERT ... ON CONFLICT DO NOTHING` | Строка остается без изменений |
| `Merge` | В MySQL — `INSERT ... ON DUPLICATE KEY UPDATE`, в PostgreSQL — `INSERT ... ON CONFLICT (колонки ключа) DO UPDATE` | Метод записывает в строку новые значения переданных колонок, кроме колонок уникального ключа |

Конструкторы классов `InsertIgnore` и `Merge` принимают вторым аргументом массив имен полей уникального ключа. По умолчанию — `null`. Тогда стратегия берет поля первичного ключа. Стратегия поддерживает два варианта ключа:

- поля ключа совпадают с полями первичного ключа,
- первичный ключ — одно поле с автоинкрементом, и поля ключа его не содержат. Например, `ID` с автоинкрементом и уникальный ключ по `CODE`.

Для другого набора полей конструктор выбрасывает `Bitrix\Main\NotSupportedException`. Если поля ключа не совпадают с первичным ключом, создайте по ним уникальный индекс в таблице. Метод `Entity::createDbTable` создает только первичный ключ.

## Результат стратегии {#result}

Методы возвращают объекты из пространства имен `Bitrix\Main\ORM\Data\AddStrategy`. У объектов два публичных свойства только для чтения:

| Класс | Свойство | Описание |
| --- | --- | --- |
| `AddedData` | `id` | Содержит значение автоинкремента добавленной строки, тип `int`. Если стратегия не знает значения, свойство равно `0` |
| `AddedData` | `isDBChanged` | Равно `true`, если запрос изменил таблицу. По умолчанию — `true` |
| `AddedMultiData` | `isDBChanged` | Равно `true`, если запрос изменил таблицу. По умолчанию — `true` |

По свойству `isDBChanged` класс `DataManager` решает, очищать ли кеш выборок ORM-класса. Значение зависит от СУБД, поэтому не определяйте по нему, добавил ли запрос строку.

## Примеры

**Пример.** Стратегия `DemoTraceStrategy` выводит, какой метод вызвал `DataManager`, и передает строки стратегии `Insert`. ORM-класс временной таблицы возвращает эту стратегию из метода `getAddStrategy`. Код добавляет одну запись методом `add` и две записи методом `addMulti`. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\AddStrategy\AddedData;
use Bitrix\Main\ORM\Data\AddStrategy\AddedMultiData;
use Bitrix\Main\ORM\Data\AddStrategy\Contract\AddStrategy;
use Bitrix\Main\ORM\Data\AddStrategy\Insert;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Entity;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoTraceStrategy implements AddStrategy
{
    private Insert $insert;

    public function __construct(Entity $entity)
    {
        $this->insert = new Insert($entity);
    }

    public function add(array $dbFields): AddedData
    {
        echo 'add: ' . implode(', ', array_keys($dbFields)) . "\n";

        return $this->insert->add($dbFields);
    }

    public function addMulti(array $multiDbFields): AddedMultiData
    {
        echo 'addMulti: ' . count($multiDbFields) . " rows\n";

        return $this->insert->addMulti($multiDbFields);
    }
}

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('CODE'),
        ];
    }

    protected static function getAddStrategy(): AddStrategy
    {
        return new DemoTraceStrategy(static::getEntity());
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    DemoUnitTable::add(['CODE' => 'kg']);
    DemoUnitTable::addMulti([['CODE' => 'g'], ['CODE' => 't']], true);

    echo 'Rows: ' . DemoUnitTable::getCount();
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
add: CODE
addMulti: 2 rows
Rows: 3
```

## Смотрите также

- [DataManager::add](../../../data-manager/add.md)
- [DataManager::addMulti](../../../data-manager/add-multi.md)
- [AddMergeTrait](../../trait/add-merge-trait/index.md)
- [AddInsertIgnoreTrait](../../trait/add-insert-ignore-trait/index.md)

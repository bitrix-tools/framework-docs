---
title: MergeTrait — добавление или изменение записи ORM одним запросом
description: Трейт Bitrix\Main\ORM\Data\Internal\MergeTrait добавляет ORM-классу метод merge, который добавляет запись или изменяет существующую одним запросом без событий ORM.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Data\Internal`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Трейт `MergeTrait` подключают в наследника [DataManager](../../data-manager/index.md), чтобы записывать данные без предварительной выборки. Метод [merge](merge.md) одним запросом добавляет запись, если ее нет, или изменяет, если запись с таким ключом уже есть. В MySQL метод строит запрос `INSERT ... ON DUPLICATE KEY UPDATE`, в PostgreSQL — `INSERT ... ON CONFLICT ... DO UPDATE`.

В отличие от пары [DataManager::add](../../data-manager/add.md) и [DataManager::update](../../data-manager/update.md), метод `merge` не отправляет события ORM, не проверяет поля и не возвращает результат. Трейт подходит для служебных таблиц без обработчиков событий, например справочников и счетчиков.

В модуле `main` трейт подключают, например, классы `Bitrix\Main\Service\GeoIp\Internal\GeonameTable` и `Bitrix\Main\File\Internal\FileDuplicateTable`. Через трейт класс `GeonameTable` добавляет название места на новом языке или заменяет старое.

## Методы трейта

| Метод | Описание | С версии |
| --- | --- | --- |
| [merge](merge.md) | Добавляет запись или изменяет существующую | |

**Пример.** Код сохраняет название единицы измерения дважды. Первый вызов добавляет запись, второй заменяет название. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Data\Internal\MergeTrait;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitNameTable extends DataManager
{
    use MergeTrait;

    public static function getTableName()
    {
        return 'demo_api_unit_names';
    }

    public static function getMap()
    {
        return [
            (new StringField('CODE'))->configurePrimary(),
            (new StringField('LANGUAGE_ID'))->configurePrimary(),
            new StringField('NAME'),
        ];
    }
}

DemoUnitNameTable::getEntity()->createDbTable();

try
{
    foreach (['Kilo', 'Kilogram'] as $name)
    {
        DemoUnitNameTable::merge(
            ['CODE' => 'kg', 'LANGUAGE_ID' => 'en', 'NAME' => $name],
            ['NAME' => $name]
        );
    }

    $rows = DemoUnitNameTable::getList()->fetchAll();
    echo count($rows) . ' ' . $rows[0]['NAME'];
}
finally
{
    Application::getConnection()->dropTable(DemoUnitNameTable::getTableName());
}
```

Код выведет `1 Kilogram`.

## Смотрите также

- [SqlHelper::prepareMerge](../../../../db/sql-helper/prepare-merge.md)
- [DeleteByFilterTrait](../delete-by-filter-trait/index.md)
- [DataManager::add](../../data-manager/add.md)

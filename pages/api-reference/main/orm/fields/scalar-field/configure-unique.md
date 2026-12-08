---
title: Отметить поле уникальным ScalarField::configureUnique
description: Метод ScalarField::configureUnique отмечает поле уникальным. По этой отметке Entity::createDbTable создает уникальный индекс, а ORM при записи уникальность не проверяет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::configureUnique` отмечает поле уникальным. Метод [Entity::createDbTable](../../entity/create-db-table.md) создает уникальный индекс для каждого такого поля. Методы `add` и `update` не проверяют уникальность. Если индекс есть, база данных отклоняет повтор значения.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function configureUnique($value = true)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | `bool` | Отмечает поле уникальным при `true` и снимает отметку при `false`. Метод приводит значение к `bool`. По умолчанию — `true` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Индекс получает имя поля, и колонку в индексе метод `createDbTable` тоже указывает по имени поля.
- Если у уникального поля задано другое имя колонки через [configureColumnName](configure-column-name.md), запрос `CREATE UNIQUE INDEX` ссылается на несуществующую колонку. Метод `createDbTable` создает таблицу, но на создании индекса выбрасывает исключение `Bitrix\Main\DB\SqlQueryException`. Для такого поля создайте индекс сами методом [Connection::createIndex](../../../db/connection/create-index.md).
- Если запись нарушает уникальный индекс, `add` и `update` выбрасывают `Bitrix\Main\DB\DuplicateEntryException` — наследника `Bitrix\Main\DB\SqlQueryException`.

## Примеры

**Пример.** Код описывает уникальное поле `CODE` и выводит запросы, которые выполнит `createDbTable`. Таблицу код не создает:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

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
            (new StringField('CODE'))->configureUnique(),
        ];
    }
}

foreach (DemoUnitTable::getEntity()->compileDbTableStructureDump() as $sql)
{
    echo $sql . "\n";
}
```

На соединении без параметра `engine` код выведет:

```text
CREATE TABLE IF NOT EXISTS `demo_api_units` (`ID` int NOT NULL AUTO_INCREMENT, `CODE` varchar(255) NOT NULL, PRIMARY KEY(`ID`))
CREATE UNIQUE INDEX `CODE` ON `demo_api_units` (`CODE`)
```

## Смотрите также

- [ScalarField::isUnique](is-unique.md)
- [Entity::createDbTable](../../entity/create-db-table.md)
- [Entity::compileDbTableStructureDump](../../entity/compile-db-table-structure-dump.md)

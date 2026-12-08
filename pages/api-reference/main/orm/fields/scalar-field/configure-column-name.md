---
title: Задать имя колонки ScalarField::configureColumnName
description: Метод ScalarField::configureColumnName задает имя колонки в таблице, если оно отличается от имени поля в getMap. В коде ORM поле остается под своим именем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::configureColumnName` задает имя колонки в таблице. Его вызывают, когда имя колонки отличается от имени поля в `getMap`. В `select`, `filter` и данных `add` поле остается под своим именем, а в SQL-запросах ORM подставляет имя колонки.

Без вызова метода имя колонки совпадает с именем поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function configureColumnName($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает имя колонки в таблице. Метод не проверяет значение |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Метод [Entity::createDbTable](../../entity/create-db-table.md) создает колонку с заданным именем.
- Не сочетайте метод с [configureUnique](configure-unique.md), если таблицу создает `createDbTable`. Уникальный индекс ссылается на колонку по имени поля, поэтому на создании индекса метод `createDbTable` выбрасывает исключение `Bitrix\Main\DB\SqlQueryException`.
- Метод [setColumnName](set-column-name.md) дает тот же результат, но не возвращает объект поля.

## Примеры

**Пример.** Код связывает поле `NAME` с колонкой `UNIT_NAME` и выводит имя колонки и запрос на создание таблицы. Таблицу код не создает:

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
            (new StringField('NAME'))->configureColumnName('UNIT_NAME'),
        ];
    }
}

$entity = DemoUnitTable::getEntity();

echo $entity->getField('NAME')->getColumnName() . "\n";
echo $entity->compileDbTableStructureDump()[0];
```

На соединении без параметра `engine` код выведет:

```text
UNIT_NAME
CREATE TABLE IF NOT EXISTS `demo_api_units` (`ID` int NOT NULL AUTO_INCREMENT, `UNIT_NAME` varchar(255) NOT NULL, PRIMARY KEY(`ID`))
```

## Смотрите также

- [ScalarField::getColumnName](get-column-name.md)
- [ScalarField::setColumnName](set-column-name.md)

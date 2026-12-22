---
title: Создать поле с длиной строки Expression::length
description: Метод Expression::length создает поле ExpressionField с функцией длины строки из SqlHelper — в MySQL это LENGTH(%s), длина в байтах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Expression::length` создает поле-выражение [ExpressionField](../../fields/expression-field/index.md) с длиной значения поля. Метод берет выражение у текущего соединения через [SqlHelper::getLengthFunction](../../../db/sql-helper/get-length-function.md). В MySQL это `LENGTH(%s)`, в PostgreSQL — `OCTET_LENGTH(%s)`.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public function length($columnName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnName\* | `string` | Задает имя строкового поля сущности, например `NAME` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Fields\ExpressionField`. Имя поля — из свойства `alias` объекта. Если имя не задано, метод создает временное имя с окончанием `_LENGTH`.

## Особенности

- В MySQL и PostgreSQL функция считает длину в байтах, а не в символах. Буква кириллицы в UTF-8 занимает два байта, поэтому длина строки `кг` равна `4`. Чтобы считать символы, создайте поле конструктором с выражением `CHAR_LENGTH(%s)`.
- Метод берет выражение у соединения по умолчанию.

## Примеры

**Пример.** Код создает временную таблицу `demo_api_units`, записывает в нее два обозначения, выбирает длину каждого и в конце удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Query\Query;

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
            new StringField('NAME'),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    DemoUnitTable::add(['NAME' => 'kg']);
    DemoUnitTable::add(['NAME' => 'кг']);

    $rows =
        DemoUnitTable::query()
            ->setSelect(['NAME', 'LEN' => Query::expr()->length('NAME')])
            ->setOrder(['ID' => 'ASC'])
            ->fetchAll()
    ;

    foreach ($rows as $row)
    {
        echo $row['NAME'] . ' ' . $row['LEN'] . "\n";
    }
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

На сайте с MySQL код выведет:

```text
kg 2
кг 4
```

**Пример.** Код передает поле в условие `where` и считает языки с названием длиннее трех байт:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Query;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$count = LanguageTable::getCount(Query::filter()->where(Query::expr()->length('NAME'), '>', 3));

echo $count;
```

На сайте с двумя языками `English` и `Russian` код выведет `2`.

## Смотрите также

- [SqlHelper::getLengthFunction](../../../db/sql-helper/get-length-function.md)
- [ConditionTree::where](../filter/condition-tree/where.md)

---
title: QueryHelper — выборка объектов со связями 1:N и N:M
description: Класс Bitrix\Main\ORM\Query\QueryHelper разбивает запрос со связями 1:N и N:M на несколько запросов, чтобы LIMIT считал основные записи, а связи не размножали строки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Query`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `QueryHelper` нужен, когда запрос выбирает объекты вместе со связями 1:N или N:M. В одном SQL-запросе каждая связанная запись дает отдельную строку. Из-за этого `setLimit` ограничивает строки, а не основные записи, а две связи в `select` перемножают строки друг на друга.

Метод [decompose](decompose.md) выполняет такой запрос по частям. Сначала он выбирает первичные ключи основных записей с учетом `LIMIT`, затем сами записи, затем каждую связь отдельным запросом. Результат — одна коллекция объектов, в которой связи уже заполнены.

Метод [getPrimaryFilter](get-primary-filter.md) строит условие по списку первичных ключей. Метод `decompose` вызывает его для второго и следующих запросов. Если запрос по частям нужно собрать вручную, вызовите `getPrimaryFilter` сами.

Все методы класса статические.

Подробнее — в разделе [Выборки в отношениях 1:N и N:M](../../../../../orm/querying-data.md#decompose) статьи «Выборка данных».

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [decompose](decompose.md) | Выполняет запрос со связями 1:N и N:M по частям и возвращает коллекцию | |
| [getPrimaryFilter](get-primary-filter.md) | Строит условие по списку первичных ключей | |

**Пример.** Код создает две временные таблицы — книги и метки книг — и связывает их связью 1:N. Затем код выбирает две первые книги с метками обычным запросом и методом `decompose`, а в конце удаляет таблицы:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\OneToMany;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Query\Join;
use Bitrix\Main\ORM\Query\QueryHelper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoBookTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_books';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('TITLE'),
            new OneToMany('TAGS', DemoBookTagTable::class, 'BOOK'),
        ];
    }
}

class DemoBookTagTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_book_tags';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new IntegerField('BOOK_ID'),
            new StringField('NAME'),
            new Reference('BOOK', DemoBookTable::class, Join::on('this.BOOK_ID', 'ref.ID')),
        ];
    }
}

$connection = Application::getConnection();
DemoBookTable::getEntity()->createDbTable();
DemoBookTagTable::getEntity()->createDbTable();

try
{
    foreach (['A', 'B', 'C'] as $title)
    {
        $bookId = DemoBookTable::add(['TITLE' => $title])->getId();

        foreach ([1, 2, 3] as $number)
        {
            DemoBookTagTable::add(['BOOK_ID' => $bookId, 'NAME' => $title . $number]);
        }
    }

    $plain =
        DemoBookTable::query()
            ->setSelect(['TITLE', 'TAGS'])
            ->setOrder(['ID' => 'ASC'])
            ->setLimit(2)
            ->fetchCollection()
    ;

    $decomposed = QueryHelper::decompose(
        DemoBookTable::query()
            ->setSelect(['TITLE', 'TAGS'])
            ->setOrder(['ID' => 'ASC'])
            ->setLimit(2)
    );

    foreach (['fetchCollection' => $plain, 'decompose' => $decomposed] as $label => $books)
    {
        echo $label . ':';

        foreach ($books as $book)
        {
            echo ' ' . $book->getTitle() . ' (' . count($book->getTags()) . ')';
        }

        echo "\n";
    }
}
finally
{
    $connection->dropTable(DemoBookTagTable::getTableName());
    $connection->dropTable(DemoBookTable::getTableName());
}
```

Код выведет:

```text
fetchCollection: A (2)
decompose: A (3) B (3)
```

Обычный запрос ограничил выборку двумя строками результата, а не двумя книгами. Обе строки относятся к книге `A`, поэтому у нее загрузились только две метки из трех. Метод `decompose` вернул две книги со всеми метками.

## Смотрите также

- [Query](../query/index.md)
- [Query::setLimit](../query/set-limit.md)
- [Collection](../../objectify/collection/index.md)
- [OneToMany](../../fields/relations/one-to-many/index.md)
- [Отношения между сущностями](../../../../../orm/entity-relations.md)

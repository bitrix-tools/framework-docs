---
title: Выбрать объекты со связями по частям QueryHelper::decompose
description: Метод QueryHelper::decompose выполняет запрос со связями 1:N и N:M несколькими запросами — ключи, записи и каждая связь отдельно — и возвращает коллекцию объектов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `QueryHelper::decompose` выполняет запрос со связями 1:N и N:M несколькими SQL-запросами и возвращает коллекцию объектов. Так `LIMIT` и `OFFSET` считают основные записи, а не строки соединения, и связи в `select` не перемножают строки друг на друга.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\QueryHelper`:

```php
public static function decompose(Query $query, $fairLimit = true, $separateRelations = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| query\* | `Bitrix\Main\ORM\Query\Query` | Задает подготовленный запрос с полями, условиями, сортировкой и лимитом. Запрос не нужно выполнять — метод выполнит его сам |
| fairLimit | `bool` | Задает, выбирать ли сначала первичные ключи. Если параметр равен `true`, первый запрос выбирает только ключи основных записей с учетом условий, сортировки и лимита, а следующие запросы читают данные по этим ключам. По умолчанию — `true` |
| separateRelations | `bool` | Задает, выбирать ли связи 1:N и N:M отдельными запросами. Если параметр равен `true`, метод выбирает каждое поле `select` со связью 1:N или N:M отдельным запросом. По умолчанию — `true` |

Типы `fairLimit` и `separateRelations` описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает коллекцию объектов сущности запроса — [Collection](../../objectify/collection/index.md). Связи, которые метод выбрал отдельными запросами, уже заполнены в тех же объектах.

Если при `fairLimit` = `true` первый запрос не нашел записей, метод возвращает пустую коллекцию и не выполняет остальные запросы.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | В `select`, условии или сортировке есть поле, которого нет у сущности |
| `Bitrix\Main\DB\SqlQueryException` | База данных вернула ошибку на один из запросов |

## Особенности

Как метод выполняет запрос при значениях по умолчанию:

1. Первый запрос выбирает первичные ключи основных записей с `DISTINCT`, условиями, сортировкой, `LIMIT` и `OFFSET` исходного запроса.
2. Второй запрос — новый объект запроса того же класса — выбирает поля исходного `select` без связей 1:N и N:M. Условие этого запроса — только найденные первичные ключи. Метод переносит поля `runtime` исходного запроса в новый запрос.
3. Метод выбирает каждое поле `select` со связью 1:N или N:M отдельным запросом с тем же условием по ключам и добавляет связанные объекты в объекты из второго запроса.
4. Метод расставляет объекты коллекции в порядке первого запроса.

Что учесть:

- Метод меняет переданный объект запроса. При `fairLimit` = `true` метод заменяет `select` первичным ключом и включает `DISTINCT`. При `fairLimit` = `false` и `separateRelations` = `true` метод оставляет в `select` только поля без связей 1:N и N:M. Не используйте этот объект после вызова.
- Условие по полю связи, например `TAGS.NAME`, отбирает основные записи, но не сужает список загруженных связей. Запросы связей фильтруют только по первичным ключам, поэтому у найденной записи загрузятся все связанные записи.
- Метод не задает порядок связанных объектов внутри записи.
- Если `select` пустой, при `separateRelations` = `true` метод выбирает только первичный ключ. Остальные поля объектов останутся незаполненными. Чтобы выбрать все поля, передайте в `select` значение `['*']`.
- Метод выбирает отдельным запросом любое поле `select`, путь к которому проходит через связь 1:N или N:M, например `TAGS` или `TAGS.NAME`. Поля связи N:1 через `Reference` остаются во втором запросе.
- Если запись пропала между первым и вторым запросом, метод не добавляет ее в коллекцию и выдает предупреждение PHP `Phantom reading` уровня `E_USER_WARNING`.
- У сущности с составным первичным ключом метод выполняет второй запрос и запросы связей без условия по ключам. Эти запросы читают всю таблицу. Причина — в методе [getPrimaryFilter](get-primary-filter.md). Для нескольких полей ключа этот метод возвращает пустое условие. Результат при этом верный, потому что метод берет из прочитанных строк только найденные записи.
- При `fairLimit` = `false` и `separateRelations` = `false` метод выполняет обычный `fetchCollection` и ничего не разбивает.

## Примеры

**Пример.** Код создает три временные таблицы — книги, метки и заметки к книгам — и связывает книги с метками и заметками связями 1:N. Затем код выбирает две последние книги с метками и заметками, считает SQL-запросы трекером соединения и в конце удаляет таблицы:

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
            new OneToMany('NOTES', DemoBookNoteTable::class, 'BOOK'),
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

class DemoBookNoteTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_book_notes';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new IntegerField('BOOK_ID'),
            new StringField('TEXT'),
            new Reference('BOOK', DemoBookTable::class, Join::on('this.BOOK_ID', 'ref.ID')),
        ];
    }
}

$connection = Application::getConnection();
$tables = [DemoBookTable::class, DemoBookTagTable::class, DemoBookNoteTable::class];

foreach ($tables as $table)
{
    $table::getEntity()->createDbTable();
}

try
{
    foreach (['A', 'B', 'C'] as $title)
    {
        $bookId = DemoBookTable::add(['TITLE' => $title])->getId();

        foreach ([1, 2, 3] as $number)
        {
            DemoBookTagTable::add(['BOOK_ID' => $bookId, 'NAME' => $title . $number]);
        }

        foreach ([1, 2] as $number)
        {
            DemoBookNoteTable::add(['BOOK_ID' => $bookId, 'TEXT' => $title . '-note' . $number]);
        }
    }

    $query =
        DemoBookTable::query()
            ->setSelect(['TITLE', 'TAGS', 'NOTES'])
            ->setOrder(['ID' => 'DESC'])
            ->setLimit(2)
    ;

    $tracker = $connection->startTracker(true);
    $books = QueryHelper::decompose($query);
    $connection->stopTracker();

    echo 'queries: ' . count($tracker->getQueries()) . "\n";

    foreach ($books as $book)
    {
        echo $book->getTitle() . ': ' . count($book->getTags()) . ' tags, ' . count($book->getNotes()) . " notes\n";
    }
}
finally
{
    foreach (array_reverse($tables) as $table)
    {
        $connection->dropTable($table::getTableName());
    }
}
```

Код выведет:

```text
queries: 4
C: 3 tags, 2 notes
B: 3 tags, 2 notes
```

Метод выполнил четыре запроса. Они выбрали первичные ключи, поле `TITLE`, метки и заметки. Один запрос с двумя соединениями вернул бы на каждую книгу шесть строк — три метки на две заметки.

## Смотрите также

- [QueryHelper::getPrimaryFilter](get-primary-filter.md)
- [Query::fetchCollection](../query/fetch-collection.md)
- [Query::setLimit](../query/set-limit.md)
- [Выборки в отношениях 1:N и N:M](../../../../../orm/querying-data.md#decompose)

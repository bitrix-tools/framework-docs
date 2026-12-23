---
title: ManyToMany — связь «многие ко многим» через посредника
description: Класс Bitrix\Main\ORM\Fields\Relations\ManyToMany описывает в getMap связь «многие ко многим» и строит сущность-посредник для таблицы связи.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields\Relations`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Поле `ManyToMany` описывает в методе `getMap` связь «многие ко многим», например книги с ее авторами. Связи хранит отдельная таблица, а читает и меняет их сущность-посредник, которую ORM строит в памяти.

Через поле связи запрос выбирает поля связанной сущности, например `'select' => ['TITLE', 'AUTHORS.NAME']`. Объект ORM получает связанные записи коллекцией и меняет связи методами `addTo...`, `removeFrom...` и `removeAll...`.

Связь «один ко многим» описывает класс [OneToMany](../one-to-many/index.md), связь «к одному» — класс [Reference](../reference/index.md).

Подробнее о связях — в статье [Связи между сущностями](../../../../../../orm/entity-relations.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает поле связи с именем и связанной сущностью | |
| [getTypeMask](get-type-mask.md) | Возвращает маску типа поля `FieldTypeMask::MANY_TO_MANY` | |
| [configureMediatorEntity](configure-mediator-entity.md) | Задает сущность-посредник вместо автоматической | |
| [configureMediatorTableName](configure-mediator-table-name.md) | Задает имя таблицы связи для автоматического посредника | |
| [configureTableName](configure-table-name.md) | Задает имя таблицы связи, псевдоним предыдущего метода | |
| [configureLocalPrimary](configure-local-primary.md) | Связывает поле первичного ключа текущей сущности со столбцом таблицы связи | |
| [configureLocalReference](configure-local-reference.md) | Задает имя ссылки посредника на текущую сущность | |
| [configureRemotePrimary](configure-remote-primary.md) | Связывает поле первичного ключа связанной сущности со столбцом таблицы связи | |
| [configureRemoteReference](configure-remote-reference.md) | Задает имя ссылки посредника на связанную сущность | |
| [getRemoteEntity](get-remote-entity.md) | Возвращает связанную сущность | |
| [getMediatorEntity](get-mediator-entity.md) | Возвращает сущность-посредник и строит ее при первом вызове | |
| [getLocalReferenceName](get-local-reference-name.md) | Возвращает имя ссылки посредника на текущую сущность | |
| [getLocalReference](get-local-reference.md) | Возвращает ссылку посредника на текущую сущность | |
| [getRemoteReferenceName](get-remote-reference-name.md) | Возвращает имя ссылки посредника на связанную сущность | |
| [getRemoteReference](get-remote-reference.md) | Возвращает ссылку посредника на связанную сущность | |

## Посредник и таблица связи

Своего столбца в таблице текущей сущности поле не имеет. Связи хранит отдельная таблица, имя которой задает метод [configureTableName](configure-table-name.md) или [configureMediatorTableName](configure-mediator-table-name.md). Таблицу метод не создает. В установщике модуля ее создает вызов `getMediatorEntity()->createDbTable()`, порядок описан в разделе [Создать таблицу](../../../../../../orm/orm-concepts.md#create-table).

По умолчанию ORM строит посредника с именем вида `MediatorFromDemoBookToDemoAuthorViaAuthorsTable`. В посреднике два столбца первичных ключей и две ссылки `Reference` на исходные сущности. Как устроен посредник и как задать его поля, описано на странице [getMediatorEntity](get-mediator-entity.md).

У каждого поля `ManyToMany` свой посредник, даже если таблица связи у полей общая. Настройки `configure*` действуют до первого вызова `getMediatorEntity`, дальше метод возвращает уже построенного посредника.

Связь сущности с самой собой требует настройки. У поля такой связи обе стороны — одна сущность, поэтому [getLocalReferenceName](get-local-reference-name.md) и [getRemoteReferenceName](get-remote-reference-name.md) по умолчанию дают одинаковое имя. Тогда посредник получает один столбец ключа и одну ссылку вместо двух. Задайте [configureLocalReference](configure-local-reference.md) и [configureRemoteReference](configure-remote-reference.md) — имена столбцов ключа по умолчанию строятся из имен ссылок, поэтому столбцы тоже получат разные имена. Методы [configureLocalPrimary](configure-local-primary.md) и [configureRemotePrimary](configure-remote-primary.md) нужны, только если столбцы таблицы связи называются иначе.

В ядре класс используется в запросе — там соединение строится через посредника, в объекте ORM — там `save` добавляет и удаляет записи таблицы связи, и в генераторе аннотаций, который создает методы `get...`, `addTo...` и `removeFrom...`.

## Наследование

Класс наследует `Bitrix\Main\ORM\Fields\Relations\Relation`, тот — [Field](../../field/index.md).

### Унаследованные методы

Методы класса [Relation](../relation/index.md) работают для поля `ManyToMany` без изменений:

- [configureJoinType](../relation/configure-join-type.md) и [getJoinType](../relation/get-join-type.md) — тип соединения, который получают обе ссылки посредника, по умолчанию `LEFT`,
- [getRefEntity](../relation/get-ref-entity.md) и [getRefEntityName](../relation/get-ref-entity-name.md) — связанная сущность и ее имя,
- [configureCascadeSavePolicy](../relation/configure-cascade-save-policy.md), [getCascadeSavePolicy](../relation/get-cascade-save-policy.md), [configureCascadeDeletePolicy](../relation/configure-cascade-delete-policy.md) и [getCascadeDeletePolicy](../relation/get-cascade-delete-policy.md) — правила каскадного сохранения и удаления.

Правило удаления по умолчанию — `CascadePolicy::NO_ACTION`. Метод `delete` объекта удаляет записи таблицы связи при любом правиле, связанные объекты остаются. Правило сохранения объект ORM не читает. Подробнее — в разделе [Сохранение и удаление связанных объектов](../../../../../../orm/entity-relations.md#cascade).

Методы `getName`, `getTitle`, `configureTitle` и другие общие методы работают как в классе [Field](../../field/index.md).

## Примеры

**Пример.** Код описывает две демо-сущности — книги и авторы — и выводит, как ORM строит посредника для каждой стороны связи. Таблица связи у сторон одна, посредники разные:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\ManyToMany;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoBookTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_book';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('TITLE'),
            (new ManyToMany('AUTHORS', DemoAuthorTable::class))
                ->configureTableName('demo_book_author'),
        ];
    }
}

class DemoAuthorTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_author';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('NAME'),
            (new ManyToMany('BOOKS', DemoBookTable::class))
                ->configureTableName('demo_book_author'),
        ];
    }
}

$authors = DemoBookTable::getEntity()->getField('AUTHORS');
$books = DemoAuthorTable::getEntity()->getField('BOOKS');

echo $authors->getMediatorEntity()->getDBTableName() . PHP_EOL;
echo $books->getMediatorEntity()->getDBTableName() . PHP_EOL;
echo implode(',', array_keys($authors->getMediatorEntity()->getFields())) . PHP_EOL;
echo implode(',', array_keys($books->getMediatorEntity()->getFields())) . PHP_EOL;
```

Код выведет имя таблицы связи дважды, затем поля посредника книги и поля посредника автора:

```text
demo_book_author
demo_book_author
DEMO_BOOK_ID,DEMO_BOOK,DEMO_AUTHOR_ID,DEMO_AUTHOR
DEMO_AUTHOR_ID,DEMO_AUTHOR,DEMO_BOOK_ID,DEMO_BOOK
```

У посредника книги первым идет столбец `DEMO_BOOK_ID` и ссылка `DEMO_BOOK`, у посредника автора — столбец `DEMO_AUTHOR_ID` и ссылка `DEMO_AUTHOR`.

## Смотрите также

- [OneToMany](../one-to-many/index.md)
- [Reference](../reference/index.md)
- [Связи между сущностями](../../../../../../orm/entity-relations.md)

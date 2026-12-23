---
title: Задать имя таблицы связи ManyToMany::configureMediatorTableName
description: Метод ManyToMany::configureMediatorTableName задает имя таблицы, в которой хранятся связи, для автоматически созданного посредника.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::configureMediatorTableName` задает имя таблицы связи для автоматического посредника. Таблицу метод не создает.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function configureMediatorTableName($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя таблицы связи, например `demo_book_author` |

Сигнатура PHP не объявляет тип `name`.

## Возвращаемое значение

Метод возвращает объект поля для цепочки вызовов.

## Особенности

Имя таблицы читает только [getMediatorEntity](get-mediator-entity.md) при построении автоматического посредника. Явному посреднику из [configureMediatorEntity](configure-mediator-entity.md) имя таблицы не нужно — он берет его из своего класса. Без имени таблицы и без явного посредника `getMediatorEntity` выбрасывает исключение `Bitrix\Main\ArgumentException`.

Настройку применяйте до первого вызова [getMediatorEntity](get-mediator-entity.md). Построенный посредник запоминается с прежним именем таблицы.

Таблицу создает установщик модуля вызовом `getMediatorEntity()->createDbTable()`. Порядок описан в разделе [Создать таблицу](../../../../../../orm/orm-concepts.md#create-table).

Короткий псевдоним метода — [configureTableName](configure-table-name.md).

## Примеры

**Пример.** Код задает имя таблицы связи и выводит его вместе с полями автоматического посредника:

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
                ->configureMediatorTableName('demo_book_author'),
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
        ];
    }
}

$field = DemoBookTable::getEntity()->getField('AUTHORS');

echo $field->getMediatorEntity()->getDBTableName() . PHP_EOL;
echo implode(',', array_keys($field->getMediatorEntity()->getFields())) . PHP_EOL;
```

Код выведет `demo_book_author` и `DEMO_BOOK_ID,DEMO_BOOK,DEMO_AUTHOR_ID,DEMO_AUTHOR`.

## Смотрите также

- [ManyToMany::configureTableName](configure-table-name.md)
- [ManyToMany::getMediatorEntity](get-mediator-entity.md)

---
title: Задать имя таблицы связи ManyToMany::configureTableName
description: Метод ManyToMany::configureTableName задает имя таблицы связи и вызывает configureMediatorTableName.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::configureTableName` задает имя таблицы связи. Это короткий псевдоним метода [configureMediatorTableName](configure-mediator-table-name.md) — он вызывает его и возвращает результат. Описание поведения и ограничений смотрите на странице первого метода.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function configureTableName($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя таблицы связи, например `demo_book_author` |

Сигнатура PHP не объявляет тип `name`.

## Возвращаемое значение

Метод возвращает объект поля для цепочки вызовов — тот же, что вернул [configureMediatorTableName](configure-mediator-table-name.md).

## Примеры

**Пример.** Код задает имя таблицы связи коротким методом и выводит имя таблицы посредника:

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
        ];
    }
}

$field = DemoBookTable::getEntity()->getField('AUTHORS');

echo $field->getMediatorEntity()->getDBTableName() . PHP_EOL;
```

Код выведет `demo_book_author`.

## Смотрите также

- [ManyToMany::configureMediatorTableName](configure-mediator-table-name.md)
- [ManyToMany::getMediatorEntity](get-mediator-entity.md)

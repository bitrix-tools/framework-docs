---
title: Задать имя ссылки на связанную сущность ManyToMany::configureRemoteReference
description: Метод ManyToMany::configureRemoteReference задает имя ссылки посредника на связанную сущность.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::configureRemoteReference` задает имя ссылки посредника на связанную сущность. По умолчанию ссылка называется так же, как связанная сущность без окончания `Table`, в верхнем регистре, — для `DemoAuthorTable` это `DEMO_AUTHOR`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function configureRemoteReference($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя ссылки посредника на связанную сущность, например `MY_AUTHOR` |

Сигнатура PHP не объявляет тип `name`.

## Возвращаемое значение

Метод возвращает объект поля для цепочки вызовов.

## Особенности

Имя читают методы [getRemoteReferenceName](get-remote-reference-name.md) и [getRemoteReference](get-remote-reference.md), а объект ORM пишет через эту ссылку записи таблицы связи в методе `save`. Поэтому у явного посредника из [configureMediatorEntity](configure-mediator-entity.md) имя ссылки должно совпадать с заданным или с именем по умолчанию.

Настройка действует для любого посредника, не только для автоматического. Применяйте ее до первого вызова [getMediatorEntity](get-mediator-entity.md).

Имя по умолчанию метод получает из имени связанной сущности методом `StringHelper::camel2snake` с переводом в верхний регистр.

## Примеры

**Пример.** Код задает имя ссылки на автора и выводит это имя и поля посредника:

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
                ->configureTableName('demo_book_author')
                ->configureRemotePrimary('ID', 'MY_AUTHOR_ID')
                ->configureRemoteReference('MY_AUTHOR'),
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

echo $field->getRemoteReferenceName() . PHP_EOL;
echo implode(',', array_keys($field->getMediatorEntity()->getFields())) . PHP_EOL;
```

Код выведет `MY_AUTHOR` и `DEMO_BOOK_ID,DEMO_BOOK,MY_AUTHOR_ID,MY_AUTHOR`.

## Смотрите также

- [ManyToMany::configureLocalReference](configure-local-reference.md)
- [ManyToMany::getRemoteReferenceName](get-remote-reference-name.md)

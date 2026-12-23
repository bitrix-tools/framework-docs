---
title: Задать имя ссылки на свою сущность ManyToMany::configureLocalReference
description: Метод ManyToMany::configureLocalReference задает имя ссылки посредника на текущую сущность.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::configureLocalReference` задает имя ссылки посредника на текущую сущность. По умолчанию ссылка называется так же, как сущность без окончания `Table`, в верхнем регистре, — для `DemoBookTable` это `DEMO_BOOK`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function configureLocalReference($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя ссылки посредника на текущую сущность, например `MY_BOOK` |

Сигнатура PHP не объявляет тип `name`.

## Возвращаемое значение

Метод возвращает объект поля для цепочки вызовов.

## Особенности

Имя читают методы [getLocalReferenceName](get-local-reference-name.md) и [getLocalReference](get-local-reference.md), а объект ORM пишет через эту ссылку записи таблицы связи в методе `save`. Поэтому у явного посредника из [configureMediatorEntity](configure-mediator-entity.md) имя ссылки должно совпадать с заданным или с именем по умолчанию.

Настройка действует для любого посредника, не только для автоматического. Применяйте ее до первого вызова [getMediatorEntity](get-mediator-entity.md).

Имя по умолчанию метод получает из имени текущей сущности методом `StringHelper::camel2snake` с переводом в верхний регистр.

## Примеры

**Пример.** Код задает имя ссылки на книгу и выводит это имя и поля посредника:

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
                ->configureLocalPrimary('ID', 'MY_BOOK_ID')
                ->configureLocalReference('MY_BOOK'),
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

echo $field->getLocalReferenceName() . PHP_EOL;
echo implode(',', array_keys($field->getMediatorEntity()->getFields())) . PHP_EOL;
```

Код выведет `MY_BOOK` и `MY_BOOK_ID,MY_BOOK,DEMO_AUTHOR_ID,DEMO_AUTHOR`.

## Смотрите также

- [ManyToMany::configureRemoteReference](configure-remote-reference.md)
- [ManyToMany::getLocalReferenceName](get-local-reference-name.md)

---
title: Получить связанную сущность ManyToMany::getRemoteEntity
description: Метод ManyToMany::getRemoteEntity возвращает сущность, с которой связана текущая.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::getRemoteEntity` возвращает связанную сущность. Это пара к текущей сущности в терминах связи local — remote, поэтому имя метода отличается от унаследованного [getRefEntity](../relation/index.md), хотя результат тот же.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function getRemoteEntity()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Entity` — связанную сущность.

## Особенности

Связанную сущность метод загружает при первом обращении и запоминает в поле. Повторный вызов возвращает тот же объект `Entity`.

Имя класса берется из конструктора. Если в конструктор передали объект `Entity`, метод возвращает его же.

Класс связанной сущности должен существовать. Иначе метод получает сущность по имени класса и вызов заканчивается ошибкой `Error` — PHP не находит класс.

## Примеры

**Пример.** Код выводит имя и класс объекта связанной сущности, затем сравнивает результат с унаследованным `getRefEntity`:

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

echo $field->getRemoteEntity()->getFullName() . PHP_EOL;
echo $field->getRemoteEntity()->getObjectClass() . PHP_EOL;
var_dump($field->getRemoteEntity() === $field->getRefEntity());
```

Код выведет `\DemoAuthor`, `\EO_DemoAuthor` и `bool(true)`.

## Смотрите также

- [ManyToMany::getMediatorEntity](get-mediator-entity.md)
- [ManyToMany::getRemoteReference](get-remote-reference.md)

---
title: Получить имя ссылки на свою сущность ManyToMany::getLocalReferenceName
description: Метод ManyToMany::getLocalReferenceName возвращает имя ссылки посредника на текущую сущность.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::getLocalReferenceName` возвращает имя ссылки посредника на текущую сущность. Это имя задает метод [configureLocalReference](configure-local-reference.md), а по умолчанию метод строит его сам.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function getLocalReferenceName()
```

## Возвращаемое значение

Метод возвращает строку — имя ссылки.

## Особенности

Имя по умолчанию метод получает из имени текущей сущности. Он переводит имя в snake_case и верхний регистр, поэтому для `DemoBookTable` выходит `DEMO_BOOK`.

Полученное имя метод запоминает в поле и возвращает при следующих вызовах. Для поля автора с именем сущности `DemoAuthorTable` имя ссылки будет `DEMO_AUTHOR`, хотя таблица связи та же.

Метод не строит посредника, поэтому работает и без имени таблицы связи. Но поле должно быть привязано к сущности — поле, созданное через `new`, метод не обработает.

## Примеры

**Пример.** Код описывает обе стороны связи и выводит имя ссылки каждой стороны на себя:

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

echo DemoBookTable::getEntity()->getField('AUTHORS')->getLocalReferenceName() . PHP_EOL;
echo DemoAuthorTable::getEntity()->getField('BOOKS')->getLocalReferenceName() . PHP_EOL;
```

Код выведет `DEMO_BOOK` и `DEMO_AUTHOR`.

## Смотрите также

- [ManyToMany::configureLocalReference](configure-local-reference.md)
- [ManyToMany::getLocalReference](get-local-reference.md)

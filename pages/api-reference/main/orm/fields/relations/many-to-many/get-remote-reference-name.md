---
title: Получить имя ссылки на связанную сущность ManyToMany::getRemoteReferenceName
description: Метод ManyToMany::getRemoteReferenceName возвращает имя ссылки посредника на связанную сущность.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::getRemoteReferenceName` возвращает имя ссылки посредника на связанную сущность. Это имя задает метод [configureRemoteReference](configure-remote-reference.md), а по умолчанию метод строит его сам.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function getRemoteReferenceName()
```

## Возвращаемое значение

Метод возвращает строку — имя ссылки.

## Особенности

Имя по умолчанию метод получает из имени связанной сущности. Он переводит имя в snake_case и верхний регистр, поэтому для `DemoAuthorTable` выходит `DEMO_AUTHOR`.

Полученное имя метод запоминает в поле и возвращает при следующих вызовах. Настройка [configureRemoteReference](configure-remote-reference.md) после первого вызова [getMediatorEntity](get-mediator-entity.md) уже не изменит ссылку в построенном посреднике.

У обратной стороны связи имена меняются местами. Поле `BOOKS` сущности автора смотрит на книгу, поэтому его имя ссылки на себя — `DEMO_AUTHOR`.

Метод не строит посредника, поэтому работает и без имени таблицы связи. Но поле должно быть привязано к сущности — поле, созданное через `new`, метод не обработает.

## Примеры

**Пример.** Код задает имя ссылки на автора, а затем выводит его и имя ссылки обратной стороны связи:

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
            (new ManyToMany('BOOKS', DemoBookTable::class))
                ->configureTableName('demo_book_author'),
        ];
    }
}

$field = DemoBookTable::getEntity()->getField('AUTHORS');

echo $field->getRemoteReferenceName() . PHP_EOL;
echo DemoAuthorTable::getEntity()->getField('BOOKS')->getLocalReferenceName() . PHP_EOL;
```

Код выведет `MY_AUTHOR` и `DEMO_AUTHOR`.

## Смотрите также

- [ManyToMany::configureRemoteReference](configure-remote-reference.md)
- [ManyToMany::getRemoteReference](get-remote-reference.md)

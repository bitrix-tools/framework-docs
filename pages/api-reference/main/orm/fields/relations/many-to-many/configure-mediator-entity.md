---
title: Задать сущность-посредник ManyToMany::configureMediatorEntity
description: Метод ManyToMany::configureMediatorEntity задает класс или объект Entity, который ORM берет как посредника вместо автоматического.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::configureMediatorEntity` задает сущность-посредник. Без этой настройки ORM строит посредника сама в методе [getMediatorEntity](get-mediator-entity.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function configureMediatorEntity($entity)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entity\* | `string`, `Bitrix\Main\ORM\Entity` | Задает посредника — имя класса сущности-посредника или объект `Entity`. Имя класса метод нормализует, объект берет как есть |

Сигнатура PHP не объявляет тип `entity`.

## Возвращаемое значение

Метод возвращает объект поля для цепочки вызовов.

## Особенности

Имя класса метод нормализует так же, как конструктор. Обратная косая черта в начале и окончание `Table` в имени необязательны.

Посредника по имени ORM загружает, только если класс уже существует. Иначе ORM пытается скомпилировать посредника с этим именем, а `Entity::compileEntity` принимает только имя из латинских букв, цифр и подчеркиваний. Нормализация добавляет в начало имени обратную косую черту, поэтому несуществующий класс приводит к исключению `Bitrix\Main\ArgumentException` с текстом `Invalid entity className`. Передавайте объект `Entity` или имя существующего класса сущности.

Явный посредник должен содержать ссылки с теми именами, которые возвращают [getLocalReferenceName](get-local-reference-name.md) и [getRemoteReferenceName](get-remote-reference-name.md). Иначе [getLocalReference](get-local-reference.md) и [getRemoteReference](get-remote-reference.md) не найдут поле. Имена ссылок задают методы [configureLocalReference](configure-local-reference.md) и [configureRemoteReference](configure-remote-reference.md).

Настройку применяйте до первого вызова [getMediatorEntity](get-mediator-entity.md). Построенный посредник запоминается, и новые настройки метод не читает.

## Примеры

**Пример.** Код описывает демо-сущности книги и авторы и явный класс посредника `DemoBookAuthorTable`. В посреднике столбцы `DEMO_BOOK_ID` и `DEMO_AUTHOR_ID` и ссылки `DEMO_BOOK` и `DEMO_AUTHOR`:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\ManyToMany;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Query\Join;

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
                ->configureMediatorEntity(DemoBookAuthorTable::class),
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

class DemoBookAuthorTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_book_author';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('DEMO_BOOK_ID'))->configurePrimary(),
            new Reference('DEMO_BOOK', DemoBookTable::class, Join::on('this.DEMO_BOOK_ID', 'ref.ID')),
            (new IntegerField('DEMO_AUTHOR_ID'))->configurePrimary(),
            new Reference('DEMO_AUTHOR', DemoAuthorTable::class, Join::on('this.DEMO_AUTHOR_ID', 'ref.ID')),
        ];
    }
}

$field = DemoBookTable::getEntity()->getField('AUTHORS');
$mediator = $field->getMediatorEntity();

echo $mediator->getDataClass() . PHP_EOL;
echo $mediator->getDBTableName() . PHP_EOL;
echo $field->getLocalReferenceName() . ' ' . $field->getRemoteReferenceName() . PHP_EOL;
```

Код выведет `\DemoBookAuthorTable`, `demo_book_author` и `DEMO_BOOK DEMO_AUTHOR`.

## Смотрите также

- [ManyToMany::getMediatorEntity](get-mediator-entity.md)
- [ManyToMany::configureMediatorTableName](configure-mediator-table-name.md)

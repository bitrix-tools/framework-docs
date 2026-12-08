---
title: Получить поле Reference связанного ORM-класса OneToMany::getRefField
description: Метод OneToMany::getRefField возвращает поле Reference связанного ORM-класса, через которое работает обратная связь.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OneToMany::getRefField` возвращает поле [Reference](../reference/index.md) связанного ORM-класса. Имя поля задают третьим аргументом конструктора. Через это поле запрос соединяет таблицы, а объект ORM записывает в связанную запись ссылку на текущую.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\OneToMany`:

```php
public function getRefField()
```

## Возвращаемое значение

Метод возвращает объект поля связанного ORM-класса, обычно `Bitrix\Main\ORM\Fields\Relations\Reference`. Метод не проверяет тип поля и вернет поле с этим именем любого класса.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | В связанном ORM-классе нет поля с именем, которое передали в конструктор |

## Особенности

При первом вызове метод загружает связанный ORM-класс. Если класса нет, PHP завершит вызов ошибкой `Error` с текстом `Class "..." not found`.

## Примеры

**Пример.** Код получает поле `Reference`, на которое опирается связь `UNITS`, и выводит его имя, имя его ORM-класса и тип данных. Метод работает только с описанием ORM-классов, поэтому пример не создает таблиц:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\OneToMany;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Query\Join;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitGroupTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_unit_groups';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary(),
            new OneToMany('UNITS', DemoUnitTable::class, 'GROUP'),
        ];
    }
}

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary(),
            new IntegerField('GROUP_ID'),
            new Reference('GROUP', DemoUnitGroupTable::class, Join::on('this.GROUP_ID', 'ref.ID')),
        ];
    }
}

$refField = DemoUnitGroupTable::getEntity()->getField('UNITS')->getRefField();

echo $refField->getName() . ' ' . $refField->getEntity()->getName() . ' ' . $refField->getDataType();
```

Код выведет `GROUP DemoUnit \DemoUnitGroup`.

## Смотрите также

- [OneToMany::getReferenceName](get-reference-name.md)
- [Reference::getDataType](../reference/get-data-type.md)
- [Entity::getField](../../../entity/get-field.md)

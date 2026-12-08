---
title: Получить идентификатор EntityObject::getId
description: Метод EntityObject::getId возвращает значение поля ID объекта ORM без обработки через __call.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::getId` возвращает значение поля `ID` объекта. Результат тот же, что у `get('ID')`, но метод объявлен в классе и не проходит через магический метод `__call`, поэтому работает быстрее.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public function getId()
```

## Возвращаемое значение

Метод возвращает несохраненное значение поля `ID`, если оно есть, иначе значение, прочитанное из базы данных. Если значения нет, например объект новый и не сохранен, метод возвращает `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | В ORM-классе нет поля `ID` |

## Особенности

Метод не объявлен как `final`. Свой класс объекта может его переопределить.

## Примеры

**Пример.** Код получает идентификатор до и после сохранения объекта. Блок `finally` удаляет временную таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measure_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            (new StringField('NAME'))->configureNullable(),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $unit = DemoUnitTable::createObject();
    $unit->setCode('kg');
    var_dump($unit->getId());

    $unit->save();
    var_dump($unit->getId());
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
NULL
int(1)
```

## Смотрите также

- [EntityObject::get](get.md)
- [EntityObject::sysGetPrimary](sys-get-primary.md)

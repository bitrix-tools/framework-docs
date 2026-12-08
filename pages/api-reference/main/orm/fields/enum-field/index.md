---
title: EnumField — поле ORM со списком допустимых значений
description: Класс Bitrix\Main\ORM\Fields\EnumField описывает в getMap поле, которое принимает одно значение из заданного списка, и проверяет значение при добавлении и изменении записи.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 17.5.12

{% endnote %}

## Когда использовать

Поле `EnumField` описывает в методе `getMap` колонку, которая хранит одно значение из заданного списка, например статус, тип документа или режим отображения. Список задает метод [configureValues](configure-values.md). Без списка ORM-класс не инициализируется.

При добавлении и изменении записи поле проверяет значение валидатором `EnumValidator`. Значение не из списка дает ошибку с кодом `BX_INVALID_VALUE`. Метод [Entity::createDbTable](../../entity/create-db-table.md) создает для поля колонку `varchar` длиной в самое длинное значение списка.

Для поля с двумя значениями «да» и «нет» используйте `BooleanField`. В объекте ORM он приводит значение к `true` или `false`. Поле `EnumField` не приводит значение и хранит его в таблице строкой.

Старое имя класса `Bitrix\Main\Entity\EnumField` работает как псевдоним.

**Пример.** Метод `getMap` описывает поле `STATUS` с тремя допустимыми значениями. Код создает таблицу, добавляет запись со значением из списка и пробует добавить значение не из списка. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\EnumField;
use Bitrix\Main\ORM\Fields\IntegerField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new EnumField('STATUS'))
                ->configureValues(['draft', 'active', 'archived'])
                ->configureRequired(),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $result = DemoUnitTable::add(['STATUS' => 'active']);
    echo $result->isSuccess() . ' ' . $result->getId() . "\n";

    $result = DemoUnitTable::add(['STATUS' => 'deleted']);
    if (!$result->isSuccess())
    {
        echo $result->getErrors()[0]->getCode();
    }
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
1 1
BX_INVALID_VALUE
```

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [configureValues](configure-values.md) | Задает список допустимых значений | |
| [getValues](get-values.md) | Возвращает список допустимых значений | |
| [cast](cast.md) | Возвращает значение для объекта ORM без изменений | |
| [convertValueFromDb](convert-value-from-db.md) | Возвращает значение из базы данных без изменений | |
| [convertValueToDb](convert-value-to-db.md) | Превращает значение в строку для SQL-запроса | |

## Наследование

Класс наследует [Bitrix\Main\ORM\Fields\ScalarField](../scalar-field/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `__construct($name, $parameters = [])` | Читает список допустимых значений из ключа `values` массива `parameters`. Массив `parameters` — старый формат настроек, для нового кода используйте метод [configureValues](configure-values.md) |
| `postInitialize` | Проверяет список допустимых значений, когда ORM-класс подключает поле. Если список не массив или пустой, выбрасывает `Bitrix\Main\SystemException` |
| `getValidators` | Добавляет к валидаторам поля `EnumValidator`. Если у поля задан параметр `validation` старого формата, `EnumValidator` не добавляет |

### Унаследованные методы

Методы [configureRequired](../scalar-field/configure-required.md), [configureNullable](../scalar-field/configure-nullable.md), [configureDefaultValue](../scalar-field/configure-default-value.md) и другие работают как в классе `ScalarField`.

## Смотрите также

- [ScalarField](../scalar-field/index.md)
- [FieldError](../field-error/index.md)
- [Концепции ORM: типы полей](../../../../../orm/orm-concepts.md)

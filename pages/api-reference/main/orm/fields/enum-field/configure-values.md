---
title: Задать допустимые значения EnumField::configureValues
description: Метод EnumField::configureValues задает список значений, которые принимает поле. Значение не из списка не проходит проверку при добавлении и изменении записи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EnumField::configureValues` задает список значений, которые принимает поле. Список заменяет значения, заданные раньше, в том числе ключом `values` в конструкторе.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\EnumField`:

```php
public function configureValues($values)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| values\* | `array` | Задает непустой массив допустимых значений |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его, и метод не проверяет значение.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

ORM-класс проверяет список, когда подключает поле. Сам метод список не проверяет. Если список не задан или не массив, первый вызов `getEntity` выбрасывает `Bitrix\Main\SystemException`. Сообщение исключения заканчивается на `should be an array`. Если массив пустой, сообщение заканчивается на `is not found`. В обоих сообщениях есть имя поля и ORM-класса.

Валидатор `EnumValidator` сравнивает значение со списком строго, с учетом типа. Значения из базы данных приходят строками, поэтому задавайте список строками. Если задать список числами `[1, 2, 3]`, строка `'2'` не пройдет проверку, и запись не сохранится с ошибкой `BX_INVALID_VALUE`.

Пустая строка, `null` и `false` проходят проверку `EnumValidator`. Чтобы запретить пустое значение, вызовите [configureRequired](../scalar-field/configure-required.md).

Метод [Entity::createDbTable](../../entity/create-db-table.md) создает для поля колонку `varchar`, длина которой равна длине самого длинного значения списка.

## Примеры

**Пример 1.** Код проверяет данные двух записей. Значение `deleted` не входит в список, пустое значение не проходит проверку обязательного поля:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Data\Result;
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

foreach (['deleted', ''] as $status)
{
    $result = new Result();
    DemoUnitTable::checkFields($result, null, ['STATUS' => $status]);

    echo $result->getErrors()[0]->getCode() . "\n";
}
```

Код выведет:

```text
BX_INVALID_VALUE
BX_EMPTY_REQUIRED
```

**Пример 2.** Код задает список числами и проверяет число `2` и строку `'2'`. Строка не проходит строгое сравнение:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Data\Result;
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
            (new EnumField('LEVEL'))->configureValues([1, 2, 3]),
        ];
    }
}

foreach ([2, '2'] as $level)
{
    $result = new Result();
    DemoUnitTable::checkFields($result, null, ['LEVEL' => $level]);

    var_dump($result->isSuccess());
}
```

Код выведет:

```text
bool(true)
bool(false)
```

**Пример 3.** Код показывает SQL таблицы, которую создаст `createDbTable`. Длина колонки `STATUS` равна длине значения `archived`:

```php
<?php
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
            (new EnumField('STATUS'))->configureValues(['draft', 'active', 'archived']),
        ];
    }
}

echo DemoUnitTable::getEntity()->compileDbTableStructureDump()[0];
```

Код выведет для MySQL:

```text
CREATE TABLE IF NOT EXISTS `demo_api_units` (`ID` int NOT NULL AUTO_INCREMENT, `STATUS` varchar(8) NOT NULL, PRIMARY KEY(`ID`))
```

## Смотрите также

- [EnumField::getValues](get-values.md)
- [ScalarField::configureRequired](../scalar-field/configure-required.md)
- [DataManager::checkFields](../../data/data-manager/check-fields.md)

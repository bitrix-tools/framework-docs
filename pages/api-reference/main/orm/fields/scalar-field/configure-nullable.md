---
title: Разрешить значение NULL ScalarField::configureNullable
description: Метод ScalarField::configureNullable разрешает полю значение NULL. Метод createDbTable создает колонку такого поля без NOT NULL, а ORM сохраняет значение null в базу данных как NULL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::configureNullable` разрешает полю значение `NULL`. По умолчанию поле `NULL` не допускает.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function configureNullable($value = true)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | `bool` | Разрешает `NULL` при `true` и запрещает при `false`. Метод приводит значение к `bool`. По умолчанию — `true` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Метод [Entity::createDbTable](../../entity/create-db-table.md) создает колонку без `NOT NULL`. Колонка поля без этой настройки получает `NOT NULL`.
- Поля `IntegerField`, `FloatField`, `StringField`, `TextField`, `BooleanField`, `EnumField`, `DateField` и `DatetimeField` передают `null` в базу данных без преобразования. Поля [ArrayField](../array-field/index.md) и `JsonField` кодируют значение до записи, поэтому `null` попадает в базу данных закодированной строкой: `null` в формате JSON, `N;` в формате PHP. Условие `where` с `null` для формата JSON такие записи не находит. Без настройки поле преобразует `null` по своему типу.
- Валидатор [LengthValidator](../validators/length-validator/index.md) пропускает значение `null`.
- Методы [getGetterTypeHint](get-getter-type-hint.md) и [getSetterTypeHint](get-setter-type-hint.md) добавляют к типу `null|`.

Обязательность поля задает отдельный метод [configureRequired](configure-required.md).

## Примеры

**Пример.** Код описывает поле `NAME` с `NULL` и поле `CODE` без него и выводит запрос на создание таблицы. Таблицу код не создает:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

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
            new StringField('CODE'),
            (new StringField('NAME'))->configureNullable(),
        ];
    }
}

echo DemoUnitTable::getEntity()->compileDbTableStructureDump()[0];
```

На соединении без параметра `engine` код выведет:

```text
CREATE TABLE IF NOT EXISTS `demo_api_units` (`ID` int NOT NULL AUTO_INCREMENT, `CODE` varchar(255) NOT NULL, `NAME` varchar(255), PRIMARY KEY(`ID`))
```

## Смотрите также

- [ScalarField::isNullable](is-nullable.md)
- [ScalarField::configureRequired](configure-required.md)
- [Entity::compileDbTableStructureDump](../../entity/compile-db-table-structure-dump.md)

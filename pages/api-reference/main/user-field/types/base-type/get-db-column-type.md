---
title: Получить тип колонки в базе данных BaseType::getDbColumnType
description: Абстрактный метод BaseType::getDbColumnType возвращает тип колонки, в которой хранится значение одиночного пользовательского поля. Наследник обязан его реализовать.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getDbColumnType` возвращает SQL-тип колонки для значения поля. Метод абстрактный — реализуйте его в своем типе, если наследуете `BaseType` напрямую.

Ядро вызывает метод, когда создает поле. Метод `CUserTypeEntity::Add` добавляет колонку этого типа в таблицу значений объекта.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
abstract public static function getDbColumnType(): string
```

## Параметры

Нет параметров. Менеджер полей передает в вызов массив с описанием поля, но сигнатура не объявляет этот параметр.

## Возвращаемое значение

Реализация возвращает строку с типом колонки, например `varchar(10)`. Если вернуть пустую строку, `CUserTypeEntity::Add` не создаст поле и вернет `false`.

## Особенности

- Тип колонки зависит от базы данных. Стройте его методом `getColumnTypeByField` объекта [SqlHelper](../../../db/sql-helper/index.md), чтобы тип поля работал и в MySQL, и в PostgreSQL. Так устроены типы `StringType`, `IntegerType` и `EnumType`. Метод `getColumnTypeByField` берет длину строковой колонки из валидатора `LengthValidator`.
- Для множественного поля `CUserTypeEntity::Add` не вызывает `getDbColumnType`. Колонка такого поля всегда текстовая. Колонку для отдельных значений ядро выбирает по ключу `BASE_TYPE` описания типа.

## Примеры

**Пример.** Тип хранит код единицы измерения в строковой колонке на десять символов. Менеджер возвращает тип колонки для одиночного и множественного поля:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\EventManager;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Fields\Validators\LengthValidator;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    public static function getDbColumnType(): string
    {
        $helper = Application::getConnection()->getSqlHelper();
        $field = (new StringField('CODE'))->addValidator(new LengthValidator(null, 10));

        return $helper->getColumnTypeByField($field);
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $USER_FIELD_MANAGER;

foreach (['N', 'Y'] as $multiple)
{
    $columnType = $USER_FIELD_MANAGER->getUtsDBColumnType([
        'USER_TYPE_ID' => 'demo_unit',
        'MULTIPLE' => $multiple,
    ]);

    echo $multiple . ': ' . $columnType . PHP_EOL;
}
```

В MySQL код выведет:

```text
N: varchar(10)
Y: text
```

## Смотрите также

- [Как создать свой тип](index.md#custom-type)
- [SqlHelper::getColumnTypeByField](../../../db/sql-helper/get-column-type-by-field.md)
- [Как создать новое поле](../../../../../cms-basics/userfields.md#add-field)

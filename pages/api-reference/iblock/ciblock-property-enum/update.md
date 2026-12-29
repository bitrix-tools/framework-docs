---
title: Изменить вариант списка CIBlockPropertyEnum::Update
description: 'Метод CIBlockPropertyEnum::Update изменяет вариант свойства-списка и возвращает признак успеха. Допустимые ключи, ключ EXTERNAL_ID, сброс кеша и поведение для несуществующего ID.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockPropertyEnum::Update` изменяет поля варианта свойства-списка. Метод статический, его вызывают через имя класса. Метода `getLastError` у класса нет, поэтому причину отказа метод не сообщает.

Сигнатура метода в классе `CIBlockPropertyEnum`:

```php
public static function Update($ID, $arFields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает `ID` варианта. Метод приводит значение к целому числу |
| arFields\* | `array` | Задает поля варианта. Метод меняет только переданные ключи |

## Ключи массива полей {#fields}

Метод передает в обновление все ключи, для которых есть колонка в таблице вариантов.

#|
|| **Ключ** | **Описание** ||
|| PROPERTY_ID | Задает `ID` свойства, которому вариант уже принадлежит. Метод записывает значение в колонку `PROPERTY_ID`, поэтому другой `ID` перенесет вариант в другое свойство. Этот же ключ нужен, чтобы метод сбросил тег кеша вариантов свойства ||
|| ID | Не передавайте. Колонка `ID` есть в таблице вариантов, поэтому метод запишет новое значение в идентификатор варианта, а значения элементов останутся со старым `ID` ||
|| VALUE | Задает новый текст варианта. Пустое значение метод отклоняет ||
|| DEF | Задает вариант по умолчанию. Значение `Y` метод сохраняет, любое другое записывает как `N` ||
|| SORT | Задает индекс сортировки варианта ||
|| XML_ID | Задает внешний код варианта ||
|| EXTERNAL_ID | Второе имя ключа `XML_ID`. Метод переписывает значение в `XML_ID` до записи ||
|| TMP_ID | Задает временный идентификатор варианта ||
|#

## Возвращаемое значение

Метод возвращает `true`, если обновление прошло, и `false`, если ключ `VALUE` передан с пустым значением. Для несуществующего `ID` метод возвращает `true`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\DB\DuplicateEntryException` | Внешний код `XML_ID` уже занят в этом же свойстве |

## Особенности

- Тег кеша `iblock_property_enum_<ID свойства>` метод сбрасывает, только если в массиве есть `PROPERTY_ID` с положительным значением. Без этого ключа компоненты могут получить старый текст варианта из кеша. Передавайте `PROPERTY_ID` при каждом вызове.

- Если управляемый кеш компонентов включен, а ключа `PROPERTY_ID` в массиве нет, PHP выводит предупреждение о неопределенном ключе. Метод читает этот ключ, чтобы решить, сбрасывать ли тег.

- Ключ `DEF` со значением `Y` не снимает признак по умолчанию с других вариантов свойства. У свойства-списка с одиночным выбором за единственным значением по умолчанию следит вызывающий код.

- Метод сбрасывает каталог `b_iblock_property_enum` управляемого кеша и кеш ORM-класса `PropertyEnumerationTable`.

- Права пользователя метод не проверяет.

## Примеры

Пример создает инфоблок типа `news` с кодом `demo_enum_update` и свойство-список в нем, меняет текст и сортировку варианта, проверяет отказ на пустом `VALUE` и ответ для несуществующего `ID`. Инфоблок удаляется в блоке `finally`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();
$iblockId = null;

try
{
    $iblockId = $iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_enum_update',
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException(strip_tags($iblock->getLastError()));
    }

    $property = new CIBlockProperty();

    $propertyId = $property->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Размер',
        'CODE' => 'SIZE',
        'PROPERTY_TYPE' => 'L',
    ]);

    if (!$propertyId)
    {
        throw new RuntimeException(strip_tags($property->getLastError()));
    }

    $enumId = CIBlockPropertyEnum::Add([
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Маленький',
        'SORT' => 100,
    ]);

    $updated = CIBlockPropertyEnum::Update($enumId, [
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Большой',
        'SORT' => 200,
    ]);

    $rejected = CIBlockPropertyEnum::Update($enumId, ['VALUE' => '']);
    $missing = CIBlockPropertyEnum::Update(0, [
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Неизмененный',
    ]);

    $row = CIBlockPropertyEnum::GetList([], ['ID' => $enumId])->Fetch();

    echo 'Изменено: ', var_export($updated, true), PHP_EOL;
    echo 'Стало: ', $row['VALUE'], ' | ', $row['SORT'], PHP_EOL;
    echo 'Пустой VALUE: ', var_export($rejected, true), PHP_EOL;
    echo 'Несуществующий ID: ', var_export($missing, true), PHP_EOL;
}
finally
{
    if ($iblockId)
    {
        CIBlock::Delete($iblockId);
    }
}
```

Код выведет:

```text
Изменено: true
Стало: Большой | 200
Пустой VALUE: false
Несуществующий ID: true
```

## Смотрите также

- [Добавить вариант списка](add.md)
- [Удалить вариант списка](delete.md)
- [Добавить варианты в существующий список](../../../modules/iblocks/setup.md#add-enum-values)

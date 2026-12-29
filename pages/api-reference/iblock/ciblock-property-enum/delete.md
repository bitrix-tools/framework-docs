---
title: Удалить вариант списка CIBlockPropertyEnum::Delete
description: 'Метод CIBlockPropertyEnum::Delete удаляет вариант свойства-списка и всегда возвращает true. Поведение для несуществующего ID, значения элементов и сброс кеша.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockPropertyEnum::Delete` удаляет вариант свойства-списка. Метод статический, его вызывают через имя класса.

Сигнатура метода в классе `CIBlockPropertyEnum`:

```php
public static function Delete($ID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает `ID` варианта. Метод приводит значение к целому числу |

## Возвращаемое значение

Метод всегда возвращает `true`, в том числе для несуществующего `ID`.

## Особенности

- Проверить, что вариант удален, можно повторным чтением через [GetList](get-list.md). Отказа метод не сообщает.

- Метод удаляет только запись варианта. Значения элементов, которые ссылаются на этот вариант, он не меняет, поэтому в свойстве элемента остается ссылка на удаленный вариант.

- Тег кеша `iblock_property_enum_<ID свойства>` метод не сбрасывает. Он очищает каталог `b_iblock_property_enum` управляемого кеша и кеш ORM-класса `PropertyEnumerationTable`. Пока не истечет кеш компонента, компоненты могут показывать удаленный вариант. Тег сбрасывает вызывающий код методом `Application::getInstance()->getTaggedCache()->clearByTag()`.

- Чтобы заменить весь набор вариантов свойства сразу, используют `CIBlockProperty::UpdateEnum()`. Метод принимает `ID` свойства и массив вариантов, ключ массива — `ID` существующего варианта. Варианты, которых в массиве нет, метод по умолчанию удаляет, даже если они выбраны у элементов. За это отвечает параметр `$bForceDelete`.

- Права пользователя метод не проверяет.

## Примеры

Пример создает инфоблок типа `news` с кодом `demo_enum_delete` и свойство-список с двумя вариантами, удаляет один из них и считает оставшиеся. Инфоблок удаляется в блоке `finally`.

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
        'CODE' => 'demo_enum_delete',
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

    $firstId = CIBlockPropertyEnum::Add([
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Маленький',
        'SORT' => 100,
    ]);

    CIBlockPropertyEnum::Add([
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Большой',
        'SORT' => 200,
    ]);

    $count = static function () use ($propertyId)
    {
        $variants = CIBlockPropertyEnum::GetList([], ['PROPERTY_ID' => $propertyId]);
        $total = 0;

        while ($variants->Fetch())
        {
            $total++;
        }

        return $total;
    };

    $before = $count();
    $deleted = CIBlockPropertyEnum::Delete($firstId);
    $after = $count();
    $repeated = CIBlockPropertyEnum::Delete($firstId);

    echo 'До удаления: ', $before, PHP_EOL;
    echo 'После удаления: ', $after, PHP_EOL;
    echo 'Удаление: ', var_export($deleted, true), PHP_EOL;
    echo 'Повторное удаление: ', var_export($repeated, true), PHP_EOL;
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
До удаления: 2
После удаления: 1
Удаление: true
Повторное удаление: true
```

## Смотрите также

- [Добавить вариант списка](add.md)
- [Изменить вариант списка](update.md)

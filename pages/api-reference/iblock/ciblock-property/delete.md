---
title: Удалить свойство CIBlockProperty::Delete
description: 'Метод CIBlockProperty::Delete удаляет свойство инфоблока с вариантами списка, значениями и файлами у всех элементов. Порядок событий, отмена удаления, кеш и возвращаемое значение.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockProperty::Delete` удаляет свойство инфоблока вместе с вариантами списка, значениями у всех элементов и файлами значений. Удаление необратимо.

Сигнатура метода в классе `CIBlockProperty`:

```php
public static function Delete($ID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает идентификатор свойства. Значение приводится к целому числу |

## Возвращаемое значение {#value}

Метод возвращает `false`, если идентификатор не больше нуля, если удаление отменил обработчик события и если запрос на удаление вариантов, значений, привязок или самой записи свойства завершился ошибкой. При успехе метод возвращает объект результата последнего запроса на удаление записи свойства, поэтому сравнивайте результат с `false`, а не с `true`.

Для несуществующего идентификатора метод выполняет запросы к таблицам значений и к таблице свойств. Запросы не находят строк, но метод не возвращает `false`. Проверяйте, что свойство было, до вызова метода.

## Особенности

-  Метод не проверяет права пользователя и не открывает транзакцию. Удаление затрагивает таблицу свойств, таблицу вариантов, привязку к разделам и таблицы значений элементов.

-  Отменить удаление может обработчик события `OnBeforeIBlockPropertyDelete`. Причина отмены лежит в исключении приложения, его читают методом `$APPLICATION->GetException()`, а не методом `getLastError`.

-  События вызываются по порядку: `OnBeforeIBlockPropertyDelete`, `OnIBlockPropertyDelete`, `OnAfterIBlockPropertyDelete`. Обработчик последнего события получает массив полей удаленного свойства. Для несуществующего идентификатора события тоже вызываются, но обработчик `OnAfterIBlockPropertyDelete` получает `false` вместо массива полей.

-  Для свойства-файла метод удаляет файлы значений у всех элементов. Файлы других свойств он не трогает.

-  Для инфоблока версии 2 метод удаляет колонки `PROPERTY_<ID>` и `DESCRIPTION_<ID>` из таблицы значений элементов.

-  После удаления метод сбрасывает тег инфоблока и кеш таблицы свойств.

## Примеры

Пример создает инфоблок и свойство, удаляет свойство и выводит результат удаления. Повторный вызов на удаленном свойстве показывает, что метод не считает это ошибкой.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 0;

try
{
    $iblock = new CIBlock();
    $iblockId = $iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_property_delete',
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $property = new CIBlockProperty();
    $propertyId = $property->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Ключевые слова',
        'CODE' => 'KEYWORDS',
        'PROPERTY_TYPE' => 'S',
        'MULTIPLE' => 'Y',
    ]);

    if (!$propertyId)
    {
        throw new RuntimeException($property->getLastError());
    }

    echo 'Удаление свойства: ', var_export((bool)CIBlockProperty::Delete($propertyId), true), PHP_EOL;

    $repeat = CIBlockProperty::Delete($propertyId);
    echo 'Повторное удаление не вернуло false: ', var_export($repeat !== false, true), PHP_EOL;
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
Удаление свойства: true
Повторное удаление не вернуло false: true
```

## Смотрите также

- [Изменить и удалить свойство](../../../modules/iblocks/setup.md#update-delete-property)
- [Изменить свойство](update.md)
- [События разделов, свойств и инфоблоков](../../../modules/iblocks/events.md#other-events)

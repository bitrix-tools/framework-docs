---
title: Добавить вариант списка CIBlockPropertyEnum::Add
description: 'Метод CIBlockPropertyEnum::Add добавляет вариант свойства-списка и возвращает его идентификатор. Допустимые ключи, значение DEF, случайный внешний код и исключение при занятом XML_ID.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockPropertyEnum::Add` добавляет вариант свойства-списка и возвращает его идентификатор. Метод статический, его вызывают через имя класса. Метода `getLastError` у класса нет, поэтому причину отказа метод не сообщает.

Сигнатура метода в классе `CIBlockPropertyEnum`:

```php
public static function Add($arFields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arFields\* | `array` | Задает поля варианта |

## Ключи массива полей {#fields}

Метод оставляет в массиве только ключи из списка ниже. Остальные ключи он отбрасывает.

#|
|| **Ключ** | **Описание** ||
|| PROPERTY_ID\* | Задает `ID` свойства-списка. Существование свойства и его тип метод не проверяет ||
|| VALUE\* | Задает текст варианта. Пустое значение метод отклоняет, вариант не создается ||
|| DEF | Задает вариант по умолчанию. Значение `Y` метод сохраняет, любое другое записывает как `N`. Значение по умолчанию — `N`, его задает таблица базы данных ||
|| SORT | Задает индекс сортировки варианта. Значение по умолчанию — `500`, его задает таблица базы данных ||
|| XML_ID | Задает внешний код варианта. Код должен быть свободен в этом свойстве. Без ключа метод создает случайный код ||
|| TMP_ID | Задает временный идентификатор варианта ||
|#

## Возвращаемое значение

Метод возвращает `ID` созданного варианта. Если текст варианта `VALUE` пустой, метод возвращает `false` и вариант не создает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\DB\DuplicateEntryException` | Внешний код `XML_ID` уже занят в этом же свойстве |

## Особенности

- Ключ `EXTERNAL_ID` метод отбрасывает до записи, потому что оставляет только ключи из списка. При добавлении внешний код задают ключом `XML_ID`. В методе `Update` ключ `EXTERNAL_ID` работает и переписывается в `XML_ID`.

- Без ключа `XML_ID` метод создает случайный код из `md5` и `uniqid`. Такой код нечитаем, поэтому задавайте внешний код сами, если ищете вариант по нему.

- Ключ `DEF` со значением `Y` не снимает этот признак с других вариантов свойства. У свойства-списка с одиночным выбором за единственным значением по умолчанию следит вызывающий код.

- Существование свойства и его тип метод не проверяет, вариант создается и для несуществующего `PROPERTY_ID`. Метод [GetList](get-list.md) такой вариант не вернет, потому что соединяет варианты со свойствами.

- Для записи вариантов ORM-метод `PropertyEnumerationTable::add()` не подходит. Он не сбрасывает кеш `b_iblock_property_enum`, поэтому в инфоблоке с версией хранения свойств 2 компоненты могут получить пустой текст нового варианта, пока кеш не обновится. Кроме того, ORM-метод требует внешний код `XML_ID`, уникальный среди вариантов всех свойств-списков. Метод `CIBlockPropertyEnum::Add` следит за уникальностью кода только внутри одного свойства, за нее отвечает уникальный индекс по `PROPERTY_ID` и `XML_ID`. Подробнее — в разделе [Добавить варианты в существующий список](../../../modules/iblocks/setup.md#add-enum-values).

- Метод сбрасывает каталог `b_iblock_property_enum` управляемого кеша и тег `iblock_property_enum_<ID свойства>`, затем очищает кеш ORM-класса `PropertyEnumerationTable`.

- Права пользователя метод не проверяет.

## Примеры

Пример добавляет вариант в свойство-список существующего инфоблока. Модуль `iblock` уже подключен, в переменной `$propertyId` лежит `ID` свойства.

```php
$added = CIBlockPropertyEnum::Add([
    'PROPERTY_ID' => $propertyId,
    'VALUE' => 'Маленький',
    'XML_ID' => 'small',
    'SORT' => 100,
]);

if (!$added)
{
    throw new RuntimeException('Вариант не добавлен');
}

echo 'Вариант добавлен: ', $added, PHP_EOL;
```

### Создать вариант во временном инфоблоке

Пример создает инфоблок типа `news` с кодом `demo_enum_add` и свойство-список в нем, добавляет вариант, проверяет отказ на пустом `VALUE` и удаляет инфоблок в блоке `finally`.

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
        'CODE' => 'demo_enum_add',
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

    $added = CIBlockPropertyEnum::Add([
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Маленький',
        'SORT' => 100,
    ]);

    $rejected = CIBlockPropertyEnum::Add([
        'PROPERTY_ID' => $propertyId,
        'VALUE' => '',
    ]);

    $row = CIBlockPropertyEnum::GetList([], ['ID' => $added])->Fetch();

    echo 'Вариант добавлен: ', $row ? 'да' : 'нет', PHP_EOL;
    echo 'Пустой VALUE: ', var_export($rejected, true), PHP_EOL;
    echo 'Внешний код задан: ', ($row['XML_ID'] ?? '') !== '' ? 'да' : 'нет', PHP_EOL;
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
Вариант добавлен: да
Пустой VALUE: false
Внешний код задан: да
```

## Смотрите также

- [Изменить вариант списка](update.md)
- [Удалить вариант списка](delete.md)
- [Добавить варианты в существующий список](../../../modules/iblocks/setup.md#add-enum-values)

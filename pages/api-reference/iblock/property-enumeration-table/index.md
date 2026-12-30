---
title: PropertyEnumerationTable — ORM-класс вариантов значений свойств-списков
description: 'Класс Bitrix\Iblock\PropertyEnumerationTable читает через ORM варианты значений свойств типа «Список»: текст, внешний код, сортировку, признак значения по умолчанию и связь со свойством.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Iblock`

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `PropertyEnumerationTable` — ORM-класс таблицы вариантов значений свойств инфоблоков типа «Список». Одна запись — один вариант свойства: текст, внешний код, порядок сортировки и признак варианта по умолчанию. Класс работает с вариантами свойств всех инфоблоков.

## Когда использовать

Используйте класс, чтобы читать варианты значений свойств-списков через ORM.

- Читаете варианты свойства в порядке сортировки и их внешние коды `XML_ID`.
- Находите `ID` варианта по внешнему коду при записи значения свойства через ORM.
- Получаете вариант по умолчанию по признаку `DEF`.

Для записи вариантов используйте классический API: [CIBlockPropertyEnum](../ciblock-property-enum/index.md), его методы [Add](../ciblock-property-enum/add.md), [Update](../ciblock-property-enum/update.md) и [Delete](../ciblock-property-enum/delete.md), а для всего набора вариантов — [CIBlockProperty::UpdateEnum](../ciblock-property/update-enum.md).

Запись через ORM отличается от `CIBlockPropertyEnum::Add`:

- `XML_ID` уникален среди вариантов всех свойств, иначе ошибка в результате.
- Без `XML_ID` сохраняется пустой код, а второй такой вариант у того же свойства выбрасывает `DuplicateEntryException`.
- Кеш вариантов классического API не сбрасывается.

Классический метод разрешает одинаковый `XML_ID` у разных свойств, а без кода создает случайный код.

Права пользователя не проверяют ни ORM-запрос, ни [CIBlockPropertyEnum::GetList()](../ciblock-property-enum/get-list.md). Перед выводом проверьте право на инфоблок методом [CIBlock::GetPermission()](../ciblock/get-permission.md).

## Поля {#fields}

Карта полей описывает вариант значения свойства-списка. В колонке «Тип» указан класс поля ORM.

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор варианта. Часть первичного ключа, значение назначается автоматически |
| `PROPERTY_ID` | `IntegerField` | Идентификатор свойства. Часть первичного ключа |
| `VALUE` | `StringField` | Текст варианта. Обязательное поле, не длиннее 255 символов |
| `DEF` | `BooleanField` | Признак варианта по умолчанию, `Y` или `N`. По умолчанию — `N` |
| `SORT` | `IntegerField` | Порядок сортировки варианта. По умолчанию — `500` |
| `XML_ID` | `StringField` | Внешний код варианта, не длиннее 200 символов |
| `TMP_ID` | `StringField` | Временный код варианта, не длиннее 40 символов |

### Связи

Связи присоединяют связанные записи в том же запросе. Чтобы получить связь, укажите ее в `select`.

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `PROPERTY` | [`PropertyTable`](../property-table/index.md) | Свойство, которому принадлежит вариант, связь по полю `PROPERTY_ID` |

## Особенности {#features}

- Первичный ключ записи составной — `ID` и `PROPERTY_ID`. Метод `getById()` принимает массив первичного ключа, а с одним числом выбрасывает `ArgumentException`. Чтобы получить вариант по одному `ID`, используйте `getRow()` с фильтром `['=ID' => $id]`.

- `XML_ID` уникален внутри свойства, а не во всей таблице: база данных запрещает одинаковый код только внутри одного свойства, уникальный индекс построен по `PROPERTY_ID` и `XML_ID`. У разных свойств коды могут совпадать. Поэтому в поиске по `XML_ID` указывайте и свойство, например `=PROPERTY_ID` или связь `PROPERTY` с условиями `=PROPERTY.CODE` и `=PROPERTY.IBLOCK_ID`.

- Кеш ORM-запросов `PropertyEnumerationTable` сбрасывают методы записи класса, а также `CIBlockPropertyEnum::Add`, `CIBlockPropertyEnum::Update`, `CIBlockPropertyEnum::Delete` и `CIBlockProperty::UpdateEnum`.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Своих методов выборки и записи класс не объявляет, он задает поля и связи таблицы.

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getById`, `getRow`, `getCount`, `query`, методы записи `add`, `update`, `delete` и метод `cleanCache` работают как в классе [DataManager](../../main/orm/data/data-manager/index.md).

## Примеры

Первый пример читает варианты существующего свойства-списка. Остальные примеры создают временный инфоблок и варианты классическим API и удаляют их в блоке `finally`.

### Прочитать варианты свойства по порядку сортировки

Пример читает первые пять вариантов свойства-списка с `ID` `23` в порядке сортировки.

```php
<?php
use Bitrix\Iblock\PropertyEnumerationTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$variants = PropertyEnumerationTable::getList([
    'select' => ['VALUE', 'SORT'],
    'filter' => ['=PROPERTY_ID' => 23],
    'order' => ['SORT' => 'ASC', 'ID' => 'ASC'],
    'limit' => 5,
])->fetchAll();

foreach ($variants as $row)
{
    echo $row['VALUE'], ', сортировка: ', $row['SORT'], PHP_EOL;
}
```

Например:

```text
XS, сортировка: 100
S, сортировка: 200
M, сортировка: 300
L, сортировка: 400
XL, сортировка: 500
```

### Найти ID варианта по внешнему коду

Код находит вариант свойства `COLOR` с внешним кодом `red` через связь `PROPERTY` и сверяет найденный `ID` с идентификатором созданного варианта.

```php
<?php
use Bitrix\Iblock\PropertyEnumerationTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_enum_xml_id';
$iblock = new CIBlock();
$iblockId = 0;

try
{
    $type->Add([
        'ID' => $typeId,
        'SECTIONS' => 'Y',
        'LANG' => ['ru' => ['NAME' => 'Демонстрационный тип', 'SECTION_NAME' => 'Разделы', 'ELEMENT_NAME' => 'Элементы']],
    ]);

    $iblockId = (int)$iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_enum_xml_id',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $property = new CIBlockProperty();
    $propertyId = (int)$property->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Цвет',
        'CODE' => 'COLOR',
        'PROPERTY_TYPE' => 'L',
    ]);

    $variantId = (int)CIBlockPropertyEnum::Add([
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Красный',
        'XML_ID' => 'red',
        'SORT' => 100,
    ]);
    CIBlockPropertyEnum::Add([
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Синий',
        'XML_ID' => 'blue',
        'SORT' => 200,
    ]);

    $variant = PropertyEnumerationTable::getList([
        'select' => ['ID'],
        'filter' => [
            '=PROPERTY.IBLOCK_ID' => $iblockId,
            '=PROPERTY.CODE' => 'COLOR',
            '=XML_ID' => 'red',
        ],
        'limit' => 1,
    ])->fetch();

    echo 'ID найден: ', ($variant !== false && (int)$variant['ID'] === $variantId) ? 'да' : 'нет', PHP_EOL;
}
finally
{
    if ($iblockId > 0)
    {
        CIBlock::Delete($iblockId);
    }
    CIBlockType::Delete($typeId);
}
```

Код выведет:

```text
ID найден: да
```

### Получить вариант по умолчанию

Код отбирает вариант свойства с признаком `DEF` `Y` и выводит его текст.

```php
<?php
use Bitrix\Iblock\PropertyEnumerationTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_enum_default';
$iblock = new CIBlock();
$iblockId = 0;

try
{
    $type->Add([
        'ID' => $typeId,
        'SECTIONS' => 'Y',
        'LANG' => ['ru' => ['NAME' => 'Демонстрационный тип', 'SECTION_NAME' => 'Разделы', 'ELEMENT_NAME' => 'Элементы']],
    ]);

    $iblockId = (int)$iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_enum_default',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $property = new CIBlockProperty();
    $propertyId = (int)$property->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Цвет',
        'CODE' => 'COLOR',
        'PROPERTY_TYPE' => 'L',
    ]);

    CIBlockPropertyEnum::Add([
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Красный',
        'XML_ID' => 'red',
        'DEF' => 'Y',
        'SORT' => 100,
    ]);
    CIBlockPropertyEnum::Add([
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Синий',
        'XML_ID' => 'blue',
        'SORT' => 200,
    ]);

    $default = PropertyEnumerationTable::getList([
        'select' => ['VALUE'],
        'filter' => ['=PROPERTY_ID' => $propertyId, '=DEF' => 'Y'],
        'limit' => 1,
    ])->fetch();

    echo 'Вариант по умолчанию: ', $default ? $default['VALUE'] : 'не найден', PHP_EOL;
}
finally
{
    if ($iblockId > 0)
    {
        CIBlock::Delete($iblockId);
    }
    CIBlockType::Delete($typeId);
}
```

Код выведет:

```text
Вариант по умолчанию: Красный
```

### Получить вариант по одному идентификатору

Код получает вариант методом `getRow()` с фильтром `=ID`.

```php
<?php
use Bitrix\Iblock\PropertyEnumerationTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_enum_by_id';
$iblock = new CIBlock();
$iblockId = 0;

try
{
    $type->Add([
        'ID' => $typeId,
        'SECTIONS' => 'Y',
        'LANG' => ['ru' => ['NAME' => 'Демонстрационный тип', 'SECTION_NAME' => 'Разделы', 'ELEMENT_NAME' => 'Элементы']],
    ]);

    $iblockId = (int)$iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_enum_by_id',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $property = new CIBlockProperty();
    $propertyId = (int)$property->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Цвет',
        'CODE' => 'COLOR',
        'PROPERTY_TYPE' => 'L',
    ]);

    $variantId = (int)CIBlockPropertyEnum::Add([
        'PROPERTY_ID' => $propertyId,
        'VALUE' => 'Красный',
        'XML_ID' => 'red',
        'SORT' => 100,
    ]);

    $variant = PropertyEnumerationTable::getRow([
        'select' => ['ID', 'VALUE', 'XML_ID'],
        'filter' => ['=ID' => $variantId],
    ]);

    if ($variant)
    {
        echo 'Вариант: ', $variant['VALUE'], ', внешний код: ', $variant['XML_ID'], PHP_EOL;
    }
    else
    {
        echo 'Вариант не найден', PHP_EOL;
    }
}
finally
{
    if ($iblockId > 0)
    {
        CIBlock::Delete($iblockId);
    }
    CIBlockType::Delete($typeId);
}
```

Код выведет:

```text
Вариант: Красный, внешний код: red
```

## Смотрите также

- [Найти вариант списка](../../../modules/iblocks/property-values.md#find-enum-by-xml-id)
- [Добавить варианты в существующий список](../../../modules/iblocks/setup.md#add-enum-values)
- [Создать свойство-список](../../../modules/iblocks/setup.md#list-property)
- [PropertyTable](../property-table/index.md)
- [CIBlockPropertyEnum](../ciblock-property-enum/index.md)
- [CIBlockProperty::UpdateEnum](../ciblock-property/update-enum.md)
- [DataManager](../../main/orm/data/data-manager/index.md)

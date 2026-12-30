---
title: SectionElementTable — ORM-класс привязок элементов к разделам
description: 'Класс Bitrix\Iblock\SectionElementTable читает через ORM привязки элементов к разделам инфоблоков: разделы элемента, элементы раздела и число привязанных элементов.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Iblock`

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `SectionElementTable` — ORM-класс привязок элементов к разделам инфоблоков. Одна запись — одна привязка элемента к разделу. Поле `IBLOCK_SECTION_ID` класса [ElementTable](../element-table/index.md) хранит только основной раздел, а `SectionElementTable` хранит все привязки элемента. Элемент, привязанный к нескольким разделам, занимает несколько строк: при подсчете элементов не считайте его дважды.

Условия по инфоблоку в классе нет. Ограничивайте выборку условием `=IBLOCK_ELEMENT.IBLOCK_ID` или идентификаторами элементов и разделов.

## Когда использовать

Используйте класс, чтобы читать привязки элементов к разделам через ORM.

- Получаете разделы элемента с названиями через связь `IBLOCK_SECTION`.
- Получаете элементы раздела с условиями по полям элемента через связь `IBLOCK_ELEMENT`.
- Считаете привязанные элементы по разделам одним запросом с группировкой.

Классический аналог — метод [CIBlockElement::GetElementGroups()](../ciblock-element/get-element-groups.md).

Для записи привязок используйте классический API: [CIBlockElement::SetElementSection()](../ciblock-element/set-element-section.md) или [CIBlockElement::Update()](../ciblock-element/update.md) с полем `IBLOCK_SECTION`.

ORM-запрос не проверяет права пользователя. Права пользователя не учитывает и [CIBlockElement::GetElementGroups()](../ciblock-element/get-element-groups.md): право на инфоблок проверяйте методом [CIBlock::GetPermission()](../ciblock/get-permission.md).

## Поля {#fields}

В колонке «Тип» указан класс поля ORM.

| Поле | Тип | Описание |
| --- | --- | --- |
| `IBLOCK_SECTION_ID` | `IntegerField` | Идентификатор раздела. Часть первичного ключа |
| `IBLOCK_ELEMENT_ID` | `IntegerField` | Идентификатор элемента. Часть первичного ключа |
| `ADDITIONAL_PROPERTY_ID` | `IntegerField` | Идентификатор свойства типа «Привязка к разделам» у привязки через свойство |

У обычной привязки поле `ADDITIONAL_PROPERTY_ID` пустое. Привязка через свойство типа «Привязка к разделам» хранится отдельной строкой с идентификатором свойства. Чтобы получить только разделы элемента, добавьте в фильтр условие `'=ADDITIONAL_PROPERTY_ID' => null`.

У одной пары «раздел — элемент» может быть две строки: обычная привязка и привязка через свойство. Первичный ключ у них одинаковый, поэтому `fetchCollection()` дает один объект вместо двух. Читайте все привязки через `fetchAll()` или ставьте условие по `ADDITIONAL_PROPERTY_ID`.

### Связи {#relations}

Связи присоединяют связанные записи в том же запросе. Чтобы получить связь, укажите ее в `select`.

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `IBLOCK_SECTION` | [SectionTable](../section-table/index.md) | Раздел привязки, связь по полю `IBLOCK_SECTION_ID` |
| `IBLOCK_ELEMENT` | [ElementTable](../element-table/index.md) | Элемент привязки, связь по полю `IBLOCK_ELEMENT_ID` |

Связь `REGULAR_ELEMENT` служебная, ее использует связь разделов с элементами. Запрос с полем этой связи, например `REGULAR_ELEMENT.NAME`, завершается ошибкой PHP `Error`. В прямой выборке используйте связь `IBLOCK_ELEMENT` с условием по `ADDITIONAL_PROPERTY_ID`.

## Особенности {#features}

Раздел описывает запись через ORM и кеш запроса.

### Запись через ORM

Метод `add()` не проверяет дубли и добавляет вторую такую же привязку. Метод `delete()` принимает первичный ключ из полей `IBLOCK_SECTION_ID` и `IBLOCK_ELEMENT_ID` и удаляет все строки с этой парой, в том числе привязку через свойство. Поля элемента `IBLOCK_SECTION_ID` и `IN_SECTIONS` после удаления привязки не меняются, даже если удалена привязка к основному разделу.

### Кеш запроса

Методы `CIBlockElement` записывают привязки прямым SQL и не сбрасывают кеш ORM-запроса этого класса. Если запрос `getList()` использует ключ `cache`, после записи через `CIBlockElement` вызовите `SectionElementTable::cleanCache()`.

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Своих методов класс не объявляет: он описывает поля и связи таблицы.

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getById`, `getRow`, `getCount`, `query`, методы записи `add`, `update`, `delete` и метод `cleanCache` работают как в классе [DataManager](../../main/orm/data/data-manager/index.md).

## Примеры

Первый пример читает привязки элемента инфоблока `2` «Одежда». Второй и третий создают временный инфоблок классическим API и удаляют его в блоке `finally`.

### Получить разделы элемента с названиями

Код выбирает привязки элемента с символьным кодом `pants-striped-flight` из инфоблока `2` и выводит название раздела через связь `IBLOCK_SECTION`. Условие `=ADDITIONAL_PROPERTY_ID` оставляет только обычные привязки.

```php
<?php
use Bitrix\Iblock\SectionElementTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$sections = SectionElementTable::getList([
    'select' => ['IBLOCK_SECTION_ID', 'SECTION_NAME' => 'IBLOCK_SECTION.NAME'],
    'filter' => [
        '=IBLOCK_ELEMENT.IBLOCK_ID' => 2,
        '=IBLOCK_ELEMENT.CODE' => 'pants-striped-flight',
        '=ADDITIONAL_PROPERTY_ID' => null,
    ],
    'order' => ['IBLOCK_SECTION_ID' => 'ASC'],
    'limit' => 3,
])->fetchAll();

foreach ($sections as $row)
{
    echo 'Раздел: ', $row['SECTION_NAME'], ', ID: ', $row['IBLOCK_SECTION_ID'], PHP_EOL;
}
```

Например:

```text
Раздел: Штаны, ID: 8
```

### Получить активные элементы раздела

Код отбирает активные элементы раздела через связь `IBLOCK_ELEMENT`.

```php
<?php
use Bitrix\Iblock\SectionElementTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_section_element_elements';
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
        'CODE' => 'demo_section_element_elements',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $section = new CIBlockSection();
    $sectionId = (int)$section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Зимняя коллекция', 'ACTIVE' => 'Y']);

    $element = new CIBlockElement();
    $element->Add(['IBLOCK_ID' => $iblockId, 'IBLOCK_SECTION_ID' => $sectionId, 'NAME' => 'Пуховик', 'ACTIVE' => 'Y']);
    $element->Add(['IBLOCK_ID' => $iblockId, 'IBLOCK_SECTION_ID' => $sectionId, 'NAME' => 'Шарф', 'ACTIVE' => 'N']);

    $elements = SectionElementTable::getList([
        'select' => ['NAME' => 'IBLOCK_ELEMENT.NAME', 'ACTIVE' => 'IBLOCK_ELEMENT.ACTIVE'],
        'filter' => [
            '=IBLOCK_SECTION_ID' => $sectionId,
            '=ADDITIONAL_PROPERTY_ID' => null,
            '=IBLOCK_ELEMENT.ACTIVE' => 'Y',
        ],
        'order' => ['IBLOCK_ELEMENT.NAME' => 'ASC'],
    ])->fetchAll();

    foreach ($elements as $row)
    {
        echo 'Элемент: ', $row['NAME'], ', активность: ', $row['ACTIVE'], PHP_EOL;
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
Элемент: Пуховик, активность: Y
```

### Посчитать привязанные элементы по разделам

Запрос считает все привязки раздела, в том числе неактивные элементы. Как посчитать только активные элементы, описано в разделе [Посчитать элементы раздела](../../../modules/iblocks/sections.md#count-elements).

Код группирует привязки по разделу и считает строки вычисляемым полем `ELEMENT_COUNT`.

```php
<?php
use Bitrix\Iblock\SectionElementTable;
use Bitrix\Main\Loader;
use Bitrix\Main\ORM\Fields\ExpressionField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_section_element_count';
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
        'CODE' => 'demo_section_element_count',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $section = new CIBlockSection();
    $clothesId = (int)$section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Одежда', 'ACTIVE' => 'Y']);
    $winterId = (int)$section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Зимняя коллекция', 'ACTIVE' => 'Y']);

    $element = new CIBlockElement();
    $element->Add(['IBLOCK_ID' => $iblockId, 'IBLOCK_SECTION' => [$clothesId, $winterId], 'NAME' => 'Пуховик', 'ACTIVE' => 'Y']);
    $element->Add(['IBLOCK_ID' => $iblockId, 'IBLOCK_SECTION' => [$winterId], 'NAME' => 'Шарф', 'ACTIVE' => 'Y']);
    $element->Add(['IBLOCK_ID' => $iblockId, 'IBLOCK_SECTION' => [$clothesId], 'NAME' => 'Куртка', 'ACTIVE' => 'Y']);

    $counts = SectionElementTable::getList([
        'select' => ['IBLOCK_SECTION_ID', 'SECTION_NAME' => 'IBLOCK_SECTION.NAME', 'ELEMENT_COUNT'],
        'filter' => [
            '=IBLOCK_ELEMENT.IBLOCK_ID' => $iblockId,
            '=ADDITIONAL_PROPERTY_ID' => null,
        ],
        'group' => ['IBLOCK_SECTION_ID', 'IBLOCK_SECTION.NAME'],
        'runtime' => [new ExpressionField('ELEMENT_COUNT', 'COUNT(*)')],
        'order' => ['IBLOCK_SECTION_ID' => 'ASC'],
    ])->fetchAll();

    foreach ($counts as $row)
    {
        echo 'Раздел: ', $row['SECTION_NAME'], ', элементов: ', $row['ELEMENT_COUNT'], PHP_EOL;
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
Раздел: Одежда, элементов: 2
Раздел: Зимняя коллекция, элементов: 2
```

## Смотрите также

- [Работа с элементами инфоблока](../../../modules/iblocks/elements.md)
- [Работа с разделами инфоблока](../../../modules/iblocks/sections.md)
- [Выборка элементов инфоблока](../../../modules/iblocks/element-queries.md)
- [Как выбрать API инфоблоков](../../../modules/iblocks/api.md)
- [DataManager](../../main/orm/data/data-manager/index.md)
- [ElementTable](../element-table/index.md)
- [SectionTable](../section-table/index.md)
- [PropertyTable](../property-table/index.md)
- [CIBlockElement::GetElementGroups()](../ciblock-element/get-element-groups.md)
- [CIBlockElement::SetElementSection()](../ciblock-element/set-element-section.md)

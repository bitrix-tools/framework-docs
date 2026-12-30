---
title: PropertyTable — ORM-класс свойств инфоблоков
description: 'Класс Bitrix\Iblock\PropertyTable читает через ORM описания свойств инфоблоков: код, базовый и пользовательский тип, множественность, настройки типа и связи с инфоблоком.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Iblock`

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `PropertyTable` — ORM-класс таблицы свойств инфоблоков. Одна запись — описание одного свойства инфоблока: название, символьный код, базовый тип, пользовательский тип, множественность, настройки и признаки. Класс работает со свойствами всех инфоблоков. Чтобы получить свойства одного инфоблока, укажите условие по полю `IBLOCK_ID`.

## Когда использовать

Используйте класс, чтобы читать описания свойств через ORM.

- Читаете свойства инфоблока и их настройки без проверки прав пользователя.
- Находите идентификатор свойства по символьному коду `CODE` и идентификатору инфоблока.
- Читаете настройки пользовательского типа из поля `USER_TYPE_SETTINGS_LIST`.

Значения свойств элементов хранит не `PropertyTable`. Значения читает ORM-класс `Element{ApiCode}Table`, как описано в разделе [Прочитать значения свойств](../../../modules/iblocks/property-values.md#read-values). Варианты значений свойства-списка хранит класс `PropertyEnumerationTable`.

Для записи используйте классический API: [CIBlockProperty](../ciblock-property/index.md). Методы `add`, `update` и `delete` класса `PropertyTable` меняют только описание свойства: они не меняют таблицу значений инфоблока с версией хранения 2, не создают и не удаляют колонки значений и варианты списка. При записи в инфоблок с версией хранения 2 `PropertyTable::add()` без поля `VERSION` сохраняет значение по умолчанию `1` и колонку значения не создает, а `PropertyTable::delete()` удаляет описание свойства, но колонка значения остается в таблице. `CIBlockProperty::Add` записывает версию инфоблока. Подробнее — в статье [Как выбрать API инфоблоков](../../../modules/iblocks/api.md) и в разделе [Выбрать API для настройки](../../../modules/iblocks/setup.md#choose-api).

ORM-запрос не проверяет права пользователя. Чтобы учесть права, проверьте право на инфоблок методом [CIBlock::GetPermission()](../ciblock/get-permission.md) или возьмите доступные инфоблоки через [CIBlock::GetList()](../ciblock/get-list.md). Подробнее — в разделе [Проверить право на инфоблок и его элементы](../../../security/access-control.md#check-iblock-right).

## Константы {#constants}

Константы задают допустимые значения полей `PROPERTY_TYPE`, `LIST_TYPE` и `USER_TYPE`, а также значение по умолчанию поля `MULTIPLE_CNT`. Значение константы совпадает со значением, которое хранит соответствующее поле.

### Тип свойства

Константы задают базовый тип свойства, поле `PROPERTY_TYPE`.

| Константа | Значение | Описание |
| --- | --- | --- |
| `TYPE_STRING` | `'S'` | Строка |
| `TYPE_NUMBER` | `'N'` | Число |
| `TYPE_FILE` | `'F'` | Файл |
| `TYPE_ELEMENT` | `'E'` | Привязка к элементам инфоблока |
| `TYPE_SECTION` | `'G'` | Привязка к разделам инфоблока |
| `TYPE_LIST` | `'L'` | Список |

Базовый тип и пользовательский тип — разные поля. Поле `PROPERTY_TYPE` хранит базовый тип из таблицы выше, поле `USER_TYPE` — код пользовательского типа, который уточняет вид ввода и обработку значения.

### Вид списка

Константы задают вид показа значений свойства-списка, поле `LIST_TYPE`.

| Константа | Значение | Описание |
| --- | --- | --- |
| `LISTBOX` | `'L'` | Выпадающий список |
| `CHECKBOX` | `'C'` | Флажки для множественного свойства и переключатели для одиночного |

### Множественное свойство

Константа задает значение по умолчанию поля `MULTIPLE_CNT`.

| Константа | Значение | Описание |
| --- | --- | --- |
| `DEFAULT_MULTIPLE_CNT` | `5` | Количество строк для ввода значений множественного свойства в форме |

### Пользовательские типы модуля iblock

Константы задают коды пользовательских типов, которые регистрирует модуль `iblock` при установке.

| Константа | Значение | Описание |
| --- | --- | --- |
| `USER_TYPE_DATE` | `'Date'` | Дата |
| `USER_TYPE_DATETIME` | `'DateTime'` | Дата и время |
| `USER_TYPE_XML_ID` | `'ElementXmlID'` | Привязка к элементам по внешнему коду `XML_ID` |
| `USER_TYPE_FILE_MAN` | `'FileMan'` | Привязка к файлу на сервере |
| `USER_TYPE_HTML` | `'HTML'` | HTML-текст |
| `USER_TYPE_ELEMENT_LIST` | `'EList'` | Привязка к элементам в виде списка |
| `USER_TYPE_SEQUENCE` | `'Sequence'` | Счетчик |
| `USER_TYPE_ELEMENT_AUTOCOMPLETE` | `'EAutocomplete'` | Привязка к элементам с автозаполнением |
| `USER_TYPE_SKU` | `'SKU'` | Привязка к товарным предложениям |
| `USER_TYPE_SECTION_AUTOCOMPLETE` | `'SectionAuto'` | Привязка к разделам с автозаполнением |

### Пользовательские типы других модулей

Коды ниже задают пользовательские типы, которые регистрирует другой модуль. Тип доступен, только если этот модуль установлен.

| Константа | Значение | Модуль | Описание |
| --- | --- | --- | --- |
| `USER_TYPE_CRM` | `'ECrm'` | `crm` | Свойство для элементов CRM |
| `USER_TYPE_MONEY` | `'Money'` | `currency` | Денежная сумма |
| `USER_TYPE_DISK` | `'DiskFile'` | `disk` | Файл на Диске |
| `USER_TYPE_GOOGLE_MAP` | `'map_google'` | `fileman` | Координаты на карте Google |
| `USER_TYPE_YANDEX_MAP` | `'map_yandex'` | `fileman` | Координаты на карте Яндекс |
| `USER_TYPE_FORUM_TOPIC` | `'TopicID'` | `forum` | Тема форума |
| `USER_TYPE_DIRECTORY` | `'directory'` | `highloadblock` | Элемент справочника на highload-блоке |
| `USER_TYPE_EMPLOYEE` | `'employee'` | `intranet` | Сотрудник |
| `USER_TYPE_USER` | `'UserID'` | `main` | Пользователь |

## Поля {#fields}

Метод `getMap` возвращает поля описания свойства. В колонке «Тип» указан класс поля ORM. Смысл полей описан в разделе [Свойства инфоблока](../../../modules/iblocks/architecture.md#property-fields).

### Основные поля

Поля задают идентификатор свойства, принадлежность к инфоблоку, название, код и активность.

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор свойства. Первичный ключ, значение назначается автоматически |
| `TIMESTAMP_X` | `DatetimeField` | Дата и время последнего изменения свойства. Значение по умолчанию — текущие дата и время |
| `IBLOCK_ID` | `IntegerField` | Идентификатор инфоблока, которому принадлежит свойство. Обязательное поле |
| `NAME` | `StringField` | Название свойства. Обязательное поле, не длиннее 255 символов |
| `CODE` | `StringField` | Символьный код свойства, не длиннее 50 символов |
| `ACTIVE` | `BooleanField` | Активность свойства, `Y` или `N`. По умолчанию — `Y` |
| `SORT` | `IntegerField` | Порядок сортировки свойства. По умолчанию — `100`. Через `CIBlockProperty::Add` без поля `SORT` записывается `500` |

### Тип и форма ввода

Поля задают базовый и пользовательский тип свойства, вид ввода и признаки формы.

| Поле | Тип | Описание |
| --- | --- | --- |
| `PROPERTY_TYPE` | `EnumField` | Базовый тип свойства, значения `S`, `N`, `F`, `E`, `G` и `L`. Обязательное поле, по умолчанию — `S`. Допустимые значения задают константы `TYPE_*` |
| `USER_TYPE` | `StringField` | Код пользовательского типа свойства, не длиннее 255 символов. Пустое значение означает базовый тип |
| `LIST_TYPE` | `EnumField` | Вид показа значений свойства-списка, значения `L` и `C`. По умолчанию — `L`. Допустимые значения задают константы `LISTBOX` и `CHECKBOX` |
| `ROW_COUNT` | `IntegerField` | Количество строк в поле ввода значения текстового свойства. По умолчанию — `1` |
| `COL_COUNT` | `IntegerField` | Количество столбцов в поле ввода значения свойства. По умолчанию — `30` |
| `MULTIPLE` | `BooleanField` | Признак множественного свойства, `Y` или `N`. По умолчанию — `N` |
| `MULTIPLE_CNT` | `IntegerField` | Количество строк для ввода значений множественного свойства. По умолчанию — `5`. Значение по умолчанию задает константа `DEFAULT_MULTIPLE_CNT` |
| `WITH_DESCRIPTION` | `BooleanField` | Признак текстового описания к каждому значению свойства, `Y` или `N`. По умолчанию — `N` |
| `FILE_TYPE` | `StringField` | Маска допустимых расширений файла для свойства типа `F`, не длиннее 200 символов |
| `DEFAULT_VALUE` | `TextField` | Значение свойства по умолчанию. Формат зависит от базового и пользовательского типа |
| `HINT` | `StringField` | Текст подсказки в форме редактирования, не длиннее 255 символов |

### Привязка и внешние коды

Поля задают инфоблок для привязки, внешний код свойства и временный код.

| Поле | Тип | Описание |
| --- | --- | --- |
| `LINK_IBLOCK_ID` | `IntegerField` | Идентификатор инфоблока, к элементам или разделам которого привязано свойство типов `E` и `G`. По умолчанию — `0` |
| `XML_ID` | `StringField` | Внешний код свойства, не длиннее 100 символов |
| `TMP_ID` | `StringField` | Временный код свойства, не длиннее 40 символов |

### Поиск, фильтр и обязательность

Поля включают свойство в поиск и фильтр административного списка элементов и задают обязательность значения.

| Поле | Тип | Описание |
| --- | --- | --- |
| `SEARCHABLE` | `BooleanField` | Признак индексации значений свойства модулем поиска, `Y` или `N`. По умолчанию — `N` |
| `FILTRABLE` | `BooleanField` | Признак фильтрации по свойству в административном списке элементов, `Y` или `N`. По умолчанию — `N` |
| `IS_REQUIRED` | `BooleanField` | Признак обязательного заполнения свойства при редактировании элемента, `Y` или `N`. По умолчанию — `N` |

### Хранение значений

Поле задает схему хранения значений свойства.

| Поле | Тип | Описание |
| --- | --- | --- |
| `VERSION` | `EnumField` | Схема хранения значений свойства, значения `1` и `2`. По умолчанию — `1`. Значение `1` — общая таблица значений, значение `2` — отдельные таблицы инфоблока |

### Настройки пользовательского типа

Поля `USER_TYPE_SETTINGS_LIST` и `USER_TYPE_SETTINGS` читают одну колонку таблицы. Поле `USER_TYPE_SETTINGS_LIST` возвращает настройки массивом, поле `USER_TYPE_SETTINGS` — строкой сериализованных настроек.

| Поле | Тип | Описание |
| --- | --- | --- |
| `USER_TYPE_SETTINGS_LIST` | `ArrayField` | Настройки пользовательского типа массивом. Поле читает колонку `USER_TYPE_SETTINGS` и распаковывает значение функцией `unserialize()` с запретом классов |
| `USER_TYPE_SETTINGS` | `TextField` | Настройки пользовательского типа в виде строки, которую вернула функция `serialize()` |

Читайте настройки из поля `USER_TYPE_SETTINGS_LIST`. При записи поле `USER_TYPE_SETTINGS` исключается из данных. Если поле `USER_TYPE_SETTINGS_LIST` не передано, а значение `USER_TYPE_SETTINGS` — массив или строка сериализованного массива, оно переносится в `USER_TYPE_SETTINGS_LIST`.

### Связи

Связи присоединяют связанные записи инфоблока в том же запросе. Чтобы получить связь, укажите ее в `select`.

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `IBLOCK` | [`IblockTable`](../iblock-table/index.md) | Инфоблок свойства, связь по полю `IBLOCK_ID` |
| `LINK_IBLOCK` | [`IblockTable`](../iblock-table/index.md) | Инфоблок, к элементам или разделам которого привязано свойство, связь по полю `LINK_IBLOCK_ID` |

## Объект Property {#property-object}

Метод `fetchObject` возвращает объект класса `Bitrix\Iblock\Property`, а `fetchCollection` — коллекцию таких объектов. Класс `Property` наследует класс объекта ORM `EO_Property` и добавляет один открытый метод.

| Метод | Описание |
| --- | --- |
| `getValueEntity` | Возвращает описание ORM-класса значений свойства |

Метод `getValueEntity($elementEntity = null)` возвращает объект `Bitrix\Iblock\ORM\ValueStorageEntity`, наследник `Bitrix\Main\ORM\Entity`, — описание ORM-класса значений этого свойства. Описание класса значений метод запоминает в объекте и при следующем вызове возвращает сохраненное.

Если параметр `$elementEntity` не передан, метод получает инфоблок свойства и компилирует его ORM-класс методом [IblockTable::compileEntity()](../iblock-table/compile-entity.md). Перед вызовом без параметра проверьте два условия:

- в объекте свойства заполнено поле `IBLOCK_ID`,
- у инфоблока заполнен `API_CODE`.

Если `API_CODE` пуст, `compileEntity()` возвращает `false`, и вызов завершается ошибкой PHP `Error`.

Результат описывает таблицу значений: для версии хранения `1` — общую таблицу значений, для версии хранения `2` — таблицу одиночных или множественных значений инфоблока.

## Особенности {#features}

-  Перед добавлением и изменением записи в поле `TIMESTAMP_X` подставляются текущие дата и время, если поле не передано.

-  Кеш ORM-запросов сбрасывается при записи и через `CIBlockProperty`, и через `PropertyTable`. Методы `CIBlockProperty::Add`, `CIBlockProperty::Update` и `CIBlockProperty::Delete` вызывают `PropertyTable::cleanCache()`. Методы `add()`, `update()` и `delete()` класса `PropertyTable` сбрасывают кеш сами.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Своих методов выборки и записи класс не объявляет: он задает карту полей и обработчики событий ORM.

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getById`, `getRow`, `getCount`, `query`, методы записи `add`, `update`, `delete` и метод `cleanCache` работают как в классе [DataManager](../../main/orm/data/data-manager/index.md).

## Примеры

Первый пример читает свойства существующего инфоблока, остальные создают временный инфоблок и свойства классическим API и удаляют их в блоке `finally`.

### Прочитать активные свойства инфоблока

Код читает активные свойства инфоблока с `ID` `1` и выводит название, символьный код и базовый тип каждого свойства.

```php
<?php
use Bitrix\Iblock\PropertyTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$properties = PropertyTable::getList([
    'select' => ['ID', 'NAME', 'CODE', 'PROPERTY_TYPE'],
    'filter' => ['=IBLOCK_ID' => 1, '=ACTIVE' => 'Y'],
    'order' => ['SORT' => 'ASC', 'ID' => 'ASC'],
])->fetchAll();

foreach ($properties as $row)
{
    echo 'Свойство: ', $row['NAME'], ', код: ', $row['CODE'], ', тип: ', $row['PROPERTY_TYPE'], PHP_EOL;
}
```

Например:

```text
Свойство: Картинки новостей, код: PICS_NEWS, тип: F
```

### Найти свойство по символьному коду

Код находит свойство инфоблока с символьным кодом `AUTHOR` и выводит его название и символьный код.

```php
<?php
use Bitrix\Iblock\PropertyTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_property_by_code';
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
        'CODE' => 'demo_property_by_code',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $property = new CIBlockProperty();
    $property->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Автор', 'CODE' => 'AUTHOR', 'PROPERTY_TYPE' => 'S', 'ACTIVE' => 'Y']);

    $propertyRow = PropertyTable::getList([
        'select' => ['ID', 'NAME', 'CODE'],
        'filter' => ['=IBLOCK_ID' => $iblockId, '=CODE' => 'AUTHOR'],
    ])->fetch();

    if ($propertyRow)
    {
        echo 'Свойство: ', $propertyRow['NAME'], ', код: ', $propertyRow['CODE'], PHP_EOL;
    }
    else
    {
        echo 'Свойство не найдено', PHP_EOL;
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
Свойство: Автор, код: AUTHOR
```

### Прочитать настройки пользовательского типа

Код создает свойство с пользовательским типом `HTML` и выводит высоту редактора из поля `USER_TYPE_SETTINGS_LIST`.

```php
<?php
use Bitrix\Iblock\PropertyTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_property_settings';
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
        'CODE' => 'demo_property_settings',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $property = new CIBlockProperty();
    $property->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Описание',
        'CODE' => 'DESCRIPTION',
        'PROPERTY_TYPE' => 'S',
        'USER_TYPE' => 'HTML',
        'USER_TYPE_SETTINGS' => ['height' => 300],
        'ACTIVE' => 'Y',
    ]);

    $row = PropertyTable::getList([
        'select' => ['USER_TYPE', 'USER_TYPE_SETTINGS_LIST'],
        'filter' => ['=IBLOCK_ID' => $iblockId, '=CODE' => 'DESCRIPTION'],
    ])->fetch();

    echo 'Пользовательский тип: ', $row['USER_TYPE'], PHP_EOL;
    echo 'Высота редактора: ', $row['USER_TYPE_SETTINGS_LIST']['height'], PHP_EOL;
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
Пользовательский тип: HTML
Высота редактора: 300
```

## Смотрите также

- [Как выбрать API инфоблоков](../../../modules/iblocks/api.md)
- [Свойства инфоблока](../../../modules/iblocks/architecture.md#property-fields)
- [Прочитать значения свойств](../../../modules/iblocks/property-values.md#read-values)
- [CIBlockProperty](../ciblock-property/index.md)
- [CIBlock::GetPermission()](../ciblock/get-permission.md)
- [DataManager](../../main/orm/data/data-manager/index.md)

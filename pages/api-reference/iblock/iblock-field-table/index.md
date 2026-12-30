---
title: IblockFieldTable — ORM-класс настроек полей инфоблока
description: 'Класс Bitrix\Iblock\IblockFieldTable читает через ORM настройки полей элемента и раздела: обязательность и значение по умолчанию, одна запись — настройка одного поля одного инфоблока.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Iblock`

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `IblockFieldTable` — ORM-класс таблицы настроек полей инфоблока. Одна запись — настройка одного поля одного инфоблока. Свойства инфоблока описывает другой ORM-класс — [PropertyTable](../property-table/index.md).

## Когда использовать

Используйте класс, чтобы читать настройки полей многих инфоблоков одним запросом. Например, так находят инфоблоки, где обязателен символьный код элемента.

- Сравниваете настройки полей нескольких инфоблоков и отбираете инфоблоки по обязательности поля.
- Получаете значение по умолчанию поля в том виде, в каком оно хранится в базе данных.

Чтобы прочитать настройки одного инфоблока, используйте [CIBlock::GetFields()](../ciblock/get-fields.md): метод добавляет значения по умолчанию, раскладывает массивы и дает названия полей.

Права пользователя не проверяют ни ORM-запрос, ни [CIBlock::GetFields()](../ciblock/get-fields.md). Если выборка должна учитывать права, проверьте право на инфоблок методом [CIBlock::GetPermission()](../ciblock/get-permission.md).

## У каких инфоблоков есть записи {#rows}

Записи есть не у каждого инфоблока. Если инфоблок создан `CIBlock::Add()` без ключа `FIELDS`, строк этого инфоблока в таблице нет. С ключом `FIELDS`, даже для одного поля, метод создает строки для всех полей. Отсутствие строки означает настройки по умолчанию, а не ошибку. `CIBlock::GetFields()` в обоих случаях возвращает полный набор полей.

Отсутствие строк меняет результат отбора. Фильтр `=IS_REQUIRED` — `N` не находит инфоблоки, у которых настроек в таблице нет, хотя поле у них тоже необязательно. Чтобы найти все такие инфоблоки, выберите инфоблоки с `Y` и исключите их из полного списка `IblockTable`.

## Поля {#fields}

В колонке «Тип» указан класс поля ORM.

| Поле | Тип | Описание |
| --- | --- | --- |
| `IBLOCK_ID` | `IntegerField` | Идентификатор инфоблока. Часть первичного ключа |
| `FIELD_ID` | `StringField` | Идентификатор поля элемента или раздела. Часть первичного ключа, не длиннее 50 символов |
| `IS_REQUIRED` | `BooleanField` | Признак обязательного поля, значения `N` и `Y` |
| `DEFAULT_VALUE` | `StringField` | Значение по умолчанию поля |

Поля элемента перечислены в разделе [Поля элемента](../ciblock/get-fields.md#element-fields), поля раздела начинаются с `SECTION_` и перечислены в разделе [Поля раздела](../ciblock/get-fields.md#section-fields).

Поле `DEFAULT_VALUE` хранится строкой. Для полей `CODE`, `SECTION_CODE`, `IBLOCK_SECTION` и четырех полей картинок это сериализованный массив. ORM возвращает строку как есть. Чтобы прочитать значение по умолчанию таких полей, используйте `CIBlock::GetFields()`, а не разбирайте строку. Ключи массива описаны в разделе [Ключи `DEFAULT_VALUE`](../ciblock/get-fields.md#default-value).

В массиве записей поле `IS_REQUIRED` приходит строкой `Y` или `N`, а метод `getIsRequired()` объекта ORM возвращает `bool`.

### Связи

Связи присоединяют связанные записи в том же запросе. Чтобы получить связь, укажите ее в `select`.

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `IBLOCK` | [`IblockTable`](../iblock-table/index.md) | Инфоблок записи, связь по полю `IBLOCK_ID` |

## Составной ключ {#primary-key}

Первичный ключ записи составной — `IBLOCK_ID` и `FIELD_ID`. Метод `getById()` с одним значением выбрасывает `ArgumentException`. Передавайте массив: `getByPrimary(['IBLOCK_ID' => 1, 'FIELD_ID' => 'NAME'])`. Такой же массив принимают `update()` и `delete()`. Все настройки инфоблока выбирайте через `getList()` с фильтром `=IBLOCK_ID`.

## Запись настроек {#write}

Получите настройки методом `CIBlock::GetFields()`, измените нужные ключи и передайте массив в [CIBlock::Update()](../ciblock/update.md). Готовый пример — [Изменить настройки инфоблока](../../../modules/iblocks/setup.md#update-iblock).

Для записи передайте ключ `FIELDS` в [CIBlock::Add()](../ciblock/add.md) или `CIBlock::Update()`. Массив `FIELDS` заменяет настройки всех полей. Если передать настройки только `TAGS`, обязательность и уникальность поля `CODE` сбросятся в `N`.

Запись через ORM принимает то, что классический API не учитывает:

- Признак `IS_REQUIRED` — `N` у поля `NAME` через ORM сохраняется, но `CIBlock::GetFields()` все равно возвращает `Y`.
- Запись с неизвестным `FIELD_ID` сохраняется, но `CIBlock::GetFields()` ее не показывает, а следующая запись настроек классическим API ее удаляет.

## Кеш запросов {#cache}

Результат `getList()` с ключом `cache` сбрасывают только методы записи самого класса. После `CIBlock::Add()` и `CIBlock::Update()` вызывайте `IblockFieldTable::cleanCache()`, если запрос использует ключ `cache`.

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Методы выборки, записи и сброса кеша работают как в классе [DataManager](../../main/orm/data/data-manager/index.md).

## Примеры

Первый пример читает данные, второй создает временный инфоблок и удаляет его в блоке `finally`.

### Найти инфоблоки с обязательным символьным кодом

Код выбирает первые три инфоблока с обязательным полем `CODE` и получает название инфоблока через связь `IBLOCK`.

```php
<?php
use Bitrix\Iblock\IblockFieldTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblocks = IblockFieldTable::getList([
    'select' => ['IBLOCK_ID', 'IBLOCK_NAME' => 'IBLOCK.NAME'],
    'filter' => ['=FIELD_ID' => 'CODE', '=IS_REQUIRED' => 'Y'],
    'order' => ['IBLOCK_ID' => 'ASC'],
    'limit' => 3,
])->fetchAll();

foreach ($iblocks as $iblock)
{
    echo $iblock['IBLOCK_ID'], ': ', $iblock['IBLOCK_NAME'], PHP_EOL;
}
```

Например:

```text
1: Новости
2: Одежда
13: Новости
```

### Прочитать обязательность полей нового инфоблока

Код создает временный тип и инфоблок с ключом `FIELDS`, читает признак обязательности полей `CODE`, `NAME` и `TAGS` и удаляет инфоблок в блоке `finally`.

```php
<?php
use Bitrix\Iblock\IblockFieldTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_iblock_field';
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
        'CODE' => 'demo_iblock_field',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
        'FIELDS' => [
            'CODE' => ['IS_REQUIRED' => 'Y'],
            'TAGS' => ['IS_REQUIRED' => 'N'],
        ],
    ]);

    $fields = IblockFieldTable::getList([
        'select' => ['FIELD_ID', 'IS_REQUIRED'],
        'filter' => ['=IBLOCK_ID' => $iblockId, '=FIELD_ID' => ['CODE', 'NAME', 'TAGS']],
        'order' => ['FIELD_ID' => 'ASC'],
    ])->fetchAll();

    foreach ($fields as $field)
    {
        echo $field['FIELD_ID'], ': ', $field['IS_REQUIRED'], PHP_EOL;
    }
}
finally
{
    if ($iblockId > 0)
    {
        CIBlock::Delete($iblockId);
    }
    $type->Delete($typeId);
}
```

Код выведет:

```text
CODE: Y
NAME: Y
TAGS: N
```

## Смотрите также

- [CIBlock::GetFields()](../ciblock/get-fields.md)
- [IblockTable](../iblock-table/index.md)
- [PropertyTable](../property-table/index.md)
- [Создание и настройка инфоблоков](../../../modules/iblocks/setup.md)
- [Как выбрать API инфоблоков](../../../modules/iblocks/api.md)

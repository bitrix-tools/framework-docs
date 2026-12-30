---
title: SectionTable — ORM-класс разделов инфоблоков
description: Класс Bitrix\Iblock\SectionTable читает через ORM разделы всех инфоблоков — название, активность, положение в дереве и ссылки на инфоблок, родителя и авторов.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Iblock`

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `SectionTable` — ORM-класс таблицы разделов инфоблоков. Одна запись — один раздел инфоблока с названием, активностью, положением в дереве и привязкой к родителю. Класс работает с разделами всех инфоблоков, поэтому в каждом запросе указывайте условие по полю `IBLOCK_ID`.

## Когда использовать

Используйте класс, чтобы читать разделы через ORM, если код не привязан к одному инфоблоку.

- Читаете разделы и дерево разделов запросом ORM без проверки прав пользователя.
- Получаете поля раздела и название родителя через связь `PARENT_SECTION`.
- Строите запрос по разделам нескольких инфоблоков с условием по `IBLOCK_ID`.

Для разделов одного инфоблока используйте ORM-класс `Section{ID}Table`. Его создает метод `Model\Section::compileEntityByIblock()`, он добавляет пользовательские поля `UF_*` и сам ограничивает запросы своим инфоблоком. Класс `SectionTable` пользовательские поля `UF_*` не содержит и условие по инфоблоку не добавляет. Различия описаны в разделе [Получить ORM-класс разделов](../../../modules/iblocks/sections.md#get-orm-class).

Для записи разделов используйте `CIBlockSection`. Методы `Add()`, `Update()` и `Delete()` выполняют проверки, вызывают события и удаляют раздел вместе с подразделами и элементами. Возможности ORM при записи описаны в разделе [Выбрать API для записи](../../../modules/iblocks/sections.md#choose-write-api).

ORM-запрос не проверяет права пользователя. Список разделов с учетом прав возвращает классический метод [CIBlockSection::GetList()](../ciblock-section/get-list.md).

## Поля {#fields}

Карта полей из `getMap()` описывает раздел инфоблока. В колонке «Тип» указан класс поля ORM.

### Основные поля

Поля задают идентификатор раздела, принадлежность к инфоблоку, название, код и активность.

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор раздела. Первичный ключ, значение назначается автоматически |
| `IBLOCK_ID` | `IntegerField` | Идентификатор инфоблока. Обязательное поле |
| `IBLOCK_SECTION_ID` | `IntegerField` | Идентификатор родительского раздела. У раздела верхнего уровня пустое |
| `NAME` | `StringField` | Название раздела. Обязательное поле, не длиннее 255 символов |
| `CODE` | `StringField` | Символьный код раздела, не длиннее 255 символов |
| `XML_ID` | `StringField` | Внешний код для обмена с другими системами, не длиннее 255 символов |
| `TMP_ID` | `StringField` | Временный код, не длиннее 40 символов |
| `SORT` | `IntegerField` | Порядок сортировки среди разделов одного уровня |
| `ACTIVE` | `BooleanField` | Активность раздела, `Y` или `N`. По умолчанию — `Y` |
| `GLOBAL_ACTIVE` | `BooleanField` | Признак активности с учетом родителей, `Y` или `N` |

Поле `ACTIVE` хранит собственную активность раздела. Поле `GLOBAL_ACTIVE` учитывает активность родительских разделов: у раздела в неактивной ветке оно равно `N`, даже если собственная активность `ACTIVE` равна `Y`. Чтобы выбрать разделы, видимые на сайте, отбирайте их по `GLOBAL_ACTIVE`.

### Дерево разделов

Разделы хранятся в дереве по модели вложенных множеств. Поля дерева пересчитывают методы `CIBlockSection` и запись через ORM при добавлении и изменении раздела. Сортировка по `LEFT_MARGIN` выводит разделы в порядке обхода дерева, где за каждым разделом идут его подразделы.

| Поле | Тип | Описание |
| --- | --- | --- |
| `LEFT_MARGIN` | `IntegerField` | Левая граница раздела в дереве |
| `RIGHT_MARGIN` | `IntegerField` | Правая граница раздела в дереве |
| `DEPTH_LEVEL` | `IntegerField` | Уровень вложенности. У раздела верхнего уровня равен `1` |

### Описание

Поля хранят текст описания раздела и подготовленный текст для поиска.

| Поле | Тип | Описание |
| --- | --- | --- |
| `DESCRIPTION` | `TextField` | Описание раздела |
| `DESCRIPTION_TYPE` | `EnumField` | Формат описания, `text` или `html`. Обязательное поле, по умолчанию — `text`. Допустимые значения задают константы `TYPE_TEXT` и `TYPE_HTML` |
| `SEARCHABLE_CONTENT` | `TextField` | Текст для поиска по разделу |

### Авторы и даты

Поля показывают, кто и когда создал и изменил раздел.

| Поле | Тип | Описание |
| --- | --- | --- |
| `TIMESTAMP_X` | `DatetimeField` | Дата и время последнего изменения раздела. Обязательное поле, по умолчанию — текущие дата и время |
| `DATE_CREATE` | `DatetimeField` | Дата и время создания раздела |
| `CREATED_BY` | `IntegerField` | Идентификатор пользователя, который создал раздел |
| `MODIFIED_BY` | `IntegerField` | Идентификатор пользователя, который изменил раздел последним |

### Изображения

Поля хранят идентификаторы файлов картинок раздела.

| Поле | Тип | Описание |
| --- | --- | --- |
| `PICTURE` | `IntegerField` | Идентификатор файла картинки раздела |
| `DETAIL_PICTURE` | `IntegerField` | Идентификатор файла детальной картинки раздела |

### Группа социальной сети

Поле связывает раздел с группой социальной сети.

| Поле | Тип | Описание |
| --- | --- | --- |
| `SOCNET_GROUP_ID` | `IntegerField` | Идентификатор группы социальной сети |

### Связи

Связи присоединяют связанные записи в том же запросе. Чтобы получить связь, укажите ее в `select`.

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `IBLOCK` | [`IblockTable`](../iblock-table/index.md) | Инфоблок раздела, связь по полю `IBLOCK_ID` |
| `PARENT_SECTION` | `SectionTable` | Родительский раздел, связь по полю `IBLOCK_SECTION_ID`. У раздела верхнего уровня связь возвращает `null` |
| `CREATED_BY_USER` | [`UserTable`](../../main/user-table/index.md) | Пользователь, создавший раздел, связь по полю `CREATED_BY` |
| `MODIFIED_BY_USER` | [`UserTable`](../../main/user-table/index.md) | Пользователь, изменивший раздел последним, связь по полю `MODIFIED_BY` |

## Константы

Константы задают значения поля `DESCRIPTION_TYPE`.

| Константа | Значение | Описание |
| --- | --- | --- |
| `TYPE_TEXT` | `'text'` | Описание раздела — обычный текст |
| `TYPE_HTML` | `'html'` | Описание раздела — HTML-код |

## Особенности {#features}

Раздел описывает последствия записи через ORM и сброс кеша запроса.

### Что делает запись через ORM

Запись через ORM выполняет только часть работы классического API. При добавлении и изменении она подставляет `TIMESTAMP_X`, если поле не передано. После добавления, изменения и удаления запись сбрасывает тегированный кеш инфоблока методом `CIBlock::clearIblockTagCache()`. При добавлении и изменении запись пересчитывает дерево разделов методами `CIBlockSection::recountTreeAfterAdd()` и `CIBlockSection::recountTreeAfterUpdate()`.

### Чего запись через ORM не делает

Запись через ORM не обновляет поисковый индекс, не вызывает классические события `OnBeforeIBlockSectionAdd`, `OnAfterIBlockSectionAdd` и другие, не заполняет `CREATED_BY`, `MODIFIED_BY` и `DATE_CREATE`, не проверяет уникальность символьного кода и обязательные пользовательские поля. Метод `delete()` удаляет только строку раздела: подразделы и элементы остаются со ссылкой на удаленный раздел. Дерево после `delete()` не пересчитывается: границы остальных разделов остаются прежними, а в нумерации появляется пропуск.

### Как получается GLOBAL_ACTIVE

Новый раздел, созданный через `save()`, получает поле `GLOBAL_ACTIVE` наоборот: у активного раздела `N`, у неактивного — `Y`. То же происходит в `add()`, если поле `ACTIVE` не передано строкой `'Y'` или `'N'`: без поля и с булевым значением `true` активный раздел получает `N`. Если неактивный раздел включить методом `setActive(true)` и вызвать `save()`, у него и у подразделов поле `GLOBAL_ACTIVE` остается `N`. Пересчитать признак можно методом [CIBlockSection::ReSort()](../ciblock-section/re-sort.md) для всего инфоблока.

### Как сбросить кеш запроса

Кеш ORM-запроса, заданный ключом `cache` в `getList`, методы `CIBlockSection` не сбрасывают. После записи классическим API вызовите `SectionTable::cleanCache()`. Методы `add()`, `update()` и `delete()` класса сбрасывают кеш сами.

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Своих методов выборки и записи класс не объявляет: он задает описание таблицы в `getTableName` и `getMap`.

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getById`, `getRow`, `getCount`, `query`, методы записи `add`, `update`, `delete` и метод `cleanCache` работают как в классе [DataManager](../../main/orm/data/data-manager/index.md). Последствия записи через ORM описаны в разделе [Особенности](#features).

## Примеры

Первый пример читает разделы инфоблока `2`. Второй и третий примеры создают временный инфоблок и разделы классическим API и удаляют их в блоке `finally`.

### Прочитать активные разделы инфоблока

Пример читает первые три раздела инфоблока `2`, видимые на сайте: условие `=GLOBAL_ACTIVE` отбирает разделы, у которых активен весь путь от корня.

```php
<?php
use Bitrix\Iblock\SectionTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 2;

$sections = SectionTable::getList([
    'select' => ['NAME', 'CODE'],
    'filter' => ['=IBLOCK_ID' => $iblockId, '=GLOBAL_ACTIVE' => 'Y'],
    'order' => ['LEFT_MARGIN' => 'ASC'],
    'limit' => 3,
])->fetchAll();

foreach ($sections as $row)
{
    echo $row['NAME'], ', код: ', $row['CODE'], PHP_EOL;
}
```

Например:

```text
Обувь, код: shoes
Пантолеты, код: pantolety
Тапочки, код: slippers
```

### Построить дерево разделов

Код сортирует разделы по `LEFT_MARGIN` и делает отступ по `DEPTH_LEVEL`. В выводе у раздела «Летняя коллекция» собственная активность `ACTIVE` равна `Y`, а `GLOBAL_ACTIVE` равно `N`, потому что родитель «Архив» неактивен.

```php
<?php
use Bitrix\Iblock\SectionTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_section_tree';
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
        'CODE' => 'demo_section_tree',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $section = new CIBlockSection();
    $clothesId = (int)$section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Одежда', 'SORT' => 100, 'ACTIVE' => 'Y']);
    $winterId = (int)$section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Зимняя коллекция', 'IBLOCK_SECTION_ID' => $clothesId, 'SORT' => 100, 'ACTIVE' => 'Y']);
    $section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Шарфы', 'IBLOCK_SECTION_ID' => $winterId, 'SORT' => 100, 'ACTIVE' => 'Y']);
    $archiveId = (int)$section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Архив', 'SORT' => 200, 'ACTIVE' => 'N']);
    $section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Летняя коллекция', 'IBLOCK_SECTION_ID' => $archiveId, 'SORT' => 100, 'ACTIVE' => 'Y']);

    $tree = SectionTable::getList([
        'select' => ['NAME', 'DEPTH_LEVEL', 'ACTIVE', 'GLOBAL_ACTIVE'],
        'filter' => ['=IBLOCK_ID' => $iblockId],
        'order' => ['LEFT_MARGIN' => 'ASC'],
    ])->fetchAll();

    foreach ($tree as $row)
    {
        $indent = str_repeat('  ', (int)$row['DEPTH_LEVEL'] - 1);
        echo $indent, $row['NAME'], ' — ACTIVE: ', $row['ACTIVE'], ', GLOBAL_ACTIVE: ', $row['GLOBAL_ACTIVE'], PHP_EOL;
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
Одежда — ACTIVE: Y, GLOBAL_ACTIVE: Y
  Зимняя коллекция — ACTIVE: Y, GLOBAL_ACTIVE: Y
    Шарфы — ACTIVE: Y, GLOBAL_ACTIVE: Y
Архив — ACTIVE: N, GLOBAL_ACTIVE: N
  Летняя коллекция — ACTIVE: Y, GLOBAL_ACTIVE: N
```

### Получить название родительского раздела

Код выбирает раздел по символьному коду и получает объект родителя через связь `PARENT_SECTION`.

```php
<?php
use Bitrix\Iblock\SectionTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_section_parent';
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
        'CODE' => 'demo_section_parent',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $section = new CIBlockSection();
    $clothesId = (int)$section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Одежда', 'CODE' => 'clothes', 'ACTIVE' => 'Y']);
    $section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Зимняя коллекция', 'CODE' => 'winter-collection', 'IBLOCK_SECTION_ID' => $clothesId, 'ACTIVE' => 'Y']);

    $winter = SectionTable::getList([
        'select' => ['ID', 'NAME', 'PARENT_SECTION'],
        'filter' => ['=IBLOCK_ID' => $iblockId, '=CODE' => 'winter-collection'],
    ])->fetchObject();

    echo 'Раздел: ', $winter->getName(), PHP_EOL;
    echo 'Родитель: ', $winter->getParentSection()?->getName() ?? 'нет', PHP_EOL;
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
Раздел: Зимняя коллекция
Родитель: Одежда
```

## Смотрите также

- [Работа с разделами инфоблока](../../../modules/iblocks/sections.md)
- [Как выбрать API инфоблоков](../../../modules/iblocks/api.md)
- [DataManager](../../main/orm/data/data-manager/index.md)
- [CIBlockSection](../ciblock-section/index.md)
- [CIBlockSection::GetList()](../ciblock-section/get-list.md)
- [CIBlockSection::ReSort()](../ciblock-section/re-sort.md)

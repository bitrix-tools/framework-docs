---
title: TypeTable — ORM-класс типов инфоблоков
description: 'Класс Bitrix\Iblock\TypeTable читает через ORM типы инфоблоков и их названия на языках по связи LANG_MESSAGE, создает тип с названием и сбрасывает кеш типов.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Iblock`

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `TypeTable` — ORM-класс типов инфоблоков. Одна запись — один тип инфоблоков: идентификатор, признак разделов, пути к файлам формы и сортировка. Названия типа, его разделов и элементов хранит отдельный ORM-класс [TypeLanguageTable](../type-language-table/index.md), он связан с типом по полю `LANG_MESSAGE`.

## Когда использовать

Используйте класс, чтобы читать типы инфоблоков через ORM и создавать тип вместе с названиями.

- Читаете типы и их поля через ORM-запрос `getList()`.
- Получаете названия типов через связь `LANG_MESSAGE`.
- Создаете тип методами `add()` и `TypeLanguageTable::add()`. Это рекомендованный способ создания типа, он описан в разделе [Создать тип инфоблоков](../../../modules/iblocks/setup.md#create-type).
- Сбрасываете кеш типов после записи названий через `TypeLanguageTable` методом [cleanCache](clean-cache.md).

Права пользователя не проверяют ни ORM-запрос, ни методы чтения `CIBlockType`.

{% note warning "" %}

Метод `delete()` удаляет инфоблоки типа и названия типа, но оставляет разделы, элементы, свойства и привязки к сайтам удаленных инфоблоков. Для удаления типа используйте [CIBlockType::Delete](../ciblock-type/delete.md).

{% endnote %}

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [cleanCache](clean-cache.md) | Сбрасывает кеш ORM-запросов и управляемый кеш типов `CIBlockType`. Методы записи класса вызывают его сами | |

## Создание типа {#create}

Метод `add()` принимает обязательное поле `ID`: остальные поля база данных заполняет значениями по умолчанию.

Идентификатор `ID` — строка из латинских букв, цифр и подчеркивания. Метод `add()` проверяет у `ID` только длину — не больше 50 символов. Если тип с таким `ID` уже есть, вставка завершается исключением `Bitrix\Main\DB\DuplicateEntryException`.

Название в записи типа не хранится: название добавляют отдельно через [TypeLanguageTable](../type-language-table/index.md) методом `add()`. Пока для типа нет записи в этом классе, у него нет имени.

## Поля {#fields}

В колонке «Тип» указан класс поля ORM. Длину значения ограничивает проверка поля, значения по умолчанию задает база данных.

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `StringField` | Идентификатор типа. Первичный ключ, не длиннее 50 символов |
| `SECTIONS` | `BooleanField` | Разрешает инфоблокам типа иметь разделы, значения `Y` и `N`. Значение по умолчанию — `Y` |
| `EDIT_FILE_BEFORE` | `StringField` | Путь от корня сайта к PHP-файлу, который подключается перед сохранением элемента и может изменить его поля. Не длиннее 255 символов |
| `EDIT_FILE_AFTER` | `StringField` | Путь от корня сайта к PHP-файлу с формой редактирования элемента. Не длиннее 255 символов |
| `IN_RSS` | `BooleanField` | Разрешает выгружать элементы инфоблоков этого типа в RSS, значения `Y` и `N`. Значение по умолчанию — `N` |
| `SORT` | `IntegerField` | Индекс сортировки типа. Значение по умолчанию — `500` |

### Связи {#relations}

Связь присоединяет названия типа на языках в том же запросе. Чтобы получить связь, укажите ее в `select`.

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `LANG_MESSAGE` | [TypeLanguageTable](../type-language-table/index.md) | Названия типа, его разделов и элементов на языках |

Связь `LANG_MESSAGE` идет по полю `IBLOCK_TYPE_ID` в названиях типа и возвращает по строке на каждый язык: если у типа два названия, `getList()` вернет две строки с одним `ID`.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Своих методов выборки и записи класс не объявляет: он задает поля и связи типа и переопределяет метод `cleanCache`.

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getById`, `getRow`, `getCount`, `query`, методы записи `add`, `update`, `delete` и методы работы с объектами `createObject`, `wakeUpObject` работают как в классе [DataManager](../../main/orm/data/data-manager/index.md).

## Примеры

Первый пример читает названия существующих типов. Остальные примеры создают временный тип с названиями и удаляют его в блоке `finally`.

### Прочитать названия типов на русском

Код выбирает первые три типа по сортировке и выводит идентификатор и название из связи `LANG_MESSAGE` на русском языке. Условие `=LANG_MESSAGE.LANGUAGE_ID` исключает типы, у которых нет названия на русском.

```php
<?php
use Bitrix\Iblock\TypeTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$types = TypeTable::getList([
    'select' => ['ID', 'NAME' => 'LANG_MESSAGE.NAME'],
    'filter' => ['=LANG_MESSAGE.LANGUAGE_ID' => 'ru'],
    'order' => ['SORT' => 'ASC', 'ID' => 'ASC'],
    'limit' => 3,
])->fetchAll();

foreach ($types as $type)
{
    echo $type['ID'], ' — ', $type['NAME'], PHP_EOL;
}
```

Например:

```text
catalog — Каталоги
news — Новости
offers — Торговые предложения
```

### Создать тип с названием на русском

Код создает тип `demo_type_table` с одним полем `ID`, добавляет название в `TypeLanguageTable` и читает значения по умолчанию и название через связь `LANG_MESSAGE`.

```php
<?php
use Bitrix\Iblock\TypeLanguageTable;
use Bitrix\Iblock\TypeTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$typeId = 'demo_type_table';

try
{
    TypeTable::add(['ID' => $typeId]);
    TypeLanguageTable::add([
        'IBLOCK_TYPE_ID' => $typeId,
        'LANGUAGE_ID' => 'ru',
        'NAME' => 'Одежда',
        'SECTIONS_NAME' => 'Разделы',
        'ELEMENTS_NAME' => 'Элементы',
    ]);

    $type = TypeTable::getList([
        'select' => ['ID', 'SECTIONS', 'IN_RSS', 'SORT', 'NAME' => 'LANG_MESSAGE.NAME'],
        'filter' => ['=ID' => $typeId, '=LANG_MESSAGE.LANGUAGE_ID' => 'ru'],
    ])->fetch();

    echo 'Тип: ', $type['ID'], ' — ', $type['NAME'], PHP_EOL;
    echo 'SECTIONS: ', $type['SECTIONS'], ', IN_RSS: ', $type['IN_RSS'], ', SORT: ', $type['SORT'], PHP_EOL;
}
finally
{
    CIBlockType::Delete($typeId);
}
```

Код выведет:

```text
Тип: demo_type_table — Одежда
SECTIONS: Y, IN_RSS: N, SORT: 500
```

### Прочитать названия типа на двух языках

Код создает тип с названиями на русском и английском языках. Запрос возвращает две строки с одним `ID`, по одной строке на язык.

```php
<?php
use Bitrix\Iblock\TypeLanguageTable;
use Bitrix\Iblock\TypeTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$typeId = 'demo_type_table_lang';

try
{
    TypeTable::add(['ID' => $typeId]);
    TypeLanguageTable::add([
        'IBLOCK_TYPE_ID' => $typeId,
        'LANGUAGE_ID' => 'ru',
        'NAME' => 'Одежда',
    ]);
    TypeLanguageTable::add([
        'IBLOCK_TYPE_ID' => $typeId,
        'LANGUAGE_ID' => 'en',
        'NAME' => 'Clothing',
    ]);

    $rows = TypeTable::getList([
        'select' => ['ID', 'LANGUAGE_ID' => 'LANG_MESSAGE.LANGUAGE_ID', 'NAME' => 'LANG_MESSAGE.NAME'],
        'filter' => ['=ID' => $typeId],
        'order' => ['LANG_MESSAGE.LANGUAGE_ID' => 'ASC'],
    ])->fetchAll();

    foreach ($rows as $row)
    {
        echo $row['ID'], ', ', $row['LANGUAGE_ID'], ': ', $row['NAME'], PHP_EOL;
    }
}
finally
{
    CIBlockType::Delete($typeId);
}
```

Код выведет:

```text
demo_type_table_lang, en: Clothing
demo_type_table_lang, ru: Одежда
```

## Смотрите также

- [Создать тип инфоблоков](../../../modules/iblocks/setup.md#create-type)
- [TypeLanguageTable](../type-language-table/index.md)
- [CIBlockType](../ciblock-type/index.md)
- [CIBlockType::Delete](../ciblock-type/delete.md)
- [DataManager](../../main/orm/data/data-manager/index.md)

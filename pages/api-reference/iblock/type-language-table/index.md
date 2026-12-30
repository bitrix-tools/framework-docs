---
title: TypeLanguageTable — ORM-класс названий типов инфоблоков на языках
description: 'Класс Bitrix\Iblock\TypeLanguageTable читает и записывает через ORM названия типов инфоблоков, их разделов и элементов на языках: поля, колонки и составной ключ.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Iblock`

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `TypeLanguageTable` — ORM-класс таблицы названий типов инфоблоков на языках. Одна запись — название одного типа инфоблоков на одном языке: названия типа, его разделов и элементов. Тип инфоблоков хранит [TypeTable](../type-table/index.md), а запись ссылается на него полем `IBLOCK_TYPE_ID`.

## Когда использовать

Используйте класс, чтобы читать и менять названия типов инфоблоков на языках через ORM.

- Читаете название типа, его разделов и элементов на нужном языке.
- Добавляете, изменяете или удаляете название типа на одном языке методами `add`, `update` и `delete`.
- Удаляете названия типа на всех языках методом [deleteByIblockTypeId](delete-by-iblock-type-id.md), например чтобы заменить весь набор переводов.

ORM-запрос не проверяет права пользователя.

После записи через `TypeLanguageTable` вызовите [TypeTable::cleanCache()](../type-table/clean-cache.md), иначе [CIBlockType::GetByIDLang()](../ciblock-type/get-by-id-lang.md) вернет старое название, пока кеш не обновится.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [deleteByIblockTypeId](delete-by-iblock-type-id.md) | Удаляет названия типа инфоблоков на всех языках | |

## Поля {#fields}

Карта полей описывает название типа инфоблоков на языке. В колонке «Тип» указан класс поля ORM.

| Поле | Тип | Описание |
| --- | --- | --- |
| `IBLOCK_TYPE_ID` | `StringField` | Идентификатор типа инфоблоков. Часть первичного ключа, не длиннее 50 символов |
| `LANGUAGE_ID` | `StringField` | Код языка. Часть первичного ключа, не длиннее 2 символов. Хранится в колонке `LID` |
| `NAME` | `StringField` | Название типа инфоблоков на языке. Обязательное поле, не длиннее 100 символов |
| `SECTIONS_NAME` | `StringField` | Название разделов типа на языке, не длиннее 100 символов. Хранится в колонке `SECTION_NAME` |
| `ELEMENTS_NAME` | `StringField` | Название элементов типа на языке, не длиннее 100 символов. Хранится в колонке `ELEMENT_NAME` |

Классический метод [CIBlockType::Add()](../ciblock-type/add.md) принимает в массиве `LANG` поля `SECTION_NAME` и `ELEMENT_NAME`, а не `SECTIONS_NAME` и `ELEMENTS_NAME`.

В карте описана связь `LANGUAGE` со ссылкой на [LanguageTable](../../main/localization/language-table/index.md), но в запросах ее использовать нельзя: условие связи ссылается на поле `LID`, которого в карте нет, и запрос с `LANGUAGE.NAME` выбрасывает `SystemException` с текстом «Unknown field definition `LID`». Язык получайте отдельным запросом `LanguageTable`.

## Составной ключ {#primary-key}

Первичный ключ состоит из двух полей: `IBLOCK_TYPE_ID` и `LANGUAGE_ID`. Метод `getById('news')` с одним значением выбрасывает `ArgumentException`, потому что у записи два ключевых поля. Запись получают методом `getByPrimary(['IBLOCK_TYPE_ID' => 'news', 'LANGUAGE_ID' => 'ru'])`, такой же массив ключа передают в `update()` и `delete()`.

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Методы выборки, записи и сброса кеша работают как в классе [DataManager](../../main/orm/data/data-manager/index.md).

## Примеры

Первый пример читает названия типа `news` на всех языках. Второй пример создает временный тип, добавляет название на втором языке и удаляет тип в блоке `finally`.

### Прочитать названия типа на всех языках

Код выбирает названия типа `news` на всех языках и выводит код языка и название.

```php
<?php
use Bitrix\Iblock\TypeLanguageTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$names = TypeLanguageTable::getList([
    'select' => ['LANGUAGE_ID', 'NAME'],
    'filter' => ['=IBLOCK_TYPE_ID' => 'news'],
    'order' => ['LANGUAGE_ID' => 'ASC'],
])->fetchAll();

foreach ($names as $row)
{
    echo $row['LANGUAGE_ID'], ': ', $row['NAME'], PHP_EOL;
}
```

Например:

```text
en: News
ru: Новости
```

### Добавить название на втором языке

Код создает временный тип `demo_type_language` с названием на русском языке, добавляет название на английском, сбрасывает кеш и читает запись через составной ключ. В блоке `finally` код удаляет тип.

```php
<?php
use Bitrix\Iblock\TypeLanguageTable;
use Bitrix\Iblock\TypeTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_type_language';

try
{
    $type->Add([
        'ID' => $typeId,
        'SECTIONS' => 'Y',
        'LANG' => ['ru' => ['NAME' => 'Демонстрационный тип']],
    ]);

    TypeLanguageTable::add([
        'IBLOCK_TYPE_ID' => $typeId,
        'LANGUAGE_ID' => 'en',
        'NAME' => 'Demo type',
    ]);

    TypeTable::cleanCache();

    $typeLang = CIBlockType::GetByIDLang($typeId, 'en');
    echo 'Название на английском: ', $typeLang['NAME'], PHP_EOL;

    $row = TypeLanguageTable::getByPrimary([
        'IBLOCK_TYPE_ID' => $typeId,
        'LANGUAGE_ID' => 'en',
    ])->fetch();
    echo 'Название в ORM: ', $row['NAME'], PHP_EOL;
}
finally
{
    $type->Delete($typeId);
    TypeTable::cleanCache();
}
```

Код выведет:

```text
Название на английском: Demo type
Название в ORM: Demo type
```

## Смотрите также

- [CIBlockType::GetByIDLang()](../ciblock-type/get-by-id-lang.md)
- [CIBlockType](../ciblock-type/index.md)
- [Создать тип инфоблоков](../../../modules/iblocks/setup.md#create-type)
- [Как выбрать API инфоблоков](../../../modules/iblocks/api.md)
- [DataManager](../../main/orm/data/data-manager/index.md)
- [LanguageTable](../../main/localization/language-table/index.md)

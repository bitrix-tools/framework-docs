---
title: Добавить раздел CIBlockSection::Add
description: 'Метод CIBlockSection::Add создает раздел инфоблока. Обязательны NAME и IBLOCK_ID, служебные поля дерева отбрасываются, права метод не проверяет.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockSection::Add` создает раздел инфоблока и возвращает его идентификатор. Права пользователя не проверяет, ORM-замена не подходит, причины описаны в разделе [Выбрать API для записи](../../../modules/iblocks/sections.md#choose-write-api).

Сигнатура метода в классе `CIBlockSection`:

```php
public function Add(
    $arFields,
    $bResort = true,
    $bUpdateSearch = true,
    $bResizePictures = false
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arFields\* | `array` | Задает [поля раздела](#fields) |
| bResort | `bool` | Пересчитывает границы дерева после добавления. По умолчанию — `true` |
| bUpdateSearch | `bool` | Обновляет поисковый индекс раздела. По умолчанию — `true` |
| bResizePictures | `bool` | Обрабатывает картинки по настройкам поля инфоблока. По умолчанию — `false` |

### Поля раздела {#fields}

#|
|| **Поле** | **Описание** ||
|| `NAME`\* | Название раздела. Пустое значение дает ошибку ||
|| `IBLOCK_ID`\* | Идентификатор инфоблока. Инфоблок должен существовать ||
|| `IBLOCK_SECTION_ID` | Идентификатор родительского раздела. `false` или `0` создают раздел верхнего уровня. Родитель должен быть в том же инфоблоке ||
|| `ACTIVE` | Признак активности. Значение `Y` или `N`. По умолчанию — `Y` ||
|| `SORT` | Индекс сортировки. По умолчанию — `500` ||
|| `CODE` | Символьный код. Уникальность проверяется только при включенной настройке поля `SECTION_CODE` ||
|| `XML_ID`, `EXTERNAL_ID` | Внешний код. `EXTERNAL_ID` — другое имя того же поля ||
|| `DESCRIPTION` | Описание раздела ||
|| `DESCRIPTION_TYPE` | Тип описания, `text` или `html`. По умолчанию — `text` ||
|| `PICTURE` | Картинка раздела в формате массива файла ||
|| `DETAIL_PICTURE` | Детальная картинка в формате массива файла ||
|| `CREATED_BY`, `MODIFIED_BY` | Автор и последний изменивший. Без значения метод подставляет текущего пользователя ||
|| `RIGHTS` | Права на раздел. Применяются только в инфоблоке с расширенными правами, режим `E` ||
|| `SECTION_PROPERTY` | Набор свойств раздела. Применяется только при включенной настройке `SECTION_PROPERTY` инфоблока ||
|| `IPROPERTY_TEMPLATES` | Шаблоны SEO-полей раздела ||
|| `UF_*` | Пользовательские поля раздела. Значения сохраняются после записи раздела ||
|#

Служебные поля `GLOBAL_ACTIVE`, `DEPTH_LEVEL`, `LEFT_MARGIN` и `RIGHT_MARGIN` метод отбрасывает. Поле `DATE_CREATE` тоже отбрасывается, дату создания метод ставит сам. Поле `ID` при добавлении не используется.

## Возвращаемое значение

Метод возвращает идентификатор созданного раздела. При ошибке возвращает `false`.

Текст ошибки читают методом [getLastError](get-last-error.md).

## Особенности

- Метод не проверяет права пользователя. Проверку права на запись выполняет вызывающий код, как описано в разделе [Проверить права пользователя](../../../modules/iblocks/sections.md#check-permissions).

- Метод вызывает события `OnBeforeIBlockSectionAdd` и `OnAfterIBlockSectionAdd`. Обработчик `OnBeforeIBlockSectionAdd` может изменить поля или отменить запись, тогда метод вернет `false`. Обработчик `OnAfterIBlockSectionAdd` вызывается и после ошибки, итог записи он получает в ключах `RESULT` и `RESULT_MESSAGE` массива полей. События описаны в разделе [События разделов, свойств и инфоблоков](../../../modules/iblocks/events.md#other-events).

- При ошибке проверки полей метод возвращает `false`, а массив полей получает ключ `RESULT_MESSAGE` со ссылкой на текст ошибки. Ключи `RESULT` и `RESULT_MESSAGE` видит только обработчик события `OnAfterIBlockSectionAdd`, потому что массив передается по значению и вызывающий код их не получает.

- Уникальность символьного кода проверяется только при включенной настройке `UNIQUE` поля `SECTION_CODE` инфоблока. Без настройки два раздела могут получить одинаковый код.

- При `bResort` равном `false` границы дерева не пересчитываются. После серии таких вызовов нужен [ReSort](re-sort.md), иначе порядок дерева и уровни останутся неверными.

- При `bUpdateSearch` равном `true` метод вызывает [UpdateSearch](update-search.md). Без модуля `search` индексация ничего не делает.

- Без `bResizePictures` картинка сохраняется как есть, с флагом метод масштабирует ее, накладывает водяной знак и берет картинку раздела из детальной по настройкам `SECTION_PICTURE` и `SECTION_DETAIL_PICTURE`. Значение `PICTURE` или `DETAIL_PICTURE`, которое не является массивом, метод отбрасывает.

- Если в настройках инфоблока поле `SECTION_*` отмечено обязательным, без него метод вернет `false`. Проверяются настройки полей `SECTION_NAME`, `SECTION_PICTURE`, `SECTION_DETAIL_PICTURE`, `SECTION_DESCRIPTION` и других полей раздела.

## Примеры

Пример добавляет раздел в существующий инфоблок. Модуль `iblock` уже подключен, в переменной `$iblockId` лежит `ID` инфоблока.

```php
$section = new CIBlockSection();

$sectionId = $section->Add([
    'IBLOCK_ID' => $iblockId,
    'NAME' => 'Зимняя коллекция',
    'CODE' => 'winter-collection',
    'ACTIVE' => 'Y',
]);

if (!$sectionId)
{
    throw new RuntimeException($section->getLastError());
}

echo 'Раздел добавлен: ', $sectionId, PHP_EOL;
```

### Создать раздел во временном инфоблоке

Пример создает временный инфоблок, добавляет в него раздел и удаляет инфоблок вместе с содержимым.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();
$iblockId = (int)$iblock->Add([
    'NAME' => 'Демонстрационный инфоблок',
    'CODE' => 'demo_sections_add',
    'IBLOCK_TYPE_ID' => 'news',
    'SITE_ID' => 's1',
    'WORKFLOW' => 'N',
]);

if ($iblockId <= 0)
{
    throw new RuntimeException('Не удалось создать инфоблок: ' . $iblock->getLastError());
}

try
{
    $section = new CIBlockSection();
    $sectionId = $section->Add([
        'NAME' => 'Зимняя коллекция',
        'IBLOCK_ID' => $iblockId,
        'CODE' => 'winter-collection',
        'DESCRIPTION' => 'Описание раздела',
        'ACTIVE' => 'Y',
    ]);

    if ($sectionId === false)
    {
        throw new RuntimeException('Не удалось добавить раздел: ' . $section->getLastError());
    }

    $row = CIBlockSection::GetList(
        [],
        ['ID' => $sectionId, 'CHECK_PERMISSIONS' => 'N']
    )->Fetch();

    echo $row['NAME'], ' (', $row['CODE'], ')', PHP_EOL;
    echo 'Разделов в инфоблоке: ', CIBlockSection::GetCount([
        'IBLOCK_ID' => $iblockId,
        'CHECK_PERMISSIONS' => 'N',
    ]), PHP_EOL;
}
finally
{
    CIBlock::Delete($iblockId);
}
```

Код выведет:

```text
Зимняя коллекция (winter-collection)
Разделов в инфоблоке: 1
```

## Смотрите также

- [Изменить раздел](update.md)
- [Удалить раздел](delete.md)
- [Получить текст последней ошибки](get-last-error.md)
- [Подготовить поля](../../../modules/iblocks/sections.md#prepare-fields)

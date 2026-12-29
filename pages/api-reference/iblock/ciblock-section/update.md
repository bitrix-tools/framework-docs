---
title: Изменить раздел CIBlockSection::Update
description: 'Метод CIBlockSection::Update меняет переданные поля раздела. Идентификатор инфоблока, автора и дату создания отбрасывает, перенос в свой подраздел запрещает.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockSection::Update` изменяет поля раздела. Меняет только то, что передано в массиве полей, кроме `MODIFIED_BY`, `TIMESTAMP_X` и `SEARCHABLE_CONTENT`: их метод обновляет сам. ORM-замена не подходит, причины описаны в разделе [Выбрать API для записи](../../../modules/iblocks/sections.md#choose-write-api).

Сигнатура метода в классе `CIBlockSection`:

```php
public function Update(
    $ID,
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
| ID\* | `int` | Задает идентификатор изменяемого раздела |
| arFields\* | `array` | Задает изменяемые поля. Состав полей описан в разделе [Поля раздела](add.md#fields) |
| bResort | `bool` | Пересчитывает границы дерева после изменения. По умолчанию — `true` |
| bUpdateSearch | `bool` | Обновляет поисковый индекс раздела. По умолчанию — `true` |
| bResizePictures | `bool` | Обрабатывает картинки по настройкам поля инфоблока. По умолчанию — `false` |

## Возвращаемое значение

Метод возвращает `true` при успешной записи и `false` при ошибке.

Текст ошибки читают методом [getLastError](get-last-error.md).

## Особенности

- Поля `IBLOCK_ID`, `CREATED_BY`, `DATE_CREATE`, `GLOBAL_ACTIVE`, `DEPTH_LEVEL`, `LEFT_MARGIN` и `RIGHT_MARGIN` метод отбрасывает. Инфоблок раздела и автора записи изменить нельзя.

- Перенос в корень задают значением `'IBLOCK_SECTION_ID' => false` или `0`. Значение `null` метод пропускает, раздел остается на месте.

- Перенести раздел в собственный подраздел нельзя. Метод возвращает `false`, а `getLastError` сообщает об ошибке вложенности.

- Для несуществующего раздела метод возвращает `false` до вызова событий и не меняет текст последней ошибки. Поэтому после `false` метод [getLastError](get-last-error.md) вернет текст предыдущего вызова или пустую строку. Существование раздела проверяют заранее, например методом [GetByID](get-by-id.md).

- Метод не проверяет права на запись. Раздел он ищет с `CHECK_PERMISSIONS` равным `N`, поэтому изменить можно и раздел, закрытый от текущего пользователя. Права проверяют заранее, как описано в разделе [Проверить права пользователя](../../../modules/iblocks/sections.md#check-permissions).

- Метод вызывает события `OnBeforeIBlockSectionUpdate` и `OnAfterIBlockSectionUpdate`. Обработчик `OnBeforeIBlockSectionUpdate` может изменить поля или отменить запись, тогда метод вернет `false`. Обработчик `OnAfterIBlockSectionUpdate` вызывается и после ошибки, итог записи он получает в ключах `RESULT` и `RESULT_MESSAGE` массива полей. Для несуществующего раздела события не вызываются. События описаны в разделе [События разделов, свойств и инфоблоков](../../../modules/iblocks/events.md#other-events).

- При переносе в другой родительский раздел метод помечает фасетный индекс инфоблока неактуальным, если у инфоблока включен `PROPERTY_INDEX`. Как перестроить индекс, описано в статье [Фасетный индекс и умный фильтр](../../../modules/iblocks/faceted-index.md).

- Метод сбрасывает кеш символьного кода и цепочки разделов на время запроса. После изменения кода разделы ниже по дереву получают новый путь при следующем обращении.

- Если поле `TIMESTAMP_X` не передано, метод ставит текущее время при каждом изменении. Если сохранились пользовательские поля, текущее время ставится всегда, даже поверх переданного `TIMESTAMP_X`.

- Картинку удаляют массивом с ключом `'del' => 'Y'`, например `'PICTURE' => ['del' => 'Y']`. Как заменить файл, описано в разделе [Заменить или удалить картинку](../../../modules/iblocks/sections.md#replace-picture).

- При `bResort` равном `false` границы дерева не пересчитываются. После серии таких вызовов нужен [ReSort](re-sort.md).

## Примеры

Пример создает временный инфоблок и раздел, затем меняет название раздела и выводит результат.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();
$iblockId = (int)$iblock->Add([
    'NAME' => 'Демонстрационный инфоблок',
    'CODE' => 'demo_sections_update',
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
    $sectionId = (int)$section->Add([
        'NAME' => 'Одежда',
        'IBLOCK_ID' => $iblockId,
        'CODE' => 'demo-section',
    ]);

    $result = $section->Update($sectionId, ['NAME' => 'Одежда и аксессуары']);

    if ($result === false)
    {
        throw new RuntimeException('Не удалось изменить раздел: ' . $section->getLastError());
    }

    $row = CIBlockSection::GetList(
        [],
        ['ID' => $sectionId, 'CHECK_PERMISSIONS' => 'N']
    )->Fetch();

    echo $row['NAME'], ' (', $row['CODE'], ')', PHP_EOL;
}
finally
{
    CIBlock::Delete($iblockId);
}
```

Код выведет:

```text
Одежда и аксессуары (demo-section)
```

## Смотрите также

- [Добавить раздел](add.md)
- [Удалить раздел](delete.md)
- [Пересчитать дерево разделов](re-sort.md)
- [Изменить раздел](../../../modules/iblocks/sections.md#update-section)
